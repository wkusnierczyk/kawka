# Kawka. Design

Status: Draft for review  
Date: 2026-11-28  
Author: Wacek Kuśnierczyk, drafted with Claude  
Scope: v1

Kawka is a macOS app that keeps a Mac awake, including a MacBook with the lid closed on battery, so that long-running work (Claude Code sessions, builds, downloads) is not frozen by sleep. It has a window showing whether sleep is blocked and why, plus on/off, timed sessions, daily schedules, auto-off safety rules and a menu bar icon.

## Contents

1. [Summary and goals](#1-summary-and-goals)
2. [Background. How macOS sleep works](#2-background-how-macos-sleep-works)
3. [Architecture](#3-architecture)
4. [Privileged helper](#4-privileged-helper)
5. [State model and policy engine](#5-state-model-and-policy-engine)
6. [User interface](#6-user-interface)
7. [Safety and failure modes](#7-safety-and-failure-modes)
8. [Build, signing and distribution](#8-build-signing-and-distribution)
9. [Implementation plan](#9-implementation-plan)
10. [Alternatives considered](#10-alternatives-considered)
11. [Open questions](#11-open-questions)
12. [References](#12-references)

## 1. Summary and goals

Kawka controls one root-owned, system-wide boolean, `SleepDisabled`. Almost all of the design is about two things: deciding when that flag should be on, and making sure it always goes off again.

**Goals**

- Keep the Mac awake with the lid closed, on battery or on AC power.
- Always show the current state and the reason for it, in a window and in the menu bar.
- Never leave the Mac stuck awake. Every "awake" state has an end condition, and the system re-checks the flag after crashes and reboots.
- No password prompts after the one-time approval at install.
- Timers, schedules and safety rules keep working when the app's window or menu bar UI is closed.

**v1 features**

- Manual on/off, with a safety cap.
- Timed sessions (1, 2, 4, 8 hours or custom), and sessions tied to a process that end when it exits (for example `claude`).
- Recurring daily schedule windows.
- Auto-off rules: battery floor, Low Power Mode, thermal pressure.
- Menu bar icon with status and quick actions.

**Non-goals for v1**

- Mac App Store distribution. Sandboxed apps can't install a root daemon.
- Keeping the display awake (`caffeinate -d` style). It can be added later as a power assertion.
- Multi-user Macs, remote control and an iOS companion.

## 2. Background. How macOS sleep works

**Two kinds of sleep.** *Idle sleep* happens when the inactivity timer runs out. *Forced sleep* is requested explicitly: closing the lid, Apple menu → Sleep, `pmset sleepnow`. Hardware protection, such as at critical battery or extreme heat, is separate again and stays outside software control.

**Power assertions veto only idle sleep.** `caffeinate` and apps like KeepingYouAwake create IOKit power assertions (`IOPMAssertionCreateWithName`):

- `PreventUserIdleSystemSleep` (`-i`) blocks idle sleep.
- `PreventSystemSleep` (`-s`) is honoured only on AC power.

None of them stops lid-close sleep on battery.

**`SleepDisabled` blocks all sleep.** `pmset disablesleep 1` calls `IOPMSetSystemPowerSetting(kIOPMSleepDisabledKey, true)`. That's a private IOKit call, visible in Apple's open-source `pmset.c`. With the flag set, the system doesn't sleep at all: the lid closing, the Sleep menu item and idle sleep are all blocked, and Apple's own support note says the Sleep menu item is greyed out.

Facts that matter for the design:

- **History.** The option first appears in `pmset` source in PowerManagement-137, which is Mac OS X 10.5 Leopard (2007). Tiger's PowerManagement-111.x doesn't have it. It has never been in `man pmset`.
- **Scope.** It is system-wide, not per power source. The parser writes it into the system power settings dictionary regardless of `-a`, `-b` or `-c`. A "battery-only" setting doesn't exist.
- **Persistence.** It is stored in `SystemPowerSettings` in `/Library/Preferences/SystemConfiguration/com.apple.PowerManagement.plist`, so it most likely survives reboot. To verify in the spike.
- **Privilege.** Changing it needs root.
- **Source visibility.** Apple stopped publishing `pmset` source after PowerManagement-1436 (macOS 13). Behaviour on 14 and later is confirmed only by use, not by source.

**Consequence.** The app is a controller for one root-only flag. It needs a privileged component that owns the flag, and a policy that decides when it's set.

## 3. Architecture

```mermaid
flowchart LR
    subgraph User["User session"]
        App["Kawka.app<br/>SwiftUI window + MenuBarExtra"]
    end
    subgraph Root["root, launchd"]
        Helper["KawkaHelper daemon<br/>policy engine + enforcement"]
        Store[("policy.json<br/>/Library/Application Support/Kawka")]
    end
    PM["SleepDisabled flag<br/>(pmset / IOPM)"]
    Sensors["Sensors<br/>power source, Low Power Mode,<br/>thermal state, process exit,<br/>clock, wake"]

    App <-- "XPC (Mach service)<br/>commands + state updates" --> Helper
    Helper -- "read / write" --> Store
    Helper -- "set 0/1, read back" --> PM
    Sensors -- "events" --> Helper
```

| Component | Runs as | Owns |
|---|---|---|
| `Kawka.app` | user | UI only: status display, editing policy, quick actions. Holds no enforcement state. |
| `KawkaHelper` | root (launchd daemon) | Policy, timers, sensors, writing the flag. The single source of truth. |
| `KawkaCore` | (library) | Policy model, the pure `evaluate()` function, the XPC protocol. Shared by both. |

**Core principle: the daemon decides and the app displays.** Timers, schedules and auto-off rules live in the daemon, so they work when the app is quit. There is exactly one writer of the flag.

## 4. Privileged helper

**Registration.** The helper uses `SMAppService.daemon(plistName:)` (macOS 13+; replaces the deprecated `SMJobBless`).

- The launchd plist ships inside the bundle at `Kawka.app/Contents/Library/LaunchDaemons/com.wkusnierczyk.kawka.helper.plist`.
- Plist keys: `Label`, `BundleProgram` (`Contents/MacOS/KawkaHelper`), `MachServices` (`com.wkusnierczyk.kawka.helper`), `RunAtLoad` and `KeepAlive`. `RunAtLoad` is needed so the flag is checked again at boot.
- On first `register()` the status is `.requiresApproval`. The app explains this and calls `SMAppService.openSystemSettingsLoginItems()` so the user can allow it under System Settings → General → Login Items & Extensions. That approval is the only privilege prompt the user ever sees.

**Writing the flag.** Two options:

| Option | How | Trade-off |
|---|---|---|
| A (v1) | Run `/usr/bin/pmset -a disablesleep 0\|1`, then read back with `pmset -g` | Stable, scriptable behaviour that's easy to audit and matches what users do by hand. Costs a process launch per change, which is rare. |
| B | Call `IOPMSetSystemPowerSetting(kIOPMSleepDisabledKey, …)` directly | No subprocess, but it's private SPI that needs a bridging header and could break without notice. |

Use A, and always read the value back after writing it. If the read-back doesn't match, the daemon reports an `unsupported` state rather than claiming success.

**XPC surface.** It is deliberately small, and nothing in it takes a command or a file path:

```swift
@objc protocol KawkaHelperProtocol {
    func getState(reply: @escaping (Data) -> Void)              // encoded KawkaState
    func setManual(on: Bool, reply: @escaping (Data) -> Void)
    func startSession(seconds: Double, reply: @escaping (Data) -> Void)
    func startSession(whileProcess pid: Int32, reply: @escaping (Data) -> Void)
    func endSession(reply: @escaping (Data) -> Void)
    func setPolicy(_ policy: Data, reply: @escaping (Data) -> Void) // schedule + rules
    func subscribe(_ client: KawkaClientProtocol)                // pushes state changes
}
```

**Client validation.** A root daemon that any local process can talk to is an attack surface, even if all it can do is keep the Mac awake. On each incoming `NSXPCConnection` the daemon calls `setCodeSigningRequirement(_:)` (macOS 13+) with:

```
identifier "com.wkusnierczyk.kawka" and anchor apple generic
and certificate leaf[subject.OU] = "<TEAM_ID>"
```

Calls from unsigned or differently signed clients fail before any message is handled.

## 5. State model and policy engine

**Reasons to be awake**, where any one is enough:

| Reason | Ends when |
|---|---|
| Manual on | The user turns it off, or the safety cap is reached (default 12 h, configurable; "indefinite" requires confirmation) |
| Timed session | Its absolute end time is reached |
| Process session | The watched PID exits (`DispatchSource.makeProcessSource(.exit)`) |
| Schedule window | The window ends (weekday set + local start/end time; windows may cross midnight) |

**Vetoes**, where any one forces sleep back on:

| Veto | Default | Source |
|---|---|---|
| Battery at or below floor, on battery only | 20 % | `IOPSCopyPowerSourcesInfo` + `IOPSNotificationCreateRunLoopSource` |
| Low Power Mode on | on | `ProcessInfo.isLowPowerModeEnabled` + `NSProcessInfoPowerStateDidChange` |
| Thermal state serious or critical | on | `ProcessInfo.thermalState` + `thermalStateDidChangeNotification` |

**Evaluation.** Everything goes through one pure function:

```swift
func evaluate(policy: Policy, runtime: Runtime, sensors: Sensors, now: Date) -> Decision
// Decision: awake: Bool, reason: Reason?, veto: Veto?, nextCheck: Date?
```

`awake = anyActiveReason && !anyActiveVeto`. The daemon runs it after every event: an XPC command, a timer firing, a power source change, Low Power Mode, a thermal change, a process exit, a clock or time zone change, system wake, or daemon start. It then writes the flag only if the result differs from the current value. Because the function is pure, it can be unit-tested exhaustively without root or a Mac.

**Precedence rules:**

- **Manual off during a schedule window** means "skip the rest of this window". Otherwise the schedule would turn the flag straight back on.
- **Manual on outside a window** behaves like a session limited by the safety cap.
- **When a veto fires**, it ends manual, timed and process sessions, and suppresses the current schedule window until that window ends. Sessions don't silently resume when you plug the charger in. This is open question 1.

**Time handling:**

- Session ends are stored as absolute `Date`s. Schedule windows are stored in local time and resolved with `Calendar` at each evaluation.
- The next check uses a wall-clock timer (`DispatchSourceTimer` with `.wallDeadline`).
- Evaluation also runs on system wake (`IORegisterForSystemPower`) and on `NSSystemClockDidChange` and `NSSystemTimeZoneDidChange`, because timers can't be trusted across sleep or clock changes.

**Persistence.** `policy.json` (schedule, rules, caps) and `runtime.json` (active session, end time, which reason last set the flag) are stored in `/Library/Application Support/Kawka/`, root-owned with mode 0644. At startup the daemon loads both, drops expired sessions, evaluates and applies the result.

## 6. User interface

**Main window**

- **Status block:** a large indicator showing *Awake* or *Normal sleep*, with a reason line, for example "Session until 14:30", "While `claude` (pid 4211) runs", "Schedule: weekdays 09:00 to 19:00", or "Off: battery 18 % ≤ 20 % floor".
- **Controls:** an on/off toggle, quick sessions (1, 2, 4, 8 h, custom) and "while process…", which picks from running processes with `claude` suggested first.
- **Schedule editor:** a list of windows, each with weekdays, start and end.
- **Rules:** battery floor slider, Low Power Mode and thermal toggles, and the manual safety cap.
- **Helper status:** installed, approval needed (with a button to open System Settings), not responding, or unsupported.

**Menu bar (`MenuBarExtra`)**

- **Icon:** an empty cup for normal sleep and a full cup for awake. On battery with the lid able to close, the full cup is tinted as a reminder of the heat and battery cost.
- **Menu:** status line, toggle, quick sessions, end session, "Open Kawka…", and "Quit Kawka UI". The quit item notes that blocking continues because the daemon keeps running.

**Notifications:** on every automatic state change (session ended, veto fired, schedule started), and a warning 5 minutes before a timed session ends.

## 7. Safety and failure modes

| Scenario | Effect without mitigation | Mitigation |
|---|---|---|
| Daemon crashes while awake | Flag stays 1 | `KeepAlive` restarts the daemon, which checks the flag again at startup |
| Reboot while awake | Flag persists | `RunAtLoad` and the startup check drop expired sessions and correct the flag |
| App deleted without uninstall | Daemon can't launch; flag may stay 1 | An "Uninstall" action in the app sets 0 and unregisters; the README documents `sudo pmset -a disablesleep 0` |
| Laptop in a bag | Heat | Thermal veto; warning tint; the README says to keep it ventilated |
| Battery drain | Mac dies mid-task | Battery floor veto, default 20 % |
| Clock or time zone change | Wrong timer firing | Evaluate again on clock and time zone notifications and on wake |
| Another tool writes the flag (manual `pmset`, Amphetamine) | Fight between writers | Track `setByKawka`. Show "set externally" in the UI and never clear a flag Kawka didn't set (open question 2) |
| macOS changes or drops `disablesleep` | Silent failure | Read back after every write; show the `unsupported` state |
| Any error in the daemon | Unknown state | Fail safe: attempt to set 0 and report it |

The invariant: **any time Kawka sets the flag to 1, it is because some reason with a finite end is active.** The only exception is "indefinite" manual mode, which the user must confirm.

## 8. Build, signing and distribution

**Repository layout (proposed)**

```
kawka/
├── Kawka.xcodeproj
├── App/                 # SwiftUI app target (window, MenuBarExtra, onboarding)
├── Helper/              # command-line tool target, embedded as Contents/MacOS/KawkaHelper
│   └── com.wkusnierczyk.kawka.helper.plist
├── Core/                # Swift package KawkaCore: Policy, evaluate(), XPC protocol, Codable state
│   └── Tests/           # pure unit tests, can run on Linux CI
├── docs/
└── README.md
```

**Platform:** macOS 13+ for `SMAppService`, `MenuBarExtra` and `NSXPCConnection.setCodeSigningRequirement`. Apple Silicon and Intel.

**Signing:**

- App and helper are signed with the same Developer ID team, because the XPC requirement depends on the team ID. Both use the hardened runtime, and both are notarized with `notarytool`.
- `SMAppService` daemon registration needs a properly signed app. Ad-hoc signing is expected to fail; verify in the spike.

**Distribution:**

- A notarized `.zip` or `.dmg` on GitHub Releases, and later a Homebrew cask.
- No Mac App Store, because the sandbox forbids root daemons.

**CI:**

- GitHub Actions: `swift test` for `KawkaCore` on Linux and macOS, plus an Xcode build on a macOS runner.
- A release workflow signs and notarizes using repository secrets.

## 9. Implementation plan

| Milestone | Content | Exit criterion |
|---|---|---|
| M0. Spike | Shell script plus a manual test on your MacBook: `disablesleep` with the lid closed on battery for 30+ min; survives reboot?; behaviour at low battery; ad-hoc vs Developer ID with `SMAppService` | Open questions 6 and 7 answered |
| M1. Skeleton | `KawkaCore` with `evaluate()` and tests; helper daemon with XPC and manual on/off; minimal window | Toggle works with the app quit and relaunched |
| M2. Sessions and vetoes | Timed and process sessions; battery, Low Power Mode and thermal vetoes; notifications | Claude session bound to its PID ends cleanly; vetoes fire in a test |
| M3. Schedule | Schedule editor and evaluation; clock, time zone and wake handling | Windows survive sleep, reboot and time zone change |
| M4. Polish and release | Menu bar, onboarding for approval, uninstall, notarized release | A fresh Mac can install it with one approval |

## 10. Alternatives considered

| Alternative | Why not (for v1) |
|---|---|
| Existing apps (Amphetamine closed-display mode, Sleepless, Clamshell and similar) | They likely cover the core need. Building our own gives schedule plus process-bound sessions in one place, full control and no third-party root helper. This is a legitimate build-your-own-tool call, but a conscious one. |
| AppleScript toggle with a sudoers `NOPASSWD` rule | Simplest, but the timers live in user processes, there's no single source of truth and no proper status UI, and it adds a sudoers rule to maintain. |
| cron or launchd scripts only | No UI or status, and the rules are hard to express. |
| `caffeinate` or power assertions only | Can't stop lid-close sleep on battery (see section 2). |

## 11. Open questions

1. **Veto semantics.** Should a veto end the session, as proposed, or suspend it and resume when the condition clears, for example when the charger is plugged back in?
2. **External writers.** Should Kawka respect a `SleepDisabled` it didn't set, as proposed, or own the flag outright?
3. **Indefinite mode.** Allowed at all? And what should the default safety cap be (12 h proposed)?
4. **Minimum macOS.** 13 (proposed) or 14?
5. **Battery floor.** Is 20 % the right default? Is an "AC only" mode wanted?
6. **Verification on your hardware.** With the lid closed on battery, does it stay awake indefinitely? Does the flag survive reboot? What happens at critical battery?
7. **Signing.** Is a Developer ID available? Is personal-only use with an Apple Development certificate enough for v1?
8. **Audience.** Personal tool or public open source? That decides how much notarization, release and Homebrew work goes into M4.

## 12. References

- Apple, *OS X Server: How to prevent sleep* (archived support note on `pmset -a disablesleep 1`): <https://support.apple.com/en-ae/101114>
- Apple open source, PowerManagement project (`pmset/pmset.c`; `disablesleep` from tag PowerManagement-137): <https://github.com/apple-oss-distributions/PowerManagement>
- Apple Developer, `SMAppService`: <https://developer.apple.com/documentation/servicemanagement/smappservice>
- Apple Developer, `NSXPCConnection.setCodeSigningRequirement(_:)` (Foundation, macOS 13+)

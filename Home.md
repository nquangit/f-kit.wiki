# f-kit Wiki

> These pages are generated from [`docs/wiki`](https://github.com/nquangit/f-kit/tree/main/docs/wiki) in the repository; edit them there.

`@nquangit/f-kit` is a Frida 17+ TypeScript kit for Android and iOS. It ships:

- a reusable library (`src/` → `lib/`) with subpath exports `@nquangit/f-kit/core`, `/android`, `/ios`, `/flutter`, `/native` and `/analyze`;
- a sample agent (`agent/` → `dist/agent.js`);
- a project initializer (`frida-new-project`) that scaffolds simple JavaScript, structured TypeScript or combined projects;
- a REPL namespace (`$fk`) with tab completion for native modules, Java classes and Objective-C classes.

The detailed per-function reference is [docs/API_REFERENCE.md](https://github.com/nquangit/f-kit/blob/main/docs/API_REFERENCE.md). These pages are task-oriented.

## Features

| Area | What you get |
|------|--------------|
| Agent runner | `runAgent(config, modules)`: one logger per module, module setup isolation, teardown on `unload()`, runtime parameters via `frida -P` |
| Android | SSL-pinning bypass, CA re-pinning, root bypass, JNI `RegisterNatives` monitor, `withJava` / `installJavaMethodHook` |
| iOS | SSL-pinning bypass (SecTrust, BoringSSL, delegate challenges, AFNetworking/TrustKit), jailbreak bypass, `withObjC` / `hookObjCMethod`, app and class inspection |
| Flutter | Redirect IPv4 `connect()` of selected hosts to Burp (Android and iOS) |
| Analysis | Spawn-safe passive analysis, observe-only detection hooks, file-I/O monitor |
| Native | Module/export lookup, `attachExport`, safe memory reads and hexdump |
| REPL | `$fk.help()`, `$fk.mods`, `$fk.classes`, `$fk.objc`, quick commands (`.trace`, `.jtrace`, `.otrace`, ...), `fk-repl` completer |

Android modules idle when no Java VM is present; iOS modules idle when the Objective-C runtime is missing. One agent can be loaded on either platform.

## Quick links

- [Installation](Installation)
- [Quick Start: Android](Quick-Start-Android)
- [Quick Start: iOS](Quick-Start-iOS)
- [Project Initializer](Project-Initializer)
- [REPL](REPL)
- [Modules](Modules)
- [iOS Internals](iOS-Internals)
- [Extending](Extending)
- [Releasing](Releasing)
- [Troubleshooting](Troubleshooting)

Other docs in the repo: [Implementation Guide](https://github.com/nquangit/f-kit/blob/main/docs/IMPLEMENTATION_GUIDE.md), [Project Initializer reference](https://github.com/nquangit/f-kit/blob/main/docs/PROJECT_INITIALIZER.md), [Extending Guide](https://github.com/nquangit/f-kit/blob/main/docs/EXTENDING.md), [Publishing](https://github.com/nquangit/f-kit/blob/main/docs/PUBLISHING.md).

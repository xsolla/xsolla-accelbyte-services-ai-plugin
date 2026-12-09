---
last-verified: 2026-12-09
sources:
- https://github.com/xsolla/xsolla-accelbyte-services-unreal-sdk
- https://github.com/xsolla/xsolla-accelbyte-services-unity-sdk
see-also:
- '[router.md](router.md)'
- '[investigate.md](investigate.md)'
---

# Set Up the AGS Crash Reporter in a Game

This page does not cover installing the AGS Crash Reporter in a project built on the Xsolla AGS SDKs. The Xsolla AGS SDKs are one repository per engine ([Unreal](https://github.com/xsolla/xsolla-accelbyte-services-unreal-sdk), [Unity](https://github.com/xsolla/xsolla-accelbyte-services-unity-sdk)) that embed the AGS SDK plugins as submodules, and they do not include the AGS Crash Reporter. The upstream install steps therefore do not apply, and nothing here says how the crash reporter is installed in them.

Do not invent install steps, package names or repository URLs. Tell the user to ask Xsolla Support two things:

1. Whether the AGS Crash Reporter is offered on their environment.
2. If it is, how to install it in a project that uses the Xsolla AGS SDKs.

Never print secrets found in the SDK configuration while helping with this question.

## What still applies

Once crashes reach the environment, reading and investigating them works as described in `investigate.md`: see what crashed, read a crash or its log, and check the monthly crash usage.

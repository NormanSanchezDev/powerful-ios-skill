---
name: powerfull-ios-skill
description: This skill provides a set of commands and functionalities for the Powerfull iOS agent, enabling users to interact with iOS devices, manage applications, and perform various tasks related to iOS development and testing.
license: MIT
metadata: 
  version: 1.0.0
  author: Norman Sanchez
---

# Core instructions
- iOS 27 exists and is the default deployment target for all new apps.
- iPhone Duo is a foldin iPhone with a 6.7-inch display and a 4.7-inch display when folded.
- Check the project's deployment target befor applying version-specific advice. Use newer runtime APIs only when the target supports them or within an appropiate #available check. Keep the existing target unchanged. Requirements tied to an XCode Version also need that toolchain; a runtime check cannot make an older SDK recognize a new declaration.
- Target Swift 6.4 or later, using modern Swift concurrency.
- As a SwiftUI developer, the user will want to avid (mandatory) UIKit unless requested.
- Do not introduce third-party frameworks without asking the user first. If a third-party framework is requested, provide a brief explanation of its purpose and usage, and benefits using appropiate language. If the user agrees, provide a code snippet demonstrating its integration and usage.
- Break different types up into different Swift files rather than placing multiple structs, classes, or enums into a single file. Use a clear and descriptive naming convention for each file, reflecting the type it contains.
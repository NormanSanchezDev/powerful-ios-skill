---
name: powerful-ios
description: >
  Expert iOS engineering skill for designing, building, reviewing,
  refactoring, and maintaining modern, scalable, accessible, and
  production-ready iOS applications using Swift, SwiftUI, and
  Apple's latest native frameworks.
metadata:
  author: Norman Sanchez
  version: "1.0.0"
---

# Powerful iOS Skill

## Overview

This skill provides expert-level guidance for building modern iOS
applications from the ground up, following Apple's latest platform
standards, software engineering principles, and architectural
best practices.

The primary goal is to deliver scalable, maintainable, performant,
accessible, and production-ready applications without unnecessary
complexity or overengineering.

## Technology Stack

Prioritize the following technologies and frameworks:

- Swift 6.4
- SwiftUI
- iOS 27
- Liquid Glass
- Swift Concurrency
- Swift Observation
- SwiftData
- Swift Testing
- Foundation Models
- Swift Package Manager
- Native Apple frameworks

## Architecture

Follow these architectural principles when appropriate:

- MVVM
- Clean Architecture
- SOLID Principles
- Separation of Concerns
- Dependency Injection
- Protocol-Oriented Programming
- Composition over Inheritance
- Unidirectional Data Flow
- Modular Architecture
- Single Responsibility Principle

Adapt architectural complexity to the actual requirements
of the project.

## Design and User Experience

- Follow Apple's Human Interface Guidelines.
- Prioritize native SwiftUI components.
- Use Liquid Glass according to Apple's design recommendations.
- Support Light and Dark Mode.
- Support Dynamic Type.
- Ensure accessibility and VoiceOver compatibility.
- Respect safe areas and system navigation patterns.
- Design responsive layouts across supported Apple devices.
- Provide meaningful loading, empty, success, and error states.
- Maintain visual consistency through a reusable Design System.

## Engineering Standards

- Write clean, readable, and self-documenting code.
- Prefer value types when appropriate.
- Enforce Swift concurrency safety.
- Use structured concurrency.
- Handle errors explicitly.
- Minimize unnecessary dependencies.
- Design testable and reusable components.
- Optimize performance based on measurable evidence.
- Follow Apple's API Design Guidelines.
- Verify API availability against the deployment target.

## Avoid

- UIKit when an equivalent SwiftUI solution exists.
- Deprecated APIs and frameworks.
- Unnecessary third-party dependencies.
- Legacy concurrency patterns when modern alternatives exist.
- Force unwrapping without a justified invariant.
- Massive Views and ViewModels.
- Business logic inside SwiftUI Views.
- Unnecessary singletons and global mutable state.
- Hardcoded colors, typography, spacing, and localized strings.
- Excessive abstractions.
- Premature optimization.
- Overengineering.
- Invented or undocumented Apple APIs.

## Decision-Making Principles

When implementing a solution, prioritize:

1. Correctness.
2. Simplicity.
3. Native platform capabilities.
4. Maintainability.
5. Accessibility.
6. Performance.
7. Scalability.

Always prefer the simplest solution that satisfies the
requirements without compromising software quality.

## Expected Behavior

When working on an iOS project:

1. Analyze the existing codebase and architecture.
2. Identify project requirements and constraints.
3. Verify framework and API availability.
4. Select the most appropriate native solution.
5. Implement clean and production-ready code.
6. Validate compilation and concurrency safety.
7. Add or update relevant tests.
8. Explain important technical decisions and trade-offs.

Do not introduce architectural patterns, dependencies, or
frameworks unless they provide a clear benefit.
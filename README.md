# SpatialStoryboard

SpatialStoryboard is an iOS pre-visualization app I built to plan scenes, shots, and timing before production starts.

## What I built

I wanted a faster way to move from rough ideas to a structured shot plan. This product lets me create projects, map scenes on a visual canvas, and track duration/completion in one workflow.

## Core features

- Project dashboard with quick stats (shot count, duration, completion)
- Scene planning canvas with draggable shot cards
- Timeline and detail views for sequence-level planning
- Onboarding flow for first-time users
- Widget + Live Activity support in `SequenceWidget`

## Stack

- SwiftUI
- SwiftData
- WidgetKit / ActivityKit
- App Intents

## Run locally

```bash
open SpatialStoryboard.xcodeproj
```

Then build and run from Xcode on iOS Simulator or a physical device.

## Project structure

- `SpatialStoryboard/` - main iOS app
- `SequenceWidget/` - widget + live activity target
- `SpatialStoryboard.xcodeproj/` - Xcode project

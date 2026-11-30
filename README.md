# Godot Mobile Studio

Godot Mobile Studio is a planned Android-focused distribution of the Godot editor, with a touch-friendly interface for phones and tablets.

## Goals

- Start from the real, open-source Godot Android editor rather than imitate it in a web page.
- Make common editor controls easier to use on a touchscreen.
- Provide an optional on-screen pointer and mouse buttons for interfaces that need them.
- Keep project files accessible and make Git-based project workflows easier on Android.
- Build and publish test APK artifacts through GitHub Actions.

## Current status

This repository is at the planning and source-integration stage. It does **not** contain a working APK yet. The first milestone is to identify and pin a compatible upstream Godot source revision and verify the documented Android editor build process before adding a build workflow.

## Development notes

See [the Android editor integration plan](docs/ANDROID_EDITOR_PLAN.md).

Godot is an independent open-source project. This project must preserve applicable upstream license notices and clearly identify any modifications.

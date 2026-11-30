# Android editor integration plan

## Product direction

Build a customized Android package based on the real Godot editor for Android. A separate launcher that merely opens another app would not provide the integrated touch controls this project is aiming for.

## Milestones

1. **Verify the upstream base**
   - Review the official Godot Android editor source and build documentation.
   - Choose a stable upstream revision and record its exact commit.
   - Confirm which editor features are supported on Android.

2. **Reproduce an unmodified build**
   - Set up the required Android SDK/NDK and build dependencies in a GitHub Actions runner.
   - Build an unmodified upstream editor first.
   - Store build logs and make the APK available as a workflow artifact for testing.

3. **Add mobile usability improvements**
   - Design large, reachable touch controls.
   - Add an optional floating pointer with tap, secondary-click, and scroll interactions where Android permits.
   - Add an accessible shortcut/keyboard panel.
   - Keep overlays out of the way of the editor canvas and native dialogs.

4. **Test and distribute**
   - Test on real Android devices with different screen sizes.
   - Document known limitations and supported architectures.
   - Publish signed release builds only after repeatable testing.

## Important constraints

- Do not claim that the desktop editor experience is fully available on Android.
- Do not create a workflow that pretends an export-template build is an editor APK.
- Do not commit signing keys, passwords, API tokens, or other secrets.
- Preserve Godot's license and third-party notices. Review license obligations before distributing modified binaries.

## First technical checkpoint

Before writing an APK workflow, verify the current official instructions for compiling the Android editor itself. The build target, required SDK/NDK versions, and supported architectures must come from the selected upstream revision, not assumptions.

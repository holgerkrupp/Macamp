# Macamp: Platform support

**Repository type:** Native app.

The checked-in target/project is the source of truth. Verify the selected scheme and destination for the affected flow.

## Build settings observed in source

These are values found in checked-in configurations, not a release matrix. They can differ by target/configuration. Use the actual build settings for the app, extension, package or test under change.

- [project.pbxproj](../Macamp.xcodeproj/project.pbxproj): `SDKROOT = macosx`, `SUPPORTED_PLATFORMS = macosx`, `MACOSX_DEPLOYMENT_TARGET = 15.0`.

## Source of truth

- [project.pbxproj](../Macamp.xcodeproj/project.pbxproj)
- [README.md](../README.md)

Do not raise or lower minimum versions, add device families, or imply shipping support as part of a documentation-only change. Gate newer APIs by availability when needed and test a fallback on the oldest supported destination. Only mark an integration supported after checking the relevant target and runtime.

# Macamp: Integration definitions

Treat MusicKit authorization, local file access and the demo provider separately. Unavailable media must not prevent use of the other providers.

## Capability evidence

These are declarations, not proof of provisioning, runtime success, App Review approval or production availability.

- [Macamp.entitlements](../Macamp/Macamp.entitlements)

Observed entitlement keys include `com.apple.security.app-sandbox`, `com.apple.security.files.user-selected.read-write`, `com.apple.security.network.client`.

## Existing integration contracts

- [agentic.md](../agentic.md)
- [SecurityAndPrivacy.md](../Documentation/SecurityAndPrivacy.md)

## Definition required for a new integration

Record the user entry point; supported target and build type; input/output and data owner; permissions, secrets and retention; whether the action reads or writes; denial, offline and cancellation behavior; and an automated and real-device or service validation step as applicable. Never place secrets or personal fixture data in documentation. Treat App Intents, Shortcuts, MCP, widgets, Handoff and deep links as opt-in work, not requirements or enabled features.

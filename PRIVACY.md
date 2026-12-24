# SYNQ privacy notes (public beta)

SYNQ is a local-first wellness app. In the current beta, profile data, workout logs, journal entries, imported history and compatible sensor readings are processed and saved locally. No developer-operated health-data service, advertising SDK or developer account system was identified in the application source.

Bluetooth is used to read available measurements from your selected wearable. Apple Health is optional and read-only, with user authorization. Revoking permission or disconnecting stops future access; previously imported local data may remain. User-directed exports may contain private information and are handled by the destination you choose. Local storage may be excluded from device backup; make supported backups before changing signing or removing the app.

Do not post health data, private logs, credentials or pairing files to GitHub. For privacy questions, contact the maintainer through the project's GitHub profile or use a sanitized issue report. This beta does not diagnose or treat conditions and is not intended for medical decisions.

---
'bulkit': patch
---

`Channel` gains `revokedAt` (ISO date-time or `null`): set when the platform's access to the account was revoked by its owner outside Bulkit (YouTube today). A revoked channel has `needsReconnect: true`, a generic `name` and a null `username`, because its platform data was deleted. Stats and post-metrics descriptions now explain that a YouTube channel's readings, video links and errors are deleted when it is disconnected or revoked. Types only, no runtime change.

`Platform` gains `deletesDataOnDisconnect` (boolean): `true` where the platform's terms require deleting what its API returned once access ends (YouTube today). Disconnecting such a channel, or the owner revoking access, deletes its engagement readings and remote links, and its publications leave stats.

## 0.3.0 - 2026-11-05

### Changed

- Updated the native client mod to Minecraft 1.26.60.5 and LeviLamina 26.60.0.
- Limited the release dependency to LeviLamina 26.60.x and updated the archive name for Minecraft 26.60.
- Adapted block interactions, hand-slot handling, container lifetimes, and native sign/item rendering to the 26.60 APIs.
- Updated custom recipe loading for the asynchronous resource queue, preserving pack priority and discarding cancelled loads.

### Fixed

- Fixed a crash when rendering a newly placed canvas sign caused by an incorrect native texture pointer layout.

## 0.2.0 - 2026-10-17

### Added

- Added the missing item recipes.
- Added new creative inventory groups.

### Fixed

- Fixed planting crops playing the default sound instead of the vanilla crop planting sound.
- Fixed block destruction particles using the update block texture.
- Fixed placing wild rice by hand only placing its lower half.

## 0.1.0 - 2026-10-15
### Added

- First release.

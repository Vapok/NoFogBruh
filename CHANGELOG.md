# 2.1.8 - Store Packaging & Dependency Alignment
* **Compatibility**: Updated internal dependencies and store build packaging.

<details>
<summary><b>2.0 Changelog History (Valheim Release)</b> (<i>click to expand</i>)</summary>



### 2.1.7 - Valheim 1.0.32 Update & Dependency Alignment
* **Compatibility**: Updated Jotunn to 2.30.3 and dependencies for Valheim 1.0.32 stability.

### 2.1.6 - Valheim 1.0.30 Update & Dependency Alignment
* **Compatibility**: Updated dependencies for Valheim 1.0.30 stability.
### 2.1.5 - Valheim 1.0.21 Update & Dependency Alignment
* **Documentation**: Added AI transparency audit disclosure to README.
* **Compatibility**: Updated dependencies for Valheim 1.0.21 and BepInEx 5.4.2360.




### 2.1.4 - Dependency Updates & Valheim 1.0.20 Alignment
* **Compatibility**: Updated internal dependencies for stability and Valheim 1.0.20 compatibility.

### 2.1.3 - Startup Screen Stability & Dependency Updates
* Fixed an issue where the game startup screen could cause errors or fail to show under certain mod loading conditions.
* Updated internal dependencies for stability.

### 2.1.2 - Scene Stability & Error Prevention
* **Scene Transition Stability**: Fixed an issue where changing scenes or starting up could trigger an invalid scene error.
* **Rendering Reliability**: Added safeguards around camera effects during early loading to prevent startup crashes.

### 2.1.1 - Compatibility Stability
* **Compatibility Stability**: Updated dependencies for third party mod compatibilities.

### 2.1.0 - Weather Events Management
* **Weather Events Management**: Added granular control over individual weather events, allowing players and server admins to selectively turn off specific weather types while keeping clear skies.
* **Organized Weather Groups**: Settings are neatly organized into four separate configuration sections: World Weather, Boss Weather, Dungeon Weather, and Base Raids.
* **Instant Real-Time Transitions**: Changing weather settings takes effect immediately in-game, clearing disabled weather conditions on the fly without waiting for weather timers to expire.
* **Server Synchronization**: Weather event settings are synchronized with servers so all players in multiplayer share consistent conditions.

### 2.0.10 - Dependency Updates & Stability
* Standardized dedicated server checks for better stability.
* Updated internal dependencies for stability.

### 2.0.9 - Dependency Updates & Stability
* **Configuration Sync**: Resolved a library configuration synchronization issue.
* **Dependency Updates**: Updated Jotunn to 2.30.2 and internal dependencies for stability.
* **Stability**: Re-verified fog suppression and performance on Valheim 1.0.15.

### 2.0.8 - Performance Optimization & Frame Rate Fix
* **Major Performance Fix**: Fixed an issue where the game lost frame rate whenever the mod was loaded.
* **Instant Setting Updates**: Changing fog options in the game menus now updates atmospheric effects immediately without performance hiccups.
* **Snow Glint Optimization**: Improved game update efficiency when snow glint is turned off.
* **Dedicated Server Safety**: Ensured server-side settings load properly on dedicated servers while bypassing unnecessary visual checks.

### 2.0.7 - Valheim 1.0.15 Alignment & Internalized Dependency Updates
* **Valheim 1.0.15 Alignment**: Updated game assembly references and internalized `Vapok.Valheim.Common` 3.13.1015.
* **Localization & Stability**: Re-synchronized 35-language splash localizations and verified patch compatibility.

### 2.0.6 - Splash Window Updates & Valheim 1.0.14 Alignment
* **Splash Window Updates**:
  * Telemetry is now unchecked when first loaded (Opt-In visibility)
  * Added Send Error Logs (Opt-Out)
  * Privacy Policy is now available directly in-game
  * Added Data Disclaimers on hover over checkboxes for transparency on what data is sent
* **Valheim 1.0.14 Alignment**: Updated game assembly references and internalized `Vapok.Valheim.Common` 3.12.1014.


### 2.0.5 - Jewelcrafting Font Compatibility
* Fixed: Jewelcrafting packages it's own font which was overriding part of a vanilla font, causing the Splash screen to appear blank.
### 2.0.4 - Updated README with Telemetry Information
* Updated the README.md with Anonymous Telemetry information per request of mod stores.

### 2.0.3 - Unified Splash Screen & Telemetry Controls
* **Unified Startup Splash Screen**: Integrated with a centralized startup splash screen.
  * Added configurable `Show on Game Startup` which can be enabled or disabled in the configuration file.
* **Anonymous Telemetry**: 
  * Added configurable `Enable Anonymous Telemetry` configuration which can be enabled or disabled in the configuration file.
    * Defaults to enabled with auto-opt-in on launch. Uncheck to Opt-Out
    * ANONYMOUS DATA ONLY - I track version number and usage data. No personal data is ever collected. For more information, see the [Privacy Policy](https://vapok.io/privacy-policy/).

### 2.0.1 - Dependency & Compatibility Maintenance
* **Dependency Updates**: Updated Jotunn and BepInEx runtime package bindings.
* **Compatibility Maintenance**: Verified compatibility against the latest Valheim 1.0 release.
* **Documentation Improvements**: Standardized README, user guides, and technical patch documentation.

### 2.0.0 - Valheim 1.0 Release & Biome Categorization
* **Valheim 1.0 Support**: Fully updated and verified for Valheim 1.0.
* **Deep North Support**: Added configuration toggles for Deep North Global Mist and occlusion effects.
* **Snow Glint Control**: Added toggle to suppress blinding snow surface glint and specular reflections across snow biomes.
* **Blizzard & Snowstorm Mist**: Added toggle to remove dense blizzard and snowstorm fog particle arrays.
* **Volumetric Particle Mist**: Added support for suppressing dynamic particle mist and distant fog emitters.
* **Configuration Reorganization**: Categorized all configuration options neatly by Biome (General, Ocean, Black Forest, Mountain, Mistlands, Ashlands, Deep North).
* **Performance Optimizations**: Eliminated fixed-update overhead and optimized fog component lookup routines.
* **Bug Fixes**: Fixed environment particle type handling.

</details>

<details>
<summary><b>1.0 Changelog History (Valheim Early Access)</b> (<i>click to expand</i>)</summary>

### 1.1.6 - Updating Dependencies
* Updated all dependencies to latest versions.

### 1.1.5 - Mistlands Mist Object Path Fix
* Corrected GameObject path for Mistlands Mist following game hierarchy changes.

### 1.1.4 - Error Handling
* Added defensive null checks around fog emitter lookups to prevent non-critical log messages.

### 1.1.3 - Biome Mist Settings
* Added toggles to disable Troll Cave Ground Mist, Mistlands Mist Clouds, and Ashlands atmospheric mist.
* Made select visibility settings ServerSync-controlled for dedicated server admins.

### 1.1.2 - Additional Fog Elements
* Added suppression support for additional fog elements introduced in Valheim updates.

### 1.1.1 - Package Version Maintenance
* Updated Thunderstore dependencies and versioning.

### 1.1.0 - Jotunn Migration
* Transitioned to Jotunn library and updated for Valheim 0.221.4.

### 1.0.6 - Valheim 0.217.28 Maintenance
* Updated for Valheim 0.217.28.

### 1.0.5 - Valheim 0.217.19 Maintenance
* Updated for Valheim 0.217.19.

### 1.0.4 - Valheim 0.217.14 Maintenance
* Updated for Valheim 0.217.14.

### 1.0.3 - Valheim 0.216.9 Maintenance
* Updated for Valheim 0.216.9.

### 1.0.2 - Valheim & BepInEx Updates
* Updated for Valheim 0.214.2 and BepInEx 5.4.21.

### 1.0.1 - Logging Cleanup
* Removed debug warning statements left in release builds.

### 1.0.0 - Initial Release of NoFogBruh
* Initial release of atmospheric fog and mist suppression mod.
* Added toggle controls for Fog, Ambient Occlusion, Ground Mist, Clouds, Ocean Mist, Distant Fog, and Mist Emitters.

</details>

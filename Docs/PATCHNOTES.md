# 2.1.8 - Store Packaging & Dependency Alignment
* **Dual-Flavor Store Build Pipeline**:
  * Updated internalized dependency `Vapok.Valheim.Common` to `3.1032.2`.
  * Added MSBuild `StoreTarget=Hexium` configuration so Thunderstore `Release` builds link the clean public NuGet package while Hexium, Nexus Mods, and GitHub Releases link the guarded `Hexium` build.

# 2.1.7 - Valheim 1.0.32 Update & Dependency Alignment
* **Dependency & Engine Alignment**:
  * Updated internalized dependency `Vapok.Valheim.Common` to 3.1032.1.
  * Updated `JotunnLib` to 2.30.3 and aligned game assembly references to Valheim 1.0.32.

# 2.1.6 - Valheim 1.0.30 Update & Dependency Alignment
* **Dependency & Engine Alignment**:
  * Updated internalized dependency `Vapok.Valheim.Common` to 3.1030.1.
  * Aligned game assembly references to Valheim 1.0.30.

# 2.1.5 - Valheim 1.0.21 Update & Dependency Alignment
* **Dependency & Engine Alignment**:
  * Inherited `VapokModBase` to declare `[BepInIncompatibility("IAmOnTheInternetAndItIsScary.NoPopUpsInMyValheim")]`.
  * Updated internalized dependency `Vapok.Valheim.Common` to 3.1021.2.
  * Aligned game assembly references to Valheim 1.0.21 and BepInEx 5.4.2360.

# 2.1.4 - Dependency Updates & Valheim 1.0.20 Alignment
* **Dependency & Engine Alignment**:
  * Updated internalized dependency `Vapok.Valheim.Common` to 3.1020.1.
  * Aligned game assembly references to Valheim 1.0.20.

# 2.1.3 - Startup Screen Stability & Dependency Updates
* **Startup Screen Stability**:
  * In `Vapok.Valheim.Common` 3.1017.1, resolved `NullReferenceException` in `ModSplashManager` during startup notice display and component destruction ([NOFOGBRUH-B](https://vapok-gaming.sentry.io/issues/NOFOGBRUH-B)).
* **Dependency & Engine Alignment**:
  * Updated internalized dependency `Vapok.Valheim.Common` to 3.1017.1.
  * Aligned game assembly references to Valheim 1.0.17.

# 2.1.2 - Scene Stability & Error Prevention
* **Prefab Scene Lifecycle Invariant (`FogTargetManager`)**:
  * Resolved Unity 6 `ArgumentException: The scene is invalid.` triggered when `LocationList.GetAllLocationLists()` enumerates pre-warmed prefab assets in memory during mod initialization and startup.
  * Added `locList.gameObject.scene.IsValid()` and `found.gameObject.scene.IsValid()` guards in `FogTargetManager.ResolveTargets()` to strictly restrict location list transform resolution to active scene instances, preventing cached references to uninstantiated prefab assets.
  * Guarded `FogTargetManager.ApplyTarget()` with `target.Target.scene.IsValid()` and exception handling to prevent invalid scene mutations during scene transitions or teardown.
* **Defensive Configuration Access (`DisableFogComponent` & `WeatherEventsComponent`)**:
  * Added defensive null checks across `SetFogSetting`, `SetAmbientSetting`, and all camera pre-render postfix hooks in `DisableFogComponent` to eliminate `NullReferenceException` risks during early camera frame rendering before configuration registration completes.
  * Added defensive `config != null` evaluation in `WeatherEventsComponent.IsEnvironmentEnabled()`.

# 2.1.1 - Compatibility Stability
* **Compatibility Stability**: Updated dependencies for third party mod compatibilities.

# 2.1.0 - Weather Events Management
* **Weather Events Management Component (`WeatherEventsComponent`)**:
  * Implemented `WeatherEventsComponent` to provide granular, server-synchronized toggling for natural weather environments, boss environments, dungeon interiors, and raid weather.
  * Preserved `"Clear"` weather variants (`Clear`, `Twilight_Clear`, `Heath clear`, `Mistlands_clear`, `Ashlands_Ashrain_Clear`) as permanent invariant fallbacks across all biomes.
* **4-Way Configuration Categorization**:
  * `Weather Events - World`: Ambient biome weather (`Misty`, `DeepForest Mist`, `Rain`, `LightRain`, `ThunderStorm`, `SwampRain`, `Snow`, `SnowStorm`, `Twilight_Snow`, `Twilight_SnowStorm`, `Mistlands_rain`, `Mistlands_thunder`, `Ashlands_Misty`, `Ashlands_Ashrain`, `Ashlands_Cinderrain`, `Ashlands_Storm`, `Ashlands_Meteorshower`, `Ashlands_Seastorm`, `Ashrain`, `Darklands_dark`, `nofogts`).
  * `Weather Events - Boss`: Arena fight environments (`Eikthyr`, `Eikthyr_no_lightning`, `GDKing`, `Bonemass`, `Moder`, `GoblinKing`, `Queen`, `Fader`, `DN_Bossroom`).
  * `Weather Events - Dungeon`: Interior crypt and dungeon environments (`Crypt`, `SunkenCrypt`, `Caves`, `CavesHildir`, `CryptHildir`, `InfectedMine`).
  * `Weather Events - Raid`: Invasion and raid environments (`Ghosts`, `JotunInvasion_meadows`, `JotunInvasion_blackforest`, `JotunInvasion_swamp`, `JotunInvasion_mountain`, `JotunInvasion_plains`, `JotunInvasion_mistlands`, `Morkhalla`, `TheHollow`).
* **Multi-Stage Engine Interception**:
  * Added Harmony Postfix on `EnvMan.GetAvailableEnvironments` to filter candidate weather lists prior to `SelectWeightedEnvironment`, inserting fallback clear environments if all options in a biome are disabled.
  * Added Harmony Postfix on `EnvMan.GetEnvironmentOverride` to cancel disabled overrides (including debug environment strings `m_debugEnv` set via console).
  * Added Harmony Prefixes on `EnvMan.QueueEnvironment(string)` and `EnvMan.QueueEnvironment(EnvSetup)` to redirect any queued disabled environments to clear fallback.
  * Added Harmony Prefix on `EnvMan.SetForceEnvironment` to intercept forced environment strings.
  * Added Harmony Prefix on `EnvMan.SetEnv` to substitute clear fallback on active frame, immediately triggering `SetParticleArrayEnabled` cleanup on active weather particle systems and resetting cloud material alpha.
  * Added Harmony Postfixes on `EnvMan.Awake` and `EnvMan.AppendEnvironment` to dynamically discover and register modded weather environments into the appropriate configuration category.
* **Real-Time Configuration Hot-Reload**:
  * Implemented `OnWeatherSettingChanged` handler that clears active `m_debugEnv` and `m_forceEnv` if disabled.
  * Directly reassigns `m_currentEnv` with `m_forceInstantEnvSwitchTimer = 2f` and `m_environmentPeriod = -1L` to force zero-delay weather recalculation upon setting change.

# 2.0.10 - Dependency Updates & Stability
* **Server Hardening**:
  * Standardized headless dedicated server detection to `GUIManager.IsHeadless()` across `NoFogBruh`, `DisableFogComponent`, and `FogTargetManager`.
* **Library Updates**:
  * Internalized `Vapok.Valheim.Common` 3.22.1016.
  * Updated game assembly references to 1.0.16.

# 2.0.9 - Internalized Library & Dependency Updates
* **Library Configuration Synchronization (`Vapok.Valheim.Common`)**:
  * Updated internalized `Vapok.Valheim.Common` to 3.21.1015.
  * Resolves dedicated server issue where admin-only synchronized configurations were stuck in `ReadOnly = true` mode, preventing authorized server admins from editing mod settings in `ConfigDrawers`.
  * Synchronizes admin status immediately upon receiving `ZNet.RPC_AdminList`.
* **Dependency Updates**:
  * Updated internalized `Vapok.Valheim.Common` to 3.21.1015.
  * Updated `JotunnLib` dependency to 2.30.2.
* **Compatibility Verification**:
  * Audited weather particle hooks and headless dedicated server safety.

# 2.0.8 - Performance Optimization & Frame Rate Fix
* **Eliminated Per-Frame Scene Traversal**:
  * Resolved critical frame rate regression where `EnvManSetEnvPatch.Postfix` executed 20 unconditional `GameObject.Find` calls per physics tick (50Hz / 1,000 traversals per second).
  * Implemented `FogTargetManager` with hierarchical transform resolution (`_environmentRoot.Find`) and direct `LocationList.GetAllLocationLists()` registry lookup.
  * Cached resolved native `GameObject` pointers to replace string path searches with $< 50\text{ ns}$ pointer and boolean state comparisons.
  * Tied state application to `ConfigEntry.SettingChanged` events and weather transition events (`env.m_envObject != _lastEnvObject`), with throttled 3-second background polling during world generation.
* **Snow Glint Property Optimization**:
  * Cached `_snowGlintStrengthId = Shader.PropertyToID("_SnowGlintStrength")` in `EnvManUpdatePatch.Postfix` to eliminate per-frame string property name hashing.
* **Dedicated Server & Headless Runtimes**:
  * Added headless detection (`SystemInfo.graphicsDeviceType == GraphicsDeviceType.Null`) in `NoFogBruh.Awake` to immediately initialize `ConfigRegistry` and load server configuration on dedicated servers without waiting for `FejdStartup`.
  * Added headless bypass guards across `FogTargetManager` and `DisableFogComponent` patches to ensure headless servers never execute client-only visual lookups.
  * Added `FogTargetManager.Reset()` hook in `FejdStartupAwakePatch.Prefix` to clear cached scene references when players return to the main menu.
* **Code Architecture & Cleanup**:
  * Refactored Harmony patch classes and methods to `private static`.
  * Removed lazy `var` keywords and replaced with explicit types across all patched routines.
  * Added `FogTargetManager.Reset()` cleanup hook in `NoFogBruh.OnDestroy` to release references across scene lifecycles.

# 2.0.7 - Valheim 1.0.15 Alignment & Internalized Dependency Updates
* **Valheim 1.0.15 Alignment**:
  * Aligned publicized game assembly and UnityEngine references to Valheim 1.0.15.
  * Updated internalized `Vapok.Valheim.Common` dependency to 3.13.1015.
* **Stability & Localization**:
  * Synchronized all 35 game localizations for splash screen and configuration registry.
  * Audited environment fog suppression and particle mist controllers against game version 1.0.15.

# 2.0.6 - Splash Window Updates & Valheim 1.0.14 Alignment
* **Splash Window Updates**:
  * Updated telemetry default to unchecked on first launch (Opt-In).
  * Added Send Error Logs toggle (Opt-Out) to capture anonymous crash diagnostics and error reports.
  * Added in-game scrollable Privacy Policy overlay with responsive mouse wheel support.
  * Added interactive tooltip data disclaimers on checkbox hover.
* **Valheim 1.0.14 Alignment**:
  * Aligned publicized game assembly and UnityEngine references to Valheim 1.0.14.
  * Updated internalized  dependency to 3.12.1014.

# 2.0.5 - Jewelcrafting Font Compatibility
* **Compatibility Fix**: Fixed issue where Jewelcrafting packages its own font which was overriding part of a vanilla font, causing the Splash screen to appear blank.
* **Vapok.Common Dependency Bump**: Updated internalized dependency to `Vapok.Valheim.Common` 3.11.1012.

# 2.0.4 - Updated README with Telemetry Information
* **Documentation Update**: Updated the README.md with Anonymous Telemetry and Privacy section per request of mod stores.
* **Vapok.Common Dependency Bump**: Updated internalized dependency to `Vapok.Valheim.Common` 3.9.1012.

# 2.0.3 - Unified Splash Screen & Telemetry Controls
* **Unified Startup Splash Screen & Telemetry**:
  * Updated `Vapok.Valheim.Common` dependency reference to `v3.5.1012`.
  * Registered mod metadata with centralized `ModSplashManager`.
  * Added `ShowSplashOnStartup` and `Enable Anonymous Telemetry` configuration bindings to `ConfigRegistry`.

# 2.0.1 - Dependency & Compatibility Maintenance
* **Runtime & Dependency Updates**:
  * Synchronized package manifest and project references with Jotunn `2.30.0` and BepInEx `5.4.2350`.
  * Verified build pipeline and ILRepack bundling with `Vapok.Valheim.Common` `3.2.1012`.
* **Compatibility & Documentation**:
  * Validated scene fog suppression against current Valheim 1.0 builds.
  * Standardized mod documentation, changelog tiers, and Thunderstore release staging.

# 2.0.0 - Valheim 1.0 Release & Biome Categorization
* **Valheim 1.0 Compatibility & Core Updates**:
  * Updated assembly references for Valheim 1.0 (`1.0.12`), BepInEx 5.4.2350, and Jotunn 2.30.0.
  * Rebuilt on .NET Framework 4.8.
  * Bundled `Vapok.Valheim.Common` 3.2.1012 via ILRepack.
* **Biome-Specific Fog & Mist Systems**:
  * Added Deep North support with configuration toggles for Deep North Global Mist and `FaderFX` occlusion layers.
  * Implemented Snow Glint control to suppress specular surface reflections across Mountain and Deep North snowfields.
  * Added Blizzard & Snowstorm mist toggles to suppress dense storm particle emitter arrays during blizzard weather events.
  * Added support for suppressing dynamic volumetric particle mist (`ParticleMist`) and distant atmospheric fog emitters (`DistantFogEmitter`).
* **Harmony Patch & Performance Optimizations**:
  * Fixed a parameter type mismatch bug in the `EnvMan.SetParticleArrayEnabled` Harmony prefix patch.
  * Eliminated fixed-update exception overhead by replacing per-frame scene traversal with event-driven fog component caching.
  * Categorized all configuration bindings neatly by biome (General, Ocean, Black Forest, Mountain, Mistlands, Ashlands, Deep North).

# 1.1.6 - Dependency Maintenance
* Updated all package references and runtime dependencies.

# 1.1.5 - Mistlands Mist GameObject Path Correction
* Corrected GameObject transform path resolution for Mistlands Mist following vanilla Unity hierarchy changes.

# 1.1.4 - Null Reference Exception Trapping
* Added defensive null checks and debug logging around fog emitter lookups to prevent non-critical NREs during scene transitions.

# 1.1.3 - Biome Fog Settings (Troll Cave, Mistlands, Ashlands)
* Added toggles for Troll Cave ground mist, Mistlands cloud layers, and Ashlands atmospheric mist.
* Made select visibility settings ServerSync-controlled for dedicated server administration.

# 1.1.2 - Fog Element Expansion
* Expanded suppression rules to cover newly introduced atmospheric fog elements.

# 1.1.1 - Versioning & Package Updates
* Synchronized Thunderstore package dependencies and manifest versioning.

# 1.1.0 - Jotunn Migration & ServerSync Transition
* Migrated configuration sync from standalone ServerSync to Jotunn JVL framework.
* Updated for Valheim 0.221.4.

# 1.0.6 - Valheim 0.217.28 Maintenance
* Updated for Valheim 0.217.28.

# 1.0.5 - Valheim 0.217.19 Maintenance
* Updated for Valheim 0.217.19.

# 1.0.4 - Valheim 0.217.14 Maintenance
* Updated for Valheim 0.217.14.

# 1.0.3 - Valheim 0.216.9 Maintenance
* Updated for Valheim 0.216.9.

# 1.0.2 - Valheim 0.214.2 & BepInEx Updates
* Updated for Valheim 0.214.2 and BepInEx 5.4.21.

# 1.0.1 - Logging Cleanup
* Removed lingering debug warning logs from release builds.

# 1.0.0 - Initial Release of NoFogBruh
* Initial release of atmospheric fog and mist suppression mod for Valheim.
* Added toggles for Ambient Occlusion, Ground Mist, Fog Clouds, Ocean Mist, Distant Fog, and Mist Emitters.

# 2.0.16 - Store Packaging & Dependency Alignment
* **Compatibility**: Updated internal dependencies and store build packaging.

<details>
<summary><b>2.0 Changelog History (Valheim Release)</b> (<i>click to expand</i>)</summary>



### 2.0.15 - Valheim 1.0.32 Update & Dependency Alignment
* **Compatibility**: Updated Jotunn to 2.30.3 and dependencies for Valheim 1.0.32 stability.

### 2.0.14 - Valheim 1.0.30 Update & Dependency Alignment
* **Compatibility**: Updated dependencies for Valheim 1.0.30 stability.
### 2.0.13 - Valheim 1.0.21 Update & Dependency Alignment
* **Documentation**: Added AI transparency audit disclosure to README.
* **Compatibility**: Updated dependencies for Valheim 1.0.21 and BepInEx 5.4.2360.




### 2.0.12 - Dependency Updates & Valheim 1.0.20 Alignment
* **Compatibility**: Updated internal dependencies for stability and Valheim 1.0.20 compatibility.

### 2.0.11 - Dependency Updates & Stability
* Updated internal dependencies for stability.

### 2.0.10 - Compatibility Stability
* **Compatibility Stability**: Updated dependencies for third party mod compatibilities.

### 2.0.9 - Dependency Updates & Stability
* Updated internal dependencies for stability.

### 2.0.8 - Performance Optimization, Dedicated Server Bypass & Stability
* **Configuration Sync**: Resolved a library configuration synchronization issue.
* **Performance Optimization**: Optimized mist rendering updates and cached boss defeat checks to eliminate frame rate drops.
* **Dedicated Server Bypass**: Disabled visual mist adjustments on headless dedicated servers to save server performance.
* **Dependency Updates**: Updated Jotunn to 2.30.2 and internal dependencies for stability.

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

### 2.0.0 - Valheim 1.0 Release & Performance Optimization
* **Valheim 1.0 Compatibility**: Updated for Valheim 1.0 (`1.0.12`), Jotunn 2.30.0, and `Vapok.Valheim.Common` 3.2.1012.
* **Performance Optimizations**: Completely eliminated per-frame scene searching and optimized particle mist material updates.
* **World Progression Tracking**: Streamlined Queen boss defeat detection and server synchronization.

</details>

<details>
<summary><b>1.0 Changelog History (Valheim Early Access)</b> (<i>click to expand</i>)</summary>

### 1.1.2 - Valheim 0.221.12 Maintenance & Epsilon Fix
* Updated to Valheim 0.221.12, `Vapok.Valheim.Common` 2.11.22112, and Jotunn 2.27.1.
* Fixed Mistlands "off" state comparison to use float epsilon tolerance for configuration transparency handling.

### 1.1.1 - Dependency Maintenance
* Updated runtime dependencies.

### 1.1.0 - Modifiable Mist Parameters
* Added configurable mist density settings allowing players and server admins to adjust Mistlands mist density from 0% to 100%.
* Added dedicated server configuration synchronization via ServerSync.

### 1.0.0 - Initial Release of The Queen's Dead Bruh!
* Initial release of automatic Mistlands mist clearing upon defeating The Queen boss on a world.

</details>

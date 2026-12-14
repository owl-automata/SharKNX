# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.21.0+74] - 2026-12-20

### New features
- Automatic diagnostic dashboard creation for devices
- 2-bit control dashboard widget: a switch selects Bit 1 and a button sends both bits, for DPT 2 priority controls and any 2-bit group address.
- Color status dashboard widget: shows the color, white and brightness an RGB, RGBW or tunable white light reports.

### Improved
- New ETS Project area and comm. object icons
- Value Status can display two-bit KNX values one bit at a time.
- Value Status can display four-bit KNX values (DPT 3 dimming and blind control) as direction and step.
- Value Status can display scenes (DPT 17 and DPT 18) as the scene number, and whether it was saved.
- Value Control can send DPT 20 modes (e.g. HVAC mode): picking such an address fills a button per mode.
- The Generics picker lists each control next to its matching status widget.
- Dashboard widget titles can wrap to two lines when space permits.

## [1.20.0+73] - 2026-11-25

### New features
- Project page: Devices tab shows the communication objects under each device
- Added documentation link to settings page
- Dashboards: Bus load widget, in a new Diagnostics category
- Fixed ETS Project communication object names

## [1.19.2+72] - 2026-11-02

### New features
- Added shortcuts option for dashboard widgets, in quick settings or home screen

### Fixed
- Scenes widget: More actions panel not showing scene buttons

## [1.18.4+70] - 2026-10-28

### Fixed
- ETS project parsing minor issues

### Improved
- ETS project parsing speed
- Dashboards runtime

## [1.18.3+69] - 2026-10-21

### New features
- Dashboard open on app start option
- Layout widget to group views
- Pin to dock for widgets in dashboard
- Dashboard widgets can have their own card color, and any custom color

### Improved
- Assistant understanding and capabilities
- Dashboard UI
- Widget forms: colors and icons in one Appearance section; Read on open next to the group addresses
- Translations: Shark Hunt types and hunt sections in every language; consistent German, French, Spanish and Italian wording

## [1.18.1+67] - 2026-10-15

### New features
- Visualization dashboards. Create dashboards with KNX controls. Create through app editor or with a .json file from anywhere. Share with other users or clients.

### Fixed
- Project settings - project language always defaulting to English
- Line scan result color uissue
- Minor UI color fixes
- Wrong discovery results on KNX IP secure

## [1.17.1+66] - 2026-09-27

### New features
- Project dashboard page and archive for loaded projects
- iOS and Android integration for .knxproj file opening through SharKNX app
- Alias creation page in assistant

### improved
- Assistant functionality and understanding
- UI & UX improvements

## [1.16.2+63] - 2026-09-20

### Fixed
- Configured KNX IP gateways and domain names now follow the operating system route, including VPN routes.
- Auto connection mode now tries TCP tunnelling first and falls back to UDP when TCP cannot connect.
- NAT/Route Back preferences now apply consistently to normal connections and monitoring.
- Hostname-based connections are reused correctly when monitoring starts.

## [1.16.1+62] - 2026-09-20

### New features
- Bus monitor feaure in monitor page
- Export monitor telegrams as ETS xml file
- Read filter tables directly from device memory

### Improved
- Discovery speed and functionality
- UI improvements
- Improved filters in monitor page

## [1.15.7+61] - 2026-09-01

### Improved
- UI and UX improvements to dpt widgets.
- More dpt subtypes supported

## [1.15.6+60] - 2026-08-30

### Fixed
- Assistant connect to IP address and configured gateway command

### Improved
- Assistant plans showing result for read or device management operations

## [1.15.5+59] - 2026-08-14

### Fixed
- Communication objects parsing minor duplication issue

### Improved
- Extended assistant understanding and capabilities (orca-0.3)

## [1.15.4+58] - 2026-07-30

### Changed
- Extended assistant understanding and capabilities (orca-0.2)

## [1.15.3+57] - 2026-07-30

### Changed
- Extended assistant understanding and capabilities

## [1.15.2+56] - 2026-07-23

### Added
- Simplified Chinese translations

### Changed
- Imrpoved internal database storage

### Fixed
- DPT 20 enum encoding in chat assistant page
- Minor UI Improvements

## [1.15.1+55] - 2026-07-19

### New Features
- Chat assistant page: Perform actions on the bus, search your project, diagnose devices and more, with a simple intuitive chat interface
- Scripting: Engine to write your own chain of commands and execute them with a simple prompt through the chat page
- Import aliases & scripts: Add your own words and dictionary to the chat assistant, as well as create diagnostic and control scripts, with a simple YAML file

### Changed
- Free tier: Load and browse unlimited ETS projects for free (previously limited to a single project load per device)
- Free tier: Connect to the bus and monitor live telegrams for free (telegram buffer capped at 20; buffer size setting requires premium)
- Moved interconnections icon from top bar to page's more actions sheet
- Moved help of shark hunts page to page's more actions sheet

## [1.14.2+53] - 2026-06-22

### Added
- ETS project diagnostics: View device's and group addresses' interconnections. View senders, receivers and peers.
- Language selection for comm. objects and device names when loading an ETS project

### Improved
- App time to initialize

## [1.14.1+52] - 2026-06-17

### Improved
- ETS project parsing speed
- ETS project parsing language English as default for all objects and devices
- Disk memory usage for history of ETS projects

## [1.13.2+51] - 2026-06-12

### Fixed
- KNX IP Secure tunnel connection disconnections after ~30 seconds
- KNX IP Secure reconnection flow

## [1.13.1+50] - 2026-06-11

### Added
- [ANDROID ONLY]: Background monitor service. Monitor can run while app is  backgrounded. Requires Notification and Disable Battery optimization permissions for the app.
- Advanced monitor filters: Filter bar in monitor page now supports AND(+), OR(|), NOT(!) and WILDCARD(*) expressions

## [1.12.3+48] - 2026-06-03

### Added
- Phase 1 for background monitor service: Notifications and tap to return to app

### Changed
- Icon of more actions in each page changed to more suitable one

### Fixed
- Status dot in Sharknx logo does not listen to disconnections due to bad network
- Clear in telegram list does not work if only malformed telegrams exist
- Ordering of group addresses in ETS project parsing

## [1.12.2+47] - 2026-05-25

### Added
- TCP Connection support for non-secure tunneling
- Added preffered connection mode support in edit/add gateway pages
- Device name now falls back into description if name is not set
- Monitor page:
    - Show malformed telegrams
    - Hop count
    - Better telegram layout
    - long tap to resend telegram

### Changed
- Edit/Add Gateway page: Merged split input for address to one

### Fixed
- iOS restore purchases behavior for lifetime users

## [1.12.1+44] - 2026-05-19

### Added
- Inline show of Read Command Result in Project, Monitor and Inspect tables pages
- ETS Project:
    - Added parameters loaded, communication part loaded, medium config loaded information
    - Display of unassigned devices
    - Advanced filters

### Changed
- Project parsing speed and memory
- Added quick navigation to Configure new connection on start page and page actions

### Fixed
- Parsing of special characters inside ETS .knxproj files
- Line scan tab - update of device cards when reprogramming address

## [1.11.2+43] - 2026-05-14

### Changed
- Improved message description on restore purchases explanation
- Improved message description for legacy user pop up dialog

### Fixed
- Added on tap value tooltip to charts and horizontal pan

## [1.11.1+42] - 2026-05-12

### Added
- Main Control menu panel by clicking the SharKNX icon on top left
- Connection/Monitor status always available on the SharKNX icon

### Changed
- Shark Hunts Page icon: Bottom bar, cards and info chips
- Page actions moved to "Tune" button on the app top bar
- Unified left panel menu with quick access items

### Fixed
- Connect button on discovery page not working as it should for Multicast/Routing options
- Programming mode scan connection error cleanup

## [1.10.4+41] - 2026-05-08

### Changed
- Project page scrolling and view behavior
- Added collapse/expand toggle button to project view
- Unified settings page
- Minor UI improvements

### Fixed
- Translations missing in Inspect Tab/page

## [1.10.3+40] - 2026-05-06

### Added
- Added language support for German, French, Italian and Spanish
- Added collapse all open items to project page

### Changed
- Added time in milliseconds
- Store/Restore of "Device Info" for devices in inspect tab
- New icon UI in Group Addresses

### Fixed
- Device reconstruct tab, input for raw hex value keyboard not showing char inputs.
- Read telegrams showing 0 value. Correctly show no value at all now.

## [1.10.2+39] - 2026-05-01

### Fixed
- Monitor scrolling behavior fix. Jump to top button added.

## [1.10.1+38] - 2026-04-30

### Added
- Restore last selected gateway on start-up
- Restore last credentials loaded on start-up
- Reconstruct communication objects from device memory: Read comm. objects and their connected group addresses, send commands to test functionality and generate reports to share with your team

### Changed
- Added separate plot view in monitored telegrams, with source bar charts
- Additional device management info (where supported): Device type, Friendly name, Device Status and Error flags
- Line scan page has color coding for quick checks
- Batch read info in line scan behavior
- Configured Gateway: Increased maximum entries to 50.

### Fixed
- Removed "Name", in front of building names in project pages
- Fixed Management page, device tab input not showing dot symbol for iOS
- Monitor scrolling behavior

## [1.9.1+37] - 2026-04-15

### Added
- Configure gateway now allows input of server/domain name for connection through dynamic DNS services or server hardware
- Import telegrams from ETS communication-log XML exports. Imports standard L_Data group and individual address frames with timestamp, source/destination, APCI type, and decoded value. Device management frames and tunneling echoes are skipped. Decrypted IP-Secure frames use ETS's pre-decrypted data; KNX Data Secure group telegrams require an ETS project with keys loaded to decode values.
- Plot button in telegram detail sheet: time-series chart of a Group Address's received values. Requires ETS project loaded with DPT assigned. Boolean DPTs render as step chart; all other scalar DPTs as line chart.

### Changed
- Added support for more datapoint types. More than 60+ DPTs supported
- Device info now shows firmware version, order number, and address/association/group object table load states
- UI Improvements in Discovery Page
- Additional information to loaded ETS Projects: Contact Information and Created by Tool
- Additional information to loaded devices: application and individual address load status, last modified and download timestamp
- Export telegrams includes metadata for time, hop count, priority and if it is a group address telegram

### Fixed
- Export telegrams delimiter fix

### Removed
- Onboarding tutorial

## [1.8.3+36] - 2026-03-30

### Fixed
- Line scan connection stability and update status fixes.
- Device management connection fixes.
- Program individual address correct status fix.
- KNX IP Secure fix in write of programming address.

## [1.8.2+35] - 2026-03-28

### Added
- Line scan: Scan your KNX bus to identify devices present on the bus
- Program Individual Addresses: Program a device individual address. Simply turn programming mode on or use device's serial number to program any device individual address

### Changed
- Monitor and Shark Hunt Monitor pages: Added sort options (first/last telegram on top) and a sorting button, inside view badge.
- KNX IP communication engine robustness
- KNX Data Secure Send Path - Source individual address resolution and secure tunnel mismatch warning are now skipped entirely for plain (non-secure) group addresses. This makes sending non-secure group addresses slightly faster and prevents false tunnel-mismatch warnings when a global source IA is configured.

### Fixed
- Connect FAB in monitor page did not correctly displayed discovered gateways.
- Telegram list order in case of very fast telegram reading was reversed. Now fixed and displays correctly.
- ETS Project loading - fixed missing devices with no connections

## [1.7.3+33] - 2026-03-15

### Fixed
- **File Picker iOS** - Fixed file picker service in load project credentials in iOS devices.
- **Load Secure Devices** - Fixed issue where loading a knxproj file in security tab, would create a secure KNX devices management list out of interfaces found.

## [1.7.2+32] - 2026-03-14

### Added
- **Device Management** - NEW Utility page for managing KNX devices. Check device existence, read device info, reset device and control programming mode for KNX devices. Support for KNX secure devices as well.

### Changed
- Bottom sheet behavior through whole app
- UI in security tab

### Fixed
- **Monitor Page Project Refresh** - Fixed monitor page not updating after loading or clearing an ETS project from the project badge. All action sheets (filter picker, telegram options, quick send, command composer, view settings) and the telegram list now always reflect the current project without requiring navigation away and back.
- **Secure KNX IP Credentials Load** - Interface count when loading secure KNX IP Credentials from ETS project, included as interfaces any KNX secure device. Fixed to only include true KNX IP Interface devices.
- **KNX Data Secure** - Fixed sending behavior of routing/multicast for KNX data secure group addresses
- **KNX IP Secure** - Fixed issue when sending KNX Data secure telegrams
- **Android Multicast** - In some android devices the multicast connection did not work correctly.
- **Shark Hunts** - Send data secure commands fixed.

## [1.7.1+31] - 2026-03-01

### Added
- **KNX Data Secure Support** - Monitor and Send KNX Data Secure Telegrams

### Changed
- **Dark Theme** - Changed to more modern dark theme colors
- **Monitor Page Badges** - Added Load Project Badge to Monitor Page

### Fixed
- **Communication Objects Parser** - Fixed cases where a device had multiple options for a communication object
- **Quick Send Bottom Sheet** - Fixed overflow of quick send chips on tablets

## [1.6.3+27] - 2026-02-17

### Changed
- **Project Page View** - Persistent section expanded state across tab changes.

## [1.6.2+24] - 2026-02-16

### Added
- **Auto-Connect Feature** - Read/Write buttons in GA detail sheet, Telegram detail sheet, and Command Composer now automatically connect to selected gateway if not already connected. Shows red X icon with "Error!" status for 2 seconds on connection failures.

### Changed
- **Connection Timeout Configuration** - Connection timeout now respects user settings across all connection types (tunneling/routing, plain/secure). All Rust connection functions accept timeout parameter passed from Flutter settings service.

### Fixed
- **Command Composer State** - Fixed DPT value encoding errors when opening command composer from group address detail sheet. Value field now properly initializes with DPT-specific defaults (e.g., "0.0" for DPT 9.x) when DPT is provided without explicit value, eliminating "failed to encode value off" errors.
- **Connection Timeout Settings** - Fixed slider crash when loading saved timeout values outside new range. Adjusted connection timeout range from 5-30s to 1-10s with 3s default (was 10s) for faster connection attempts. Added value clamping during settings load to handle legacy saved values.

## [1.6.1+23] - 2026-02-13

### Changed
- **Disconnect Speed** - Fixed 10-second disconnect delay introduced in v0.11.0. Background tasks now stop before waiting for disconnect response, eliminating race condition. Disconnect completes in ~100-500ms while preserving send/recv performance improvements.
- **Hunt Connection UI** - Added loading indicators to connection FAB and status badge during connect/disconnect operations. Shows "Connecting..." or "Disconnecting..." with circular progress indicator, disabled during loading to prevent multiple simultaneous connection attempts.

## [1.6.0+22] - 2026-02-12

### Added
- **Variable Send Action** - New quick send action for Shark Hunt pages with runtime value input for up to 15 group addresses. Features multi-select GA picker with DPT validation and color-coded compatibility (red/yellow/green), DPT-specific input widgets for 25+ types (Boolean, Numeric, Time, Date, RGB/RGBW/xyY colors, Scene, etc.), and async execution with visual feedback. Optimized with Rust-side caching of parsed DPT and GAs.

### Changed
- **Accessibility** - Enhanced support for maximum font sizes and display scaling across all screens
- **Tutorial Experience** - Shortened tour descriptions by 50-60% for better readability and reduced visual clutter
- **Bottom Sheets** - Added height constraints and scrolling to prevent full-screen expansion and ensure drag handles remain accessible
- **Dynamic Positioning** - Tutorial tooltips now adapt position based on text scale, automatically adjusting from -100px (normal) to -50px (large scale)

### Fixed
- **KNX Routing Send** - Fixed GroupValueWrite/Read telegrams not appearing in ETS when sent via multicast routing. Corrected message code from L_Data.req (0x11) to L_Data.ind (0x29), source address from invalid 0.0.0 to configurable valid address (default: 15.15.255), and control field bits for KNX spec compliance. Added routing_source_address option to ClientOptions for customization.
- **Tutorial Overflow** - Resolved tooltip content overflow in tour steps 2 and 3 when using large fonts or display settings
- **Sheet Dismissal** - Fixed telegram detail, gateway details, settings, and quick send sheets expanding to full screen and blocking drag handles
- **Monitor Layout** - Corrected SliverAppBar height calculation to prevent overflow with scaled fonts
- **Gateway Display** - Fixed IP address text overflow in gateway rows on discover page

## [1.5.1+21] - 2026-02-05

### Added
- **CSV Export** - Export telegrams to CSV with draggable column configuration sheet for customizable data exports
- **Share Functionality** - Share telegrams and hunt cards directly from the app with dual Save/Share buttons
- **Keep Screen On** - Prevent idle screen timeout during monitoring with reactive wake lock management and settings toggle (defaults OFF)
- **Smart Filter Picker** - Quick access to telegram view settings with in-sheet navigation for easier filter management
- **Address Format Switching** - Toggle between 2-level and 3-level group address formats with floating badge on Monitor and Shark Hunt pages
- **Automatic Format Detection** - App automatically detects preferred address format from loaded ETS project files
- **Centralized Text Scaling** - Improved accessibility with standardized text scaling utilities across all widgets
- **ETS Project Integration** - Shark Hunt pages now display project status badge with info sheet, allowing quick project loading and unloading
- **Telegram Statistics** - View top 5 destinations/sources and APCI breakdown with progress bars in Monitor and Shark Hunt pages
- **Statistics Sheet Navigation** - Slide through statistics sections with lazy calculation and efficient caching

### Changed
- **Monitor Performance** - Optimized telegram filtering and batching for high-traffic scenarios with 50-100x faster address matching
- **FAB Controls** - Added cancel functionality during connection attempts with proper state synchronization
- **Send Badge** - Simplified to use bottom sheet with updated styling for better consistency
- **User Control** - Removed automatic monitor start from telegram detail sheet buttons for explicit user control
- **Text Accessibility** - Consistent text scaling limits applied throughout the app: content (1.0-2.0x), UI chrome (1.0-1.2x), icons (1.0-1.3x)
- **Monitor UI Polish** - Enhanced bottom sheets with Material cards, icons, and better visual hierarchy
- **Hunt Badge Design** - Updated all hunt badges to match monitor page styling with 8px radius and transparent backgrounds
- **Monitor Page Architecture** - Refactored into separate components for better maintainability (50% code reduction)
- **Statistics Visibility** - Increased initial sheet size to 50% with always-visible section headers for better discoverability
- **Framework Updates** - Upgraded to Flutter 3.38.9 with Dart 3.10.8 for latest performance improvements and bug fixes

### Fixed
- **Format Mismatch Filtering** - Resolved issue where 2-level addresses would not match telegrams displayed as 3-level
- **Quick Send Project Reference** - Command composer now receives correct project reference from quick send long press
- **CSV Export Handling** - Improved dynamic column selection with proper nullable field handling
- **Connection State** - Better synchronization between FAB cancel and connection state
- **Security Credential Checks** - Fixed backbone key validation, navigator locks, and dialog patterns in secure gateway selection
- **Localization** - Replaced hardcoded English strings in Shark Hunt widgets with proper localization keys
- **Text Overflow** - Added proper text protection (maxLines, overflow) throughout project and Shark Hunt pages

## [1.4.1+20] - 2026-01-30

### Added
- **Interactive Monitor Badges** - Added status badges for quick access to monitoring controls, telegram count, and gateway information with tap-to-view details
- **Clickable Building Elements** - Group addresses and devices in Buildings tab are now tappable, opening detail sheets for quick information access
- **Floating Filter Bar** - Filter bar now stays visible when scrolling through project tabs for easier access

### Changed
- **Error Notifications** - Monitor errors now appear as non-intrusive floating messages that auto-dismiss
- **Accessibility** - Better text scaling support and improved readability across all project views
- **Device Names** - Improved device name display in Buildings tab with proper fallback handling
- **Visual Consistency** - Standardized address format and improved icon clarity throughout the app

### Fixed
- **Search Functionality** - Device search now correctly finds devices with alternative name formats
- **Filter Behavior** - Fixed expansion of parent items when filtering by nested devices
- **Layout Issues** - Resolved overflow warnings in monitor page layout

## [1.3.2+19] - 2026-01-28

### Added
- **DPT 250.600 Support** - New widget for relative brightness & color temperature control with step-based adjustments (-7 to +7)
- **Visual Feedback for Quick Send** - Command chips now show loading spinner, success (green), or error (red) states with 300ms cooldown

### Changed
- **Quick Send Enhancements** - Drawer stays open after sending, increased history from 3 to 10 commands, added read commands with blue badge indicator
- **Badge Layout** - Status badges now use horizontal scroll to prevent wrapping and clipping, improved spacing and shadow rendering
- **Snackbar Appearance** - Slimmer height, proper floating with 8px bottom margin, removed shadow for cleaner look
- **Connection UI** - Connect button now shows loading state during gateway connection

### Fixed
- **Floating Snackbar Positioning** - Snackbars now automatically position above FABs and bottom bars without manual offset calculation
- **Gateway Badge Visibility** - Added visual disabled state (50% opacity) when no gateway is selected
- **Badge Shadows** - Fixed shadow clipping issues in release builds
- **Read Command Handling** - Fixed Quick Send to properly call sendRead() instead of always using sendWrite()

## [1.3.1+18] - 2026-01-27

### Changed
- **Connection Feedback** - Connect button now displays loading state during gateway connection for better user feedback

## [1.2.0+17] - 2026-01-23

### Changed
- **Secure Connections** - Improved stability in KNX IP Secure connections

## [1.2.0+16] - 2026-01-23

### Changed
- **Secure TCP Connections** - Improved stability in Secure TCP connections
- **Multi-Slot Support** - Optimized multi-slot connection with lazy key derivation and automatic filtering across all slots

## [1.2.0+15] - 2026-01-18

### Added
- **Shark Hunt Pages** - Create custom pages with quick send actions for KNX commands and complex monitor filters for advanced diagnostics
- **Full Feature Release** - Initial release with core KNX monitoring and diagnostics capabilities

### Changed
- **Gateway Discovery** - Enhanced stability and reliability of the gateway discovery function

### Fixed
- **Telegram Decoding** - Resolved issues in telegram decoding for improved data accuracy
- **DPT Handling** - Fixed various data type encoding/decoding issues

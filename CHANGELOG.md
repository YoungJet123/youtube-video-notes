# Changelog

All notable changes to the YouTube Video Notes plugin will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.8.0] - 2024-01-15

### Removed
- **Skip forward 10s** hotkey functionality (user feedback for simplified UX)
- **Add subtitle note** hotkey functionality (user feedback for simplified UX)

### Changed
- **Improved** keyboard shortcut system for better user experience
- **Enhanced** hotkey handling and error management
- **Updated** settings interface to remove unused options

### Fixed
- **Enhanced** error handling for hotkey operations
- **Improved** video tracker identification reliability

## [1.7.1] - 2024-01-10

### Fixed
- **Critical Bug**: Fixed subtitle note hotkey functionality that only worked after manual button click
- **Bug**: Fixed issue where hotkey would only copy the same subtitle repeatedly
- **Enhancement**: Added multiple fallback methods for VideoID extraction

### Added
- **Debug Information**: Enhanced debugging with specific error descriptions
- **Error Checking**: Comprehensive error checking for currentTime and subtitles data
- **User Feedback**: Improved user notices with specific error messages

### Changed
- **Video ID Extraction**: More robust extraction from iframe src using regex patterns
- **Error Handling**: Better error handling with user-friendly feedback messages

## [1.7.0] - 2024-01-05

### Added
- **Customizable Keyboard Shortcuts**: Full keyboard shortcut system with user customization
- **Real-time Subtitle Synchronization**: Automatic subtitle highlighting based on video playback
- **Advanced Time Calibration**: Intelligent time sync calibration to handle network delays
- **Custom Hotkey Settings**: Complete settings interface for hotkey customization
- **Dynamic Command Registration**: Hotkeys are dynamically registered and can be updated in real-time

### Changed
- **Settings Interface**: Major overhaul with hotkey customization panel
- **Hotkey System**: Transition from static to dynamic hotkey registration
- **UI Design**: Enhanced settings UI with better organization

### Improved
- **Performance**: Better video tracker management and API communication
- **User Experience**: More intuitive hotkey customization and feedback

## [1.6.1] - 2024-01-01

### Fixed
- **Play/Pause Button**: Fixed button state synchronization issues with YouTube player
- **Video Control**: Enhanced video player reliability and error handling
- **State Management**: Better synchronization between button states and actual player state

### Changed
- **Button Feedback**: Improved visual feedback for play/pause actions
- **Error Handling**: Enhanced error recovery for video control operations

## [1.6.0] - 2023-12-25

### Added
- **Keyboard Shortcuts**: Complete keyboard shortcut support for video controls
  - Play/Pause: `Space`
  - Skip Forward/Backward: `← →` (5 seconds)
  - Skip Forward/Backward: `Shift + ← →` (10 seconds)
  - Add Subtitle Note: `Ctrl + Enter`
  - Loop Current Subtitle: `Ctrl + L`
  - Toggle Immersive Mode: `F`
- **Immersive Mode**: Full-screen video experience with overlay controls
- **Advanced Subtitle Management**: Enhanced subtitle import and synchronization
- **Hotkey Hints**: Visual indicators for available keyboard shortcuts

### Enhanced
- **User Interface**: Complete UI overhaul with modern design
- **Video Controls**: More responsive and intuitive control system
- **Subtitle Display**: Better subtitle rendering and highlighting
- **Error Handling**: Comprehensive error handling and user feedback

## [1.5.0] - 2023-12-20

### Added
- **Subtitle Caching**: Automatic caching of imported subtitles per video
- **Batch Translation**: Translate all subtitles at once with progress tracking
- **Translation Cache**: Persistent storage of translations to avoid repeated API calls
- **Auto-restore**: Automatically restore cached subtitles when revisiting videos

### Enhanced
- **Translation System**: Multiple translation API support with fallbacks
- **Performance**: Reduced API calls through intelligent caching
- **User Experience**: Better feedback during translation operations

## [1.4.0] - 2023-12-15

### Added
- **Multi-format Subtitle Support**: SRT, VTT, ASS, and custom text formats
- **Auto-format Detection**: Smart detection and parsing of subtitle formats
- **Translation Features**: Auto-translation with multiple language support
- **Smart Scrolling**: Intelligent subtitle list scrolling with user interaction detection

### Enhanced
- **Subtitle Parsing**: Robust parsing system for multiple formats
- **Time Synchronization**: Advanced time sync with calibration
- **UI/UX**: Improved subtitle display and interaction

## [1.3.0] - 2023-12-10

### Added
- **Real-time Synchronization**: Subtitle highlighting based on video playback time
- **Video Diagnostics**: Built-in troubleshooting and connection testing
- **Advanced Controls**: Enhanced video control system with state management
- **Settings Panel**: Comprehensive settings with advanced options

### Enhanced
- **YouTube API Integration**: More reliable API communication
- **Error Handling**: Better error detection and user feedback
- **Performance**: Optimized video tracking and state management

## [1.2.0] - 2023-12-05

### Added
- **Subtitle Import**: Drag-and-drop subtitle file importing
- **Note Creation**: One-click note creation from subtitles with timestamps
- **Time-linked Notes**: Clickable timestamps for video navigation
- **Smart Organization**: Automatic file organization with video-specific folders

### Enhanced
- **Markdown Integration**: Seamless integration with Obsidian features
- **File Management**: Better organization and structure for video notes

## [1.1.0] - 2023-11-30

### Added
- **YouTube API Integration**: Real-time communication with YouTube player
- **Video State Management**: Comprehensive tracking of video playback state
- **Control Interface**: Play/pause, reload, and diagnostic controls
- **Responsive Design**: Mobile-friendly interface

### Enhanced
- **Reliability**: Improved video loading and control reliability
- **User Interface**: Better visual design and user experience

## [1.0.0] - 2023-11-25

### Added
- **Initial Release**: Basic YouTube video embedding in Obsidian notes
- **Video Player**: Embed YouTube videos with custom dimensions
- **Basic Controls**: Simple play/pause functionality
- **Settings Panel**: Basic configuration options
- **Plugin Architecture**: Foundation for advanced features

### Features
- YouTube video embedding with `youtube-video` code blocks
- Customizable video dimensions (width/height)
- Basic video information display
- Plugin settings and configuration

---

## Release Notes

### How to Update

1. **Automatic Update** (Recommended): Obsidian will notify you when updates are available
2. **Manual Update**: Download the latest release and replace plugin files
3. **Development Build**: Follow the development setup instructions

### Breaking Changes

- **v1.8.0**: Removed some hotkey functions - check your custom shortcuts
- **v1.7.0**: Hotkey settings may need reconfiguration due to new customization system

### Migration Guide

When updating between major versions, please:
1. Backup your plugin settings
2. Check the changelog for breaking changes
3. Reconfigure settings as needed
4. Test functionality with existing video notes

For detailed upgrade instructions, see [UPGRADE.md](UPGRADE.md)
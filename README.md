# YouTube Video Notes

An advanced Obsidian plugin for taking notes while watching YouTube videos, featuring intelligent subtitle synchronization, auto-translation, and powerful note-taking capabilities.

![Version](https://img.shields.io/badge/version-1.8.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Obsidian](https://img.shields.io/badge/obsidian-0.15.0%2B-purple)

## ✨ Features

### 🎥 YouTube Video Integration
- **Seamless Embedding**: Embed YouTube videos directly in your notes with custom dimensions
- **Real-Time API Communication**: Precise video control with YouTube JavaScript API
- **Multi-Video Support**: Handle multiple videos in a single document independently

### 📝 Advanced Subtitle Management
- **Multi-Format Support**: Import SRT, VTT, ASS, and custom text format subtitles
- **Auto-Format Detection**: Smart detection for seamless subtitle importing
- **Real-Time Synchronization**: Automatic subtitle highlighting based on video playback
- **Time Calibration**: Intelligent sync calibration to handle network delays

### 🌐 Smart Translation System
- **Auto-Translation**: Translate subtitles using multiple APIs (MyMemory, Google Translate)
- **Batch Translation**: Translate all subtitles at once with progress tracking
- **Translation Cache**: Persistent storage to avoid repeated API calls
- **Multi-Language Support**: Support for various target languages

### ⌨️ Customizable Keyboard Shortcuts
- **Play/Pause**: `Space` - Toggle video playbook
- **Navigation**: `← →` - Skip forward/backward 5 seconds
- **Quick Skip**: `Shift + ←` - Skip backward 10 seconds  
- **Loop Current**: `Ctrl + L` - Repeat current subtitle segment
- **Immersive Mode**: `F` - Toggle full-screen experience

### 📚 Intelligent Note-Taking
- **One-Click Notes**: Create structured notes from any subtitle
- **Time-Linked Notes**: Click timestamps to jump to specific moments
- **Smart Organization**: Automatic file organization with video-specific folders
- **Markdown Integration**: Seamless integration with Obsidian features

### 🎛️ Advanced Controls
- **Smart Playback**: Visual feedback with smooth state transitions
- **Video Diagnostics**: Built-in troubleshooting for playback issues
- **Drag & Drop**: Easy subtitle file importing
- **Cache Management**: Automatic subtitle caching with manual clearing

## 🚀 Quick Start

### Installation

**From Obsidian Community Plugins (Recommended)**
1. Open Obsidian Settings → Community Plugins
2. Disable Safe Mode if enabled
3. Click "Browse" and search for "YouTube Video Notes"
4. Install and enable the plugin

**Manual Installation**
1. Download the latest release from GitHub
2. Extract files to `.obsidian/plugins/youtube-video-notes/`
3. Restart Obsidian and enable the plugin in settings

### Basic Usage

1. **Embed a YouTube Video**
   ```markdown
   ```youtube-video
   url: https://www.youtube.com/watch?v=YOUR_VIDEO_ID
   title: Your Video Title
   width: 100%
   height: 400
   ```
   ```

2. **Import Subtitles**
   - Click the import zone below the video
   - Select your subtitle file (SRT, VTT, ASS, TXT)
   - Subtitles will automatically sync with playback

3. **Use Keyboard Shortcuts**
   - Press `Space` to play/pause
   - Use arrow keys `← →` to navigate
   - Press `Ctrl + L` to loop current subtitle

4. **Create Notes**
   - Click the note button (✏️) next to any subtitle
   - Or click timestamps in your notes to jump to moments

## 📖 Documentation

### Supported Subtitle Formats

**SRT (SubRip Text)**
```
1
00:00:01,000 --> 00:00:04,000
Hello, this is a subtitle.
```

**VTT (WebVTT)**
```
WEBVTT

00:01.000 --> 00:04.000
Hello, this is a subtitle.
```

**Custom Text Format**
```
[0:01] Hello, this is a subtitle. | Translation
[0:05] Another subtitle. | Another translation
```

### Settings & Configuration

#### General Settings
- **Loop Count**: Repeat count for subtitle segments (1-10, default: 3)
- **Subtitle Font Size**: Display font size (8-48px, default: 16px)
- **Immersive Mode**: Full-screen video experience
- **Subtitle Highlighting**: Highlight currently playing subtitles

#### Translation Settings  
- **Target Language**: Translation language code (zh-CN, es, fr, etc.)
- **Auto-Sync**: Automatic subtitle synchronization
- **Time Offset**: Manual sync adjustment (-5 to +5 seconds)

#### Keyboard Shortcuts
- **Global Hotkeys**: Enable/disable all shortcuts
- **Custom Shortcuts**: Customize each shortcut key combination

#### Advanced Options
- **Debug Mode**: Enable detailed console logging
- **Auto-Scroll**: Automatic subtitle list scrolling  
- **Gentle Scroll**: Smooth scrolling animations

### Keyboard Shortcuts Reference

| Shortcut | Action | Description |
|----------|--------|-------------|
| `Space` | Play/Pause | Toggle video playback |
| `←` | Skip Backward 5s | Jump back 5 seconds |
| `→` | Skip Forward 5s | Jump forward 5 seconds |
| `Shift + ←` | Skip Backward 10s | Jump back 10 seconds |
| `Ctrl + L` | Loop Subtitle | Repeat current subtitle |
| `F` | Immersive Mode | Toggle full-screen |

*All shortcuts are customizable in plugin settings*

## 🔧 Development

### Prerequisites
- Node.js >= 16.0.0
- npm >= 8.0.0
- Basic familiarity with Obsidian plugin installation

### Repository Notes

This repository currently contains the packaged Obsidian plugin files used at runtime:

```
├── main.js                 # Bundled plugin entry
├── manifest.json           # Plugin metadata
├── styles.css              # Plugin stylesheets
├── package.json            # Validation scripts and metadata
└── README.md               # Documentation
```

The TypeScript source files and esbuild configuration are not included in this package. Changes in this repository should be made directly against `main.js` unless the source project is restored.

### Setup Local Validation

```bash
# Clone the repository
git clone https://github.com/YoungJett123/youtube-video-notes.git
cd youtube-video-notes

# Install dependencies
npm install

# Validate the bundled plugin file
npm run check

# Alias for validation in the packaged repository
npm run build
```

### Project Structure
```
├── main.js                 # Bundled plugin entry
├── manifest.json          # Plugin metadata
├── styles.css             # Plugin stylesheets
├── package.json           # Validation scripts and metadata
├── CHANGELOG.md           # Release history
├── CONTRIBUTING.md        # Contribution guide
├── SECURITY.md            # Security policy
└── LICENSE                # MIT license
```

### Architecture Overview

**Core Components:**
- `ForeignLanguageVideoPlugin`: Main plugin class handling lifecycle
- `ForeignLanguageVideoSettingTab`: Settings interface
- `VideoTracker`: Video state management and API communication
- Subtitle parsing system with multi-format support
- Translation service with fallback APIs

**Key Features:**
- Real-time YouTube API integration
- Intelligent time synchronization with calibration
- Automatic subtitle caching system
- Responsive UI with immersive mode
- Comprehensive error handling and diagnostics

## 🐛 Troubleshooting

### Common Issues

**Video Won't Load**
- ✅ Check internet connection
- ✅ Verify YouTube URL format
- ✅ Use built-in diagnostic tool (🔍 button)
- ✅ Try reloading the video

**Subtitles Not Syncing**
- ✅ Adjust time offset in settings (-5 to +5 seconds)
- ✅ Check subtitle file format and encoding
- ✅ Enable debug mode for timing details
- ✅ Re-import subtitle file if needed

**Keyboard Shortcuts Not Working**
- ✅ Enable global hotkeys in settings
- ✅ Check for conflicts with other plugins
- ✅ Try customizing shortcut keys
- ✅ Ensure video player has focus

**Translation Issues**
- ✅ Check internet connection
- ✅ Translation APIs may have rate limits
- ✅ Try individual subtitle translation first
- ✅ Switch to different target language

### Debug Information

Enable **Debug Mode** in settings for detailed console logging:
1. Open Developer Tools (Ctrl/Cmd + Shift + I)
2. Check Console tab for error messages
3. Look for plugin-specific log entries
4. Use diagnostic tool for connection testing

## 🤝 Contributing

We welcome contributions from the community! Here's how you can help:

### Bug Reports & Feature Requests
1. Search existing issues first
2. Use issue templates when available
3. Provide detailed reproduction steps
4. Include system information and plugin version

### Code Contributions
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Follow the coding standards and add tests
4. Commit changes (`git commit -m 'Add amazing feature'`)
5. Push to branch (`git push origin feature/amazing-feature`)
6. Open a Pull Request

### Development Guidelines
- Follow TypeScript best practices
- Add comprehensive error handling
- Include JSDoc comments for public methods
- Test with various video sources and subtitle formats
- Maintain backward compatibility

## 📋 Changelog

### Version 1.8.0 (Current)
- **🗑️ Removed**: "Skip forward 10s" and "Add subtitle note" hotkeys (user feedback)
- **🔧 Improved**: Simplified keyboard shortcut system
- **🐛 Fixed**: Enhanced hotkey handling and error management
- **📚 Updated**: Documentation and help guides

### Version 1.7.1
- **🐛 Fixed**: Critical bug in subtitle note hotkey functionality  
- **🔧 Improved**: Better error handling and debugging information
- **🚀 Enhanced**: Multiple fallback methods for VideoID extraction

### Version 1.7.0
- **✨ Added**: Customizable keyboard shortcuts system
- **✨ Added**: Real-time subtitle synchronization
- **✨ Added**: Advanced time calibration system
- **🎨 Improved**: Settings interface with hotkey customization

### Version 1.6.1
- **🐛 Fixed**: Play/pause button state synchronization issues
- **🔧 Improved**: Video player reliability and error handling

### Version 1.6.0
- **✨ Added**: Full keyboard shortcut support
- **✨ Added**: Immersive full-screen mode
- **✨ Added**: Advanced subtitle management
- **🎨 Enhanced**: User interface and experience

[View Full Changelog →](CHANGELOG.md)

## 📜 License

This project is licensed under the MIT License. See [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2024 YouTube Video Notes Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## 🙏 Acknowledgments

- **Obsidian Team**: For creating an exceptional platform for knowledge management
- **YouTube API**: For robust video integration capabilities  
- **Translation APIs**: MyMemory and Google Translate for language support
- **Community Contributors**: Users who provide feedback and improvements
- **Open Source Libraries**: All the dependencies that make this project possible

## 📞 Support

- **🐛 Bug Reports**: [GitHub Issues](https://github.com/yourusername/youtube-video-notes/issues)
- **💬 Discussions**: [GitHub Discussions](https://github.com/yourusername/youtube-video-notes/discussions)  
- **📖 Documentation**: Comprehensive guides in the `docs/` folder
- **🌟 Feature Requests**: Use GitHub Issues with the "enhancement" label

## 🌟 Show Your Support

If this plugin helps you in your learning journey:
- ⭐ **Star** this repository
- 🐛 **Report** any bugs you encounter
- 💡 **Suggest** new features and improvements
- 📢 **Share** with fellow learners and researchers
- ❤️ **Contribute** to make it even better

---

**Made with ❤️ for learners worldwide**

*Transform your learning experience with intelligent video notes!*# youtube-video-notes

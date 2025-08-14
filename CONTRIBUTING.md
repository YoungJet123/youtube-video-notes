# Contributing to YouTube Video Notes

Thank you for your interest in contributing to the YouTube Video Notes plugin! This document provides guidelines and information for contributors.

## 🎯 Ways to Contribute

### 🐛 Bug Reports
- Search existing issues before creating new ones
- Use the bug report template when available
- Provide detailed reproduction steps
- Include system information (OS, Obsidian version, plugin version)
- Add screenshots or video recordings when helpful

### 💡 Feature Requests
- Check if the feature has been requested before
- Use the feature request template
- Explain the use case and expected behavior
- Consider how it fits with the plugin's purpose (video-based learning)

### 🛠️ Code Contributions
- Fork the repository
- Create a feature branch from `main`
- Follow the coding standards
- Add tests for new functionality
- Update documentation as needed
- Submit a pull request

### 📚 Documentation
- Improve README or other documentation
- Add examples and use cases
- Translate documentation to other languages
- Create video tutorials or guides

## 🚀 Development Setup

### Prerequisites
```bash
node >= 16.0.0
npm >= 8.0.0
git
```

### Setup Steps
```bash
# Fork and clone the repository
git clone https://github.com/yourusername/youtube-video-notes.git
cd youtube-video-notes

# Install dependencies
npm install

# Start development build
npm run dev

# Build for production
npm run build
```

### Testing Your Changes
1. Copy built files to a test vault:
   ```bash
   cp main.js manifest.json styles.css /path/to/test-vault/.obsidian/plugins/youtube-video-notes/
   ```
2. Reload Obsidian or restart the plugin
3. Test your changes thoroughly
4. Check browser console for errors

## 📝 Coding Standards

### TypeScript Guidelines
- Use TypeScript strict mode
- Add type annotations for all public APIs
- Prefer explicit types over `any`
- Use meaningful variable and function names

### Code Style
```typescript
// Good: Clear function naming and typing
async function importSubtitleFile(file: File, videoId: string): Promise<SubtitleItem[]> {
    try {
        const content = await this.readFileAsText(file);
        return this.parseSubtitleFile(content, file.name);
    } catch (error) {
        console.error('Failed to import subtitle file:', error);
        throw new Error(`Subtitle import failed: ${error.message}`);
    }
}

// Good: Clear interface definitions
interface VideoTracker {
    iframe: HTMLIFrameElement;
    currentTime?: number;
    subtitles?: SubtitleItem[];
    isPlaying?: boolean;
}
```

### Error Handling
- Always handle errors gracefully
- Provide meaningful error messages to users
- Log detailed error information for debugging
- Use try-catch blocks for async operations

### Documentation
- Add JSDoc comments for all public methods
- Include parameter and return type descriptions
- Add usage examples for complex functions

```typescript
/**
 * Parses subtitle file content based on file format
 * @param content - Raw subtitle file content
 * @param fileName - Original file name for format detection
 * @returns Array of parsed subtitle items
 * @throws Error if parsing fails or format is unsupported
 * 
 * @example
 * ```typescript
 * const subtitles = parseSubtitleFile(srtContent, 'video.srt');
 * ```
 */
parseSubtitleFile(content: string, fileName: string): SubtitleItem[] {
    // Implementation
}
```

## 🧪 Testing Guidelines

### Manual Testing
- Test with different video sources and lengths
- Try various subtitle formats (SRT, VTT, ASS, custom)
- Test keyboard shortcuts in different scenarios
- Verify translation functionality
- Test on different screen sizes and themes

### Test Cases to Cover
1. **Video Loading**
   - Valid YouTube URLs
   - Invalid or broken URLs
   - Network connectivity issues
   - Different video privacy settings

2. **Subtitle Features**
   - Import different format files
   - Synchronization with video playback
   - Translation functionality
   - Note creation from subtitles

3. **Keyboard Shortcuts**
   - All default shortcuts work correctly
   - Custom shortcut configuration
   - Conflict detection with other plugins

4. **Edge Cases**
   - Very long videos
   - Videos with no subtitles
   - Large subtitle files
   - Network interruptions

## 🎨 UI/UX Guidelines

### Design Principles
- **Consistency**: Follow Obsidian's design patterns
- **Accessibility**: Support keyboard navigation and screen readers
- **Responsiveness**: Work well on different screen sizes
- **Performance**: Minimize impact on Obsidian's performance

### CSS Guidelines
- Use CSS custom properties for theming
- Follow mobile-first responsive design
- Minimize use of `!important`
- Use meaningful class names

```css
/* Good: Descriptive class names and CSS custom properties */
.youtube-video-container {
    padding: var(--spacing-medium);
    border-radius: var(--radius-small);
    background: var(--background-primary);
}

.subtitle-item.active {
    background: var(--interactive-accent);
    color: var(--text-on-accent);
}
```

## 📋 Pull Request Process

### Before Submitting
1. **Test Thoroughly**: Ensure your changes work as expected
2. **Update Documentation**: Add or update relevant documentation
3. **Check Code Quality**: Run linting and fix any issues
4. **Commit Message**: Use clear, descriptive commit messages

### PR Template
```markdown
## Description
Brief description of changes and motivation

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
- [ ] Tested with multiple video sources
- [ ] Tested keyboard shortcuts
- [ ] Tested subtitle functionality
- [ ] Tested on different screen sizes

## Screenshots
[Add screenshots if UI changes]

## Checklist
- [ ] Code follows project style guidelines
- [ ] Self-review completed
- [ ] Documentation updated
- [ ] No breaking changes (or clearly documented)
```

### Review Process
1. **Automated Checks**: Must pass any automated checks
2. **Manual Review**: Core maintainers will review code and functionality
3. **Testing**: Changes will be tested in different environments
4. **Feedback**: Address any requested changes
5. **Merge**: PR will be merged after approval

## 🌍 Internationalization

### Adding New Languages
1. Create translation files in `src/lang/` directory
2. Follow existing translation structure
3. Test with different languages
4. Update language selection in settings

### Translation Guidelines
- Keep translations concise but clear
- Consider cultural context
- Test UI layout with longer translations
- Maintain consistency in terminology

## 🔧 Architecture Overview

### Core Components
```
ForeignLanguageVideoPlugin
├── Settings Management
├── Video Player Management
├── Subtitle Processing
├── Translation Services
├── Keyboard Shortcut Handling
└── Note Creation System
```

### Key Patterns
- **Observer Pattern**: Video state tracking
- **Strategy Pattern**: Subtitle format parsing
- **Factory Pattern**: Translation service selection
- **Command Pattern**: Keyboard shortcut handling

### Adding New Features
1. **Plan the Architecture**: Consider how it fits with existing code
2. **Create Interfaces**: Define clear contracts for new functionality
3. **Implement Incrementally**: Build and test small pieces
4. **Add Error Handling**: Handle edge cases and failures
5. **Update Settings**: Add configuration options if needed
6. **Write Documentation**: Explain how to use the new feature

## 🚨 Security Considerations

### Data Handling
- Never log sensitive user data
- Validate all external inputs
- Sanitize content before rendering
- Use secure API communication

### YouTube Integration
- Verify video URLs before processing
- Handle API rate limits gracefully
- Respect user privacy settings
- Follow YouTube's terms of service

## 📞 Getting Help

### Resources
- **Documentation**: Check the `docs/` folder for detailed guides
- **Issues**: Search existing GitHub issues
- **Discussions**: Use GitHub Discussions for questions
- **Code Review**: Request review from maintainers

### Communication
- **Be Respectful**: Follow the code of conduct
- **Be Clear**: Provide context and details
- **Be Patient**: Allow time for responses
- **Be Collaborative**: Work together to find solutions

## 🏆 Recognition

Contributors will be recognized in:
- **README.md**: Contributors section
- **Release Notes**: Feature attribution
- **Git History**: Commit authorship
- **Special Thanks**: Major contributions highlighted

Thank you for helping make YouTube Video Notes better for learners worldwide! 🌟
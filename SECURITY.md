# Security Policy

## Supported Versions

We actively support the following versions of YouTube Video Notes with security updates:

| Version | Supported          |
| ------- | ------------------ |
| 1.8.x   | :white_check_mark: |
| 1.7.x   | :white_check_mark: |
| 1.6.x   | :x:                |
| < 1.6   | :x:                |

## Reporting a Vulnerability

We take security seriously. If you discover a security vulnerability in YouTube Video Notes, please report it responsibly:

### 🚨 For Security Issues

**DO NOT** create a public GitHub issue for security vulnerabilities.

Instead, please:

1. **Email**: Send details to [security@example.com] (replace with actual email)
2. **Include**: 
   - Description of the vulnerability
   - Steps to reproduce the issue
   - Potential impact assessment
   - Any suggested fixes or mitigations

### 📋 What to Include

When reporting a security issue, please provide:

- **Plugin Version**: Which version you're using
- **Obsidian Version**: Your Obsidian version
- **Operating System**: OS and version
- **Vulnerability Type**: XSS, injection, data exposure, etc.
- **Reproduction Steps**: Clear steps to reproduce
- **Impact Assessment**: How this could affect users
- **Proof of Concept**: If applicable (please be responsible)

### ⏰ Response Timeline

- **Acknowledgment**: Within 48 hours
- **Initial Assessment**: Within 5 business days
- **Fix Development**: Timeline depends on severity
- **Public Disclosure**: After fix is released and users have time to update

### 🛡️ Security Measures

Our plugin implements several security measures:

#### Input Validation
- YouTube URLs are validated against known patterns
- Subtitle file content is sanitized before processing
- User input in settings is validated and escaped

#### XSS Prevention
- All dynamic content is properly escaped
- No `innerHTML` usage with untrusted content
- Content Security Policy considerations

#### Data Protection
- No sensitive user data is logged or transmitted
- Translation requests don't include identifying information
- Local storage is used for caching, not sensitive data

#### External Communication
- Only approved domains for API calls
- HTTPS-only communication
- Respect for rate limits and terms of service

### 🔍 Security Best Practices for Users

To use the plugin securely:

1. **Keep Updated**: Always use the latest version
2. **Verify Sources**: Only download from official sources
3. **Review Permissions**: Understand what the plugin accesses
4. **Report Issues**: Report suspicious behavior promptly
5. **Network Security**: Use secure networks for video streaming

### 📚 Security Resources

- [Obsidian Plugin Security Guidelines](https://docs.obsidian.md/Plugins/Plugin+security)
- [OWASP Secure Coding Practices](https://owasp.org/www-project-secure-coding-practices-quick-reference-guide/)
- [Node.js Security Best Practices](https://nodejs.org/en/docs/guides/security/)

### 🎯 Scope

This security policy covers:
- The YouTube Video Notes plugin code
- YouTube API integration security
- Translation service communications
- Local data storage and caching
- User input handling

This policy does NOT cover:
- Obsidian core security (report to Obsidian team)
- YouTube platform security
- Third-party translation service security
- User's system or network security

### 🤝 Responsible Disclosure

We believe in responsible disclosure and will:

- Work with you to understand and fix the issue
- Provide credit for your discovery (if desired)
- Keep you informed of our progress
- Coordinate public disclosure timing

Thank you for helping keep YouTube Video Notes secure! 🔒
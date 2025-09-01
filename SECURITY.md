# Security Policy

## Reporting Security Vulnerabilities

The security of RepoPrompter and our users' data is extremely important to us. If you discover a security vulnerability, please help us address it responsibly. Although, as the app is completely local and we don't collect analytics or any other data, the risk of a security vulnerability is minimal. We only check licenses for paid versions and store them in the app's data directory.

## How to Report

**Please do NOT report security vulnerabilities through public GitHub issues.**

Instead, please report them privately by emailing [repoprompter@gmail.com](mailto:repoprompter@gmail.com) with the subject line "Security Vulnerability Report".

## What to Include

Please include as much information as possible:

- **Type of vulnerability** and its potential impact
- **Step-by-step instructions** to reproduce the issue
- **Proof of concept** or exploit code (if applicable)
- **Suggested fix** (if you have one)
- **Your contact information** for follow-up

## Response Process

1. **Acknowledgment**: We'll acknowledge receipt within 24-48 hours
2. **Investigation**: We'll investigate and assess the vulnerability
3. **Fix Development**: If confirmed, we'll develop and test a fix
4. **Disclosure**: We'll coordinate disclosure timing with you
5. **Credit**: We'll provide appropriate credit for responsible disclosure

## Security Best Practices

RepoPrompter is designed with security in mind:

### Local-First Architecture

- All code processing happens locally on your machine
- No code is transmitted to external servers
- Complete offline functionality

### Data Protection  

- Files are only read when explicitly selected
- No automatic file scanning or indexing
- No telemetry or usage data collection

### Safe File Operations

- XML diff parsing includes path traversal protection
- File modifications require user confirmation
- Preview changes before applying

## Supported Versions

Security updates are provided for:

- **Latest stable release**: Full security support
- **Previous major version**: Critical security fixes only
- **Older versions**: No security support (please upgrade)

## Security-Related Configuration

### Recommended Settings

- Keep RepoPrompter updated to the latest version
- Review file selections before generating prompts
- Always preview diffs before applying changes
- Use reputable AI services with their own security measures

### Enterprise Usage

For enterprise environments with additional security requirements:
- Contact [repoprompter@gmail.com](mailto:repoprompter@gmail.com) for guidance
- Consider network isolation if processing highly sensitive code
- Implement regular security reviews of selected files

## Responsible Disclosure

We believe in responsible disclosure and will:

- Work with security researchers to address vulnerabilities
- Provide credit to researchers (unless they prefer anonymity)
- Coordinate public disclosure timing
- Release security advisories when appropriate

## Contact

For all security-related inquiries:
- **Email**: [repoprompter@gmail.com](mailto:repoprompter@gmail.com)
- **Subject**: Security Vulnerability Report
- **Response Time**: 24-48 hours for acknowledgment

Thank you for helping keep RepoPrompter secure! 🔒
# Security Policy

## Supported Versions

We actively support the latest stable version of each component in the Vagas Pra JR project. Security updates are provided for supported versions only.

| Version | Supported          |
| ------- | ------------------ |
| Latest  | :white_check_mark: |
| Older   | :x:                |

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues.**

If you discover a security vulnerability in any of the Vagas Pra JR sub-projects, please follow these steps:

### Steps to Report

1. **Email the maintainers directly** or use GitHub's private vulnerability reporting feature
2. **Include detailed information** about the vulnerability:
   - Description of the vulnerability
   - Steps to reproduce
   - Potential impact
   - Suggested fix (if you have one)
3. **Allow time for response** - we will acknowledge your report within 48 hours
4. **Work with maintainers** to resolve the issue

### What to Include

- **Affected component**: Which repository/component is affected?
- **Vulnerability type**: XSS, SQL injection, authentication bypass, etc.
- **Severity**: Critical, High, Medium, Low
- **Proof of concept**: Code or steps demonstrating the vulnerability
- **Suggested fix**: If you have ideas for how to fix it

### Response Timeline

- **Acknowledgement**: Within 48 hours
- **Initial assessment**: Within 7 days
- **Update on progress**: Every 14 days until resolved
- **Public disclosure**: After the fix is released (with your permission)

### Security Best Practices for Contributors

When contributing to Vagas Pra JR:

1. **Never commit secrets**, API keys, passwords, or credentials
2. **Use environment variables** for sensitive configuration
3. **Validate and sanitize** all user input
4. **Follow secure coding practices**:
   - Use parameterized queries (prevent SQL injection)
   - Escape user input (prevent XSS)
   - Implement proper authentication and authorization
   - Use HTTPS for all connections
   - Keep dependencies up to date
5. **Review dependencies** for known vulnerabilities
6. **Test security** alongside functionality

### Security Checklist

Before submitting a PR, ensure:

- [ ] No hardcoded credentials or secrets
- [ ] Environment variables used for sensitive data
- [ ] User input is validated and sanitized
- [ ] Authentication and authorization properly implemented
- [ ] SQL injection prevention measures in place
- [ ] XSS prevention measures in place
- [ ] Dependencies are up to date
- [ ] No sensitive data in logs or error messages
- [ ] HTTPS used for all external connections
- [ ] CORS configured correctly

### Known Security Considerations

- **API Keys**: Must be stored in environment variables, never in code
- **Database Credentials**: Must use environment variables or secure vaults
- **Session Management**: Use secure, HTTP-only cookies
- **Password Storage**: Use secure hashing algorithms (bcrypt, argon2, etc.)
- **Authentication**: Implement proper token expiration and refresh
- **Rate Limiting**: Protect APIs from abuse
- **Input Validation**: Validate and sanitize all user inputs
- **Output Encoding**: Encode output to prevent XSS

### Security Updates

Security updates will be:

- **Prioritized** over feature development
- **Released** as soon as fixes are ready and tested
- **Documented** in release notes
- **Credited** to the reporter (with permission)

### Responsible Disclosure

We follow responsible disclosure practices:

1. **Report privately** - Do not publicly disclose vulnerabilities
2. **Give time to fix** - Allow maintainers time to address the issue
3. **Coordinate disclosure** - Work with maintainers on timing
4. **Credit contributors** - Reporters will be credited (with permission)

### Contact

For security concerns, please contact the project maintainers directly or use GitHub's private vulnerability reporting feature.

Thank you for helping keep Vagas Pra JR secure! 🔒


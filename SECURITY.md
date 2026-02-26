# Security Policy

## Supported Versions

We release patches for security vulnerabilities in the following versions:

| Version | Supported          |
| ------- | ------------------ |
| 1.3.x   | :white_check_mark: |
| 1.2.x   | :white_check_mark: |
| 1.1.x   | :x:                |
| 1.0.x   | :x:                |
| < 1.0   | :x:                |

## Reporting a Vulnerability

We take the security of **pxp-cli** seriously. If you believe you have found a security vulnerability, please report it to us as described below.

### Please DO NOT:

- Open a public GitHub issue for the vulnerability
- Disclose the vulnerability publicly before it has been addressed

### Please DO:

1. **Email us directly** at [INSERT SECURITY EMAIL HERE] with:
   - Description of the vulnerability
   - Steps to reproduce the issue
   - Potential impact
   - Any suggested fixes (if you have them)

2. **Include the following information** (if applicable):
   - Type of vulnerability (e.g., code execution, privilege escalation, etc.)
   - Full paths of source file(s) related to the vulnerability
   - Location of the affected source code (tag/branch/commit)
   - Any special configuration required to reproduce the issue
   - Step-by-step instructions to reproduce the issue
   - Proof-of-concept or exploit code (if possible)
   - Impact of the issue, including how an attacker might exploit it

### What to Expect:

- **Acknowledgment**: We will acknowledge receipt of your report within 48 hours
- **Assessment**: We will investigate and assess the vulnerability
- **Updates**: We will keep you informed of our progress
- **Resolution**: Once resolved, we will:
  - Release a security patch
  - Credit you in the security advisory (unless you prefer to remain anonymous)
  - Publish a security advisory

### Timeline:

- **48 hours**: Initial response and acknowledgment
- **7 days**: Preliminary assessment and severity rating
- **30 days**: Target for releasing a fix (depending on complexity)

## Security Best Practices

When using **pxp-cli**:

### 1. Run with Appropriate Permissions

- Only run **pxp** commands as Administrator when necessary
- Don't grant unnecessary elevated permissions

### 2. Verify Downloads

- Only download **pxp** from official sources:
  - [GitHub Releases](https://github.com/pphatdev/pxp-cli/releases)
  - Official repository
- Verify installer signatures when available

### 3. Keep Software Updated

- Use the latest version of **pxp-cli**
- Keep Windows and PowerShell updated
- Keep XAMPP and PHP updated

### 4. Review Configuration Changes

- Check Apache configuration changes made by **pxp**
- Review `httpd-xampp.conf` periodically
- Keep backups of your configurations

### 5. Secure Your PHP Environment

- Use appropriate `php.ini` security settings
- Disable unnecessary PHP extensions
- Keep PHP versions updated with security patches

### 6. Monitor Logs

- Regularly check Apache error logs
- Monitor for unusual activity
- Review system logs

## Known Security Considerations

### PowerShell Execution Policy

**pxp** bypasses PowerShell execution policy to run scripts. This is necessary for the tool to function but means:

- Scripts can execute without signature verification
- Only download **pxp** from trusted sources
- Verify the integrity of scripts before running

### Administrator Privileges

**pxp** requires administrator privileges to:

- Modify XAMPP directory structure
- Update Apache configuration
- Restart Apache service

This is necessary for the tool's functionality. Always:

- Run from a trusted terminal
- Review changes made by the tool
- Keep backups

### File System Operations

**pxp** performs file system operations including:

- Renaming PHP directories
- Modifying configuration files
- Downloading and extracting archives

Risks are mitigated by:

- Backup creation before changes
- Validation before operations
- Safe error handling

## Security Updates

Security updates will be released as soon as possible after a vulnerability is confirmed. Updates will be:

- Published as new releases on GitHub
- Documented in the CHANGELOG
- Announced via:
  - GitHub Security Advisory
  - Release notes
  - README updates

## Attribution

We believe in responsible disclosure and will credit security researchers who report vulnerabilities to us (unless they prefer to remain anonymous).

## Questions?

If you have questions about this security policy, please open a GitHub issue with the label "security-question" or contact us via email.

## References

- [OWASP Top Ten](https://owasp.org/www-project-top-ten/)
- [PowerShell Security Best Practices](https://docs.microsoft.com/en-us/powershell/scripting/security/)
- [Apache Security Tips](https://httpd.apache.org/docs/2.4/misc/security_tips.html)
- [PHP Security](https://www.php.net/manual/en/security.php)

---

**Last Updated**: February 26, 2026

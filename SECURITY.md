# Security Policy

## RetroPi5 ISO Security Policy

RetroPi5 ISO is committed to providing a secure and reliable platform for Raspberry Pi 5 users.

This document explains how security issues should be reported and how they are handled.

---

# Supported Versions

The following versions currently receive security updates.

| Version | Supported |
|----------|------------|
| 1.x.x | Yes |
| 0.x.x | No |

Only the latest stable release is guaranteed to receive security fixes.

---

# Reporting Security Vulnerabilities

If you discover a security issue, please report it responsibly.

Examples include:

- Privilege escalation vulnerabilities
- Authentication bypasses
- Remote code execution vulnerabilities
- Command injection vulnerabilities
- Insecure default credentials
- Information disclosure vulnerabilities
- Network security issues

---

# Do Not Publicly Disclose

Please do not create a public GitHub issue for security vulnerabilities before a fix is available.

Public disclosure before a fix may place users at risk.

---

# Information To Include

Please provide as much information as possible:

## Vulnerability Description

A clear description of the issue.

## Affected Version

Example:

RetroPi5 ISO v1.0.0

## Hardware

Example:

Raspberry Pi 5 8GB

## Reproduction Steps

Detailed instructions that reproduce the issue.

## Expected Behavior

What should have happened.

## Actual Behavior

What happened instead.

## Proof of Concept

If available.

---

# Response Process

After receiving a report:

1. Confirm receipt.
2. Verify the vulnerability.
3. Assess severity.
4. Develop a fix.
5. Test the fix.
6. Publish an update.
7. Publish security advisory.

---

# Security Design Principles

RetroPi5 ISO follows these principles:

## No Default Passwords

Users create credentials during first boot.

## Unique Machine Identity

Each installation generates:

- New machine-id
- New SSH host keys

## No Embedded Secrets

The project will never intentionally include:

- API keys
- SSH keys
- Passwords
- Tokens

## Secure Defaults

Features are configured with security in mind.

---

# Security Best Practices

Users should:

- Keep systems updated
- Use strong passwords
- Enable SSH only when needed
- Disable unused services
- Regularly back up data

---

# Third-Party Components

RetroPi5 ISO includes software from:

- Raspberry Pi OS
- RetroPie
- RetroArch
- EmulationStation

Security issues in those projects may affect RetroPi5 ISO.

Users should monitor upstream projects for security advisories.

---

# Security Contact

For security-related concerns, contact the maintainer through GitHub.

Thank you for helping improve the security of RetroPi5 ISO.
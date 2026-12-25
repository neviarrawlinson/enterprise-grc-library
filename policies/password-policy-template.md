# Password Policy Template

## Purpose

This policy defines the minimum password requirements to ensure the protection of the organization's systems and data from unauthorized access. It applies to all employees, contractors, and third-party users who access company systems.

---

## Scope

This policy applies to:

- All systems that require user authentication
- All personnel using organization-owned or managed systems
- All third-party vendors or service accounts with access to internal systems

---

## Policy Requirements

| Control Area | Requirement |
|--------------|-------------|
| **Password Length** | Minimum of 15 characters when a password is the only factor, or 12 characters when it is used with MFA. Systems must accept passwords of at least 64 characters |
| **Allowed Characters** | All printable characters and spaces are allowed. Systems must not require a mix of uppercase, lowercase, numbers, or special characters |
| **Blocked Passwords** | New passwords must be checked against a list of common, expected, and compromised passwords, and rejected if they match. The user must be told why |
| **Reuse Limit** | Cannot reuse any of the last 5 passwords |
| **Password Changes** | Passwords must be changed when there is evidence of compromise. Scheduled changes, such as every 90 days, must not be required for user accounts |
| **Password Managers** | Systems must allow password managers and autofill, and should allow pasting |
| **Hints and Security Questions** | Password hints visible before sign-in and security questions must not be used |
| **Lockout** | Account locked after 5 failed login attempts |
| **Storage** | Passwords must be salted and hashed with an approved password hashing scheme |
| **Multi-Factor Auth** | MFA required for all users on all systems. Any exception must be documented, approved, and reviewed at least quarterly |

Service account credentials are rotated as set out in the [Access Control Policy](access-control-policy.md). If a contract, regulation, or standard that applies to you requires scheduled password changes or character rules, follow it for the systems in scope and record the reason.

---

## Best Practices

- Use a long passphrase made of several unrelated words
- Avoid using common words or patterns (e.g., “Password123!”)
- Use a password manager to generate and store secure credentials
- Do not write down or share passwords with others

---

## Violations

Failure to adhere to this policy may result in disciplinary action, including revocation of access rights or termination of employment. Security incidents caused by password negligence will be subject to incident response procedures.

---

## Review Cycle

This policy shall be reviewed annually or when significant changes occur in system architecture, threat landscape, or regulatory requirements.

---

## References

- [NIST SP 800-63B-4](https://csrc.nist.gov/pubs/sp/800/63/b/4/final): Digital Identity Guidelines: Authentication and Authenticator Management (2025)
- ISO/IEC 27001:2022 Annex A.5.17: Authentication information, and A.8.5: Secure authentication
- CIS Controls v8 – Control 5 (Account Management)

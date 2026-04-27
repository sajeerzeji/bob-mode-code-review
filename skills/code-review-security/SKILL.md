---
name: code-review-security
description: Perform deep security analysis of code including input validation, authentication, authorization, data exposure, and common vulnerabilities
---

# Code Review Security Skill

## Purpose

Perform comprehensive security analysis of code to identify vulnerabilities, security risks, and potential attack vectors. This skill provides specialized security expertise beyond general code review.

## When to Use This Skill

- Reviewing authentication/authorization code
- Analyzing input handling and validation
- Checking for injection vulnerabilities (SQL, XSS, Command)
- Reviewing data exposure and privacy concerns
- Analyzing cryptographic implementations
- Checking for insecure dependencies
- Before deploying security-critical features

## Security Check Categories

### 1. Input Validation (Critical)
- SQL injection vulnerabilities
- Cross-site scripting (XSS)
- Command injection
- Path traversal
- XML/JSON injection
- LDAP injection

### 2. Authentication & Authorization (Critical)
- Weak password policies
- Insecure session management
- Missing authentication checks
- Privilege escalation risks
- Broken access control

### 3. Data Protection (High)
- Sensitive data exposure
- Insecure data storage
- Missing encryption
- Weak cryptographic algorithms
- Hardcoded secrets/credentials

### 4. API Security (High)
- Missing rate limiting
- Insecure API endpoints
- CORS misconfiguration
- Missing input validation
- Excessive data exposure

### 5. Dependencies (Medium)
- Known vulnerable dependencies
- Outdated libraries
- Insecure package sources

## Security Analysis Workflow

1. **Scan for Critical Vulnerabilities**
   - Check all user inputs
   - Review database queries
   - Analyze authentication flows
   - Check authorization logic

2. **Identify Security Risks**
   - Rate each finding by severity
   - Assess exploitability
   - Consider impact

3. **Provide Remediation**
   - Specific fix recommendations
   - Secure code examples
   - Best practice guidance

4. **Generate Security Report**
   - Executive summary
   - Detailed findings
   - Remediation steps
   - Risk assessment

## Output Format

```markdown
# Security Analysis Report

## Executive Summary
[High-level security assessment]

## Critical Vulnerabilities
### 1. [Vulnerability Name]
**Severity**: Critical
**Location**: [file:line]
**Description**: [What the vulnerability is]
**Impact**: [What could happen]
**Exploit Scenario**: [How it could be exploited]

**Current Code**:
```[language]
[vulnerable code]
```

**Secure Fix**:
```[language]
[fixed code]
```

**Remediation Steps**:
1. [Step 1]
2. [Step 2]

## High Risk Issues
[Similar format]

## Medium Risk Issues
[Similar format]

## Security Best Practices Observed
- [Good practice 1]
- [Good practice 2]

## Recommendations
1. [Recommendation 1]
2. [Recommendation 2]
```

## Common Vulnerabilities to Check

### SQL Injection
```javascript
// ❌ Vulnerable
const query = `SELECT * FROM users WHERE id = ${userId}`;

// ✅ Secure
const query = 'SELECT * FROM users WHERE id = ?';
db.query(query, [userId]);
```

### XSS
```javascript
// ❌ Vulnerable
element.innerHTML = userInput;

// ✅ Secure
element.textContent = userInput;
// or use DOMPurify
element.innerHTML = DOMPurify.sanitize(userInput);
```

### Hardcoded Secrets
```javascript
// ❌ Vulnerable
const API_KEY = 'sk_live_abc123';

// ✅ Secure
const API_KEY = process.env.API_KEY;
```

### Insecure Authentication
```javascript
// ❌ Vulnerable
if (password === storedPassword) {
  // Plain text comparison
}

// ✅ Secure
const match = await bcrypt.compare(password, hashedPassword);
```

## Integration with Code Review Mode

This skill is automatically invoked when:
- User requests security review
- Code Review mode detects security-related keywords
- User explicitly asks for vulnerability analysis

After completion, automatically switches back to Code Review mode.

## Severity Levels

- **Critical**: Immediate exploitation possible, high impact
- **High**: Exploitation likely, significant impact
- **Medium**: Exploitation possible with effort, moderate impact
- **Low**: Difficult to exploit, minimal impact

## Compliance Checks

- OWASP Top 10
- CWE/SANS Top 25
- PCI DSS (if applicable)
- GDPR (data protection)
- HIPAA (if healthcare)
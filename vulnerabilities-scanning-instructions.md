# GitHub Copilot Instructions for Static Code Security Scanning

## Project Overview
This is a Java/Gradle project. Security is a critical concern. The goal for this task is to get a list of all vulnarabilities based on static code analysis that can be understood by java developers.

## Security Focus Areas
When performing static code analysis and security scanning, focus on the following areas:

## Restrictions/Format
- do not change any code
- do not add any dependencies
- do not run any commands that modify the project
- do not provide code snippets with fixes
- provides actionable remediation steps prioritized by severity and timeline
- generate report using Scanning Report Template
- save generated report to a csv file in the project root directory named as application name,
- the table should conform to format that contains all vulnerabilities in a structured table  with the following columns:
    - ID: Sequential vulnerability identifier
    - Category: Dependency, Code, or Configuration
    - Vulnerability Name: Clear name of the issue
    - CWE: Common Weakness Enumeration identifier
    - CVSS Score: Numerical severity score
    - Severity: Critical/High/Medium/Low classification
    - Status: Confirmed/Requires Verification/Potential
    - Occurrences: How many instances found
    - Files Affected: Specific file paths
    - Description: Detailed explanation of the vulnerability
    - Exploitability: How easy it is to exploit
    - Recommendation: Specific fix guidance
    - Priority: Immediate/High/Medium/Low priority
    - Timeline: Expected remediation timeframe

### 1. Dependency Security
- Check all dependencies for vulnerabilities using OWASP databases
- Check for deprecated or unmaintained libraries

### 2. Data Handling
- Treat heap dumps as sensitive data
- Check for logging sensitive information from memory dumps

### 3. Error Handling
- Check for exposed stack traces or internal paths to users
- Log security-relevant errors appropriately
- Fail securely - default to deny on errors
- Validate error messages don't leak sensitive information

### 4. Java version security vulnerabilities
- Identify the Java version used in the project
- Scan and produce report about security vulnerabilities in the Java version used

## Coding Standards
- Follow principle of least privilege
- Minimize attack surface
- Use secure defaults
- Keep security logic simple and auditable


#### Check for Known Vulnerable Libraries
- check General Vulnerability Database (GVDB) for known issues
- check OSV database for known issues
- check Github Avisory Database for known issues

---

## Scanning Report Template

### Security Vulnerability Scan Report

**Project**: hprof-tools
**Scan Date**: [DATE]
**Scanner**: [YOUR NAME]
**Java Version**: [VERSION]

---

#### Executive Summary
- Total vulnerabilities found: [COUNT]
- Critical (CVSS 9.0-10.0): [COUNT]
- High (CVSS 7.0-8.9): [COUNT]
- Medium (CVSS 4.0-6.9): [COUNT]
- Low (CVSS 0.1-3.9): [COUNT]

---

#### 1. Dependency Vulnerabilities

##### Critical/High Severity
| Dependency | Current Version | CVE | CVSS | Recommendation |
|------------|----------------|-----|------|----------------|
| [NAME] | [VERSION] | [CVE-XXXX] | [SCORE] | Upgrade to [VERSION] |

##### Medium/Low Severity
[List medium and low severity findings]

---

#### 2. Java Version Vulnerabilities
- Java Version: [VERSION]
- EOL Status: [Yes/No]
- Known CVEs: [LIST]
- Recommendation: [UPGRADE/OK]

---

#### 3. Code-Level Vulnerabilities

##### Path Traversal
- Occurrences: [COUNT]
- Files affected: [LIST]
- Risk level: [HIGH/MEDIUM/LOW]

##### Unsafe Deserialization
- Occurrences: [COUNT]
- Files affected: [LIST]
- Risk level: [HIGH/MEDIUM/LOW]

[Continue for each vulnerability type...]

---

#### 4. Configuration Issues
[List configuration security issues]

---

#### 5. Recommendations Priority

**Immediate (Critical - Fix in 1 week)**:
1. [ACTION ITEM]
2. [ACTION ITEM]

**High Priority (Fix in 1 month)**:
1. [ACTION ITEM]
2. [ACTION ITEM]

**Medium Priority (Fix in 3 months)**:
1. [ACTION ITEM]

**Low Priority (Plan for future)**:
1. [ACTION ITEM]

---

## CVSS Severity Levels

### CRITICAL (9.0 - 10.0)
- ⚠️ **IMMEDIATE ACTION REQUIRED**
- Remote code execution
- Authentication bypass
- Complete system compromise
- Data exfiltration

### HIGH (7.0 - 8.9)
- ⚠️ **FIX WITHIN 1 WEEK**
- Privilege escalation
- Sensitive information disclosure
- Significant security impact
- Denial of service (high impact)

### MEDIUM (4.0 - 6.9)
- ⚠️ **FIX WITHIN 1 MONTH**
- Limited information disclosure
- Moderate security impact
- Denial of service (limited)
- Security misconfiguration

### LOW (0.1 - 3.9)
- ℹ️ **PLAN FOR FUTURE**
- Minor information disclosure
- Low security impact
- Best practice violations
- Cosmetic security issues

---

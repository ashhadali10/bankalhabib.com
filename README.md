# zeffy.com
Responsible Disclosure Guidelines

Client: zeffy
Scope: *.zeffy.com (all subdomains of zeffy.com)
Contact: security@zeffy.com

---

1. Overview

These guidelines describe how security researchers may responsibly report potential security vulnerabilities affecting *.zeffy.com. By participating, you agree to follow these rules. We appreciate your help in keeping our systems and users safe.

2. Scope

In scope:

· All subdomains of zeffy.com (wildcard scope: *.zeffy.com)

Out of scope (unless explicitly agreed otherwise):

· Third-party services, vendors, or infrastructure not owned or controlled by zeffy
· Social engineering of employees, contractors, or customers
· Physical attacks
· Denial of Service (DoS/DDoS) testing
· Spam or automated scanning that degrades service availability

If you are unsure whether a target falls within scope, contact us at security@zeffy.com before testing.

3. Rules of Engagement

By testing, you agree to:

· Test only your own accounts. Do not access, modify, or exfiltrate data belonging to other users or accounts.
· No Denial of Service (DoS/DDoS). Do not perform attacks intended to disrupt, degrade, or overload services, including volumetric, application-layer, or resource-exhaustion attacks.
· No social engineering. Do not attempt phishing, pretexting, vishing, or any manipulation of employees, contractors, or customers.
· No physical attacks or attempts to access premises.
· No malware or persistence mechanisms.
· Minimize impact. Use the least intrusive method necessary to demonstrate a vulnerability. Stop testing once you have confirmed it.
· Protect privacy. Do not publicly disclose, share, or retain any data you encounter beyond what is necessary to report the issue.
· No public disclosure before coordinated resolution (see Section 5).

4. How to Report

Send all reports to security@zeffy.com.

Please include:

· A clear description of the vulnerability and its potential impact
· Steps to reproduce (proof of concept, screenshots, or request/response samples)
· Affected URL(s) / subdomain(s)
· Your contact details for follow-up
· Whether you intend to publish (and when)

Encryption: If you need to send sensitive details, request our PGP key at security@domain.com before sending.

5. Disclosure Process & Timeline

· Acknowledgement: We aim to acknowledge your report within 3 business days.
· Triage: We will validate and assess severity, and may contact you for clarification.
· Remediation: We will work to resolve confirmed issues in a timely manner based on severity.
· Coordinated disclosure: We ask that you do not publicly disclose the vulnerability until we confirm remediation or agree on a disclosure date. We aim to keep you informed of progress.
· Credit: With your permission, we will acknowledge your contribution in our hall of fame / acknowledgements.

6. Safe Harbor

We will not pursue legal action or initiate complaints against researchers who:

· Act in good faith and follow these guidelines
· Test only within the defined scope
· Report findings promptly to security@zeffy.com
· Avoid privacy violations, data destruction, and service disruption

If you accidentally cause harm or access more data than intended, stop immediately and report it to security@zeffy.com.

7. Exclusions

The following are generally not considered valid vulnerabilities under this program (unless they demonstrate concrete impact):

· Self-XSS
· Missing security headers without demonstrable impact
· Automated scanner output without validation
· Reports based solely on outdated software versions
· Username/email enumeration without meaningful impact
· Clickjacking on pages without sensitive actions

8. Questions

For any questions about scope, testing, or these guidelines, contact security@zeffy.com before proceeding.

---

These guidelines may be updated at any time. The latest version will be provided upon request.

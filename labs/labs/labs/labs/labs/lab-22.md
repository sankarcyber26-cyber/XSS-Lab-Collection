# Lab 22 – Exploiting Cross-Site Scripting to Capture Passwords

## Lab Information
- **Platform:** PortSwigger Web Security Academy
- **Category:** Cross-Site Scripting (XSS)
- **Difficulty:** Practitioner
- **Lab Status:** Solved
- **Vulnerability Type:** Stored XSS
- **Affected Functionality:** Blog Comments

## Objective
Understand how a Stored XSS vulnerability can expose a victim's username and password and compromise their account.

## Vulnerability Explanation
The blog comment functionality contains a Stored XSS vulnerability.

User-submitted comments are stored and displayed to other users.

When untrusted content is rendered without proper sanitization, injected HTML and JavaScript can execute in the victim's browser.

This can create a serious risk of exposing sensitive authentication information.

## Lab Environment
- PortSwigger Web Security Academy
- Burp Suite Professional
- Burp Collaborator
- Browser Developer Tools

## Attack Scenario – High-Level Overview

1. Identify the Stored XSS vulnerability in the blog comment functionality.
2. Understand how submitted comments are stored and displayed.
3. Analyze how the simulated victim interacts with the comments.
4. Understand how malicious injected content can target authentication information.
5. Observe the security impact in the authorized Academy lab.
6. Study how exposed credentials can lead to account compromise.

**Security note:** Credential-capture payloads, credential exfiltration instructions, and instructions for logging in with another user's captured credentials are intentionally omitted from this public write-up.

## Security Impact

Successful exploitation may lead to:

- Username and password exposure.
- Unauthorized account access.
- Account takeover.
- Exposure of private user information.
- Unauthorized actions performed as the victim.

## Root Cause
The application does not safely handle untrusted user input before storing and displaying blog comments.

As a result, attacker-controlled content may execute in another user's browser.

## Prevention and Mitigation

1. Apply context-aware output encoding.
2. Sanitize untrusted HTML using a trusted sanitization library.
3. Avoid inserting user input into executable JavaScript contexts.
4. Implement a restrictive Content Security Policy (CSP).
5. Use strong password policies.
6. Implement multi-factor authentication (MFA).
7. Monitor suspicious authentication activity.

## Key Learning Outcomes
- Understood Stored XSS.
- Learned how stored content can affect other users.
- Understood credential exposure risks.
- Learned the difference between session-cookie theft and password capture.
- Practiced vulnerability analysis using Burp Suite.
- Understood the importance of secure input handling.

## Tools Used
- Burp Suite Professional
- Burp Collaborator
- Browser Developer Tools
- PortSwigger Web Security Academy

## Lab Link
[Open PortSwigger Lab](https://portswigger.net/academy/labs/launch/08d9e37603cfe2ef7cf8a21c19e9fc73e81bb5d992fe2e876f8b6891b1759d43?referrer=%2fweb-security%2fcross-site-scripting%2fexploiting%2flab-capturing-passwords)

## Conclusion
Studied how Stored XSS can threaten authentication confidentiality and lead to account compromise. Learned why secure output encoding, HTML sanitization, and strong authentication protections are important.

# Lab 21 – Exploiting Cross-Site Scripting to Steal Cookies

## Lab Information
- **Platform:** PortSwigger Web Security Academy
- **Category:** Cross-Site Scripting (XSS)
- **Difficulty:** Practitioner
- **Vulnerability Type:** Stored XSS
- **Affected Functionality:** Blog Comments
- **Lab Status:** Solved

## Objective
Understand how a Stored XSS vulnerability can expose a victim's session information and create a session hijacking risk.

## Vulnerability Explanation
The blog comment functionality contains a Stored XSS vulnerability.

User-submitted content is stored by the application and later displayed to other users.

If the application does not safely handle this content, injected JavaScript may execute in another user's browser.

This can expose sensitive session information when cookies are accessible to JavaScript.

## Lab Environment
- PortSwigger Web Security Academy
- Burp Suite Professional
- Burp Collaborator
- Browser Developer Tools

## Attack Scenario – High-Level Overview

1. Identify the Stored XSS vulnerability in the blog comment functionality.
2. Understand how submitted comments are stored and displayed.
3. Analyze the simulated victim's interaction with the comments.
4. Understand how unsafe JavaScript execution can expose session information.
5. Observe the security impact using the authorized Academy lab environment.
6. Study how session impersonation risks arise from compromised session credentials.

**Note:** Session-cookie exfiltration payloads and instructions for reusing captured session credentials are intentionally omitted from this public write-up.

## Security Impact

A successful Stored XSS vulnerability may result in:

- Exposure of sensitive session information.
- Unauthorized access to another user's account.
- Session hijacking.
- Unauthorized actions performed using the victim's session.
- Loss of confidentiality and account integrity.

## Root Cause
The application allows untrusted user input to be stored and rendered without appropriate output encoding and sanitization.

This allows attacker-controlled JavaScript to execute in another user's browser.

## Prevention and Mitigation

1. Apply context-aware output encoding.
2. Sanitize untrusted HTML using a trusted sanitization library.
3. Set session cookies with the HttpOnly flag.
4. Set the Secure flag for HTTPS-only transmission.
5. Configure an appropriate SameSite cookie policy.
6. Implement a restrictive Content Security Policy (CSP).
7. Avoid inserting untrusted content into executable JavaScript contexts.

## Key Learning Outcomes
- Understood Stored XSS.
- Learned how victim interaction can trigger stored malicious content.
- Understood session-cookie exposure.
- Learned the relationship between XSS and session hijacking.
- Understood the security benefits of HttpOnly, Secure, and SameSite.
- Practiced vulnerability analysis using Burp Suite.

## Tools Used
- Burp Suite Professional
- Burp Collaborator
- Browser Developer Tools
- PortSwigger Web Security Academy

## Lab Link
[Open PortSwigger Lab](https://portswigger.net/academy/labs/launch/0c567d752c198d06a7a3e449249118740a13247871b21c6aab286522fe52f6aa?referrer=%2fweb-security%2fcross-site-scripting%2fexploiting%2flab-stealing-cookies)

## Conclusion
Studied the impact of Stored XSS on session confidentiality and account security. Learned why secure cookie configuration and proper output encoding are essential to prevent session compromise.

# Lab 14: Reflected XSS into HTML Context with Most Tags and Attributes Blocked

**Difficulty:** Practitioner  
**Status:** Solved  
**Category:** Reflected XSS / WAF Bypass

## Lab Description

This lab contains a reflected XSS vulnerability in the search functionality. A Web Application Firewall (WAF) attempts to protect the application by blocking common XSS tags and attributes.

The objective is to identify an allowed HTML context and event handler to demonstrate the vulnerability.

## Objective

Bypass the WAF and trigger the `print()` function without requiring manual user interaction.

## Steps Performed

1. Tested a standard XSS vector and observed that the WAF blocked it.
2. Intercepted the search request using Burp Suite.
3. Sent the request to Burp Intruder.
4. Used the PortSwigger XSS Cheat Sheet tag list to test which HTML tags were accepted.
5. Compared HTTP response codes to identify an allowed tag.
6. Tested event-handler attributes using Burp Intruder.
7. Compared the responses to identify an allowed event handler.
8. Used the lab's exploit server to demonstrate the vulnerability.
9. Stored and delivered the lab exploit for verification.
10. Confirmed that the lab was solved.

## Vulnerability Analysis

The application relies on a Web Application Firewall to block common XSS payloads.

However, blocking a list of known tags and attributes is not a reliable XSS prevention strategy. An attacker may identify an allowed HTML element and event handler that the filter does not recognize.

This demonstrates why blacklist-based filtering is insufficient.

## Impact

A successful WAF bypass may allow reflected JavaScript execution in a victim's browser under the vulnerable application's origin.

## Remediation

- Do not rely only on WAF rules to prevent XSS.
- Apply context-aware output encoding.
- Use a trusted HTML sanitization library where HTML input is required.
- Implement a restrictive Content Security Policy (CSP).
- Validate and safely handle untrusted input.
- Test security controls against different HTML elements and event-handler contexts.

## Tools Used

- Burp Suite Proxy
- Burp Suite Intruder
- Burp Suite Repeater
- PortSwigger XSS Cheat Sheet
- PortSwigger Web Security Academy Exploit Server

## Learning Outcome

Learned how to use Burp Intruder to identify allowed HTML tags and event-handler attributes, understand WAF limitations, and recognize why blacklist-based XSS protection is not sufficient.

## Reference

[PortSwigger Web Security Academy – Lab](https://portswigger.net/academy/labs/launch/626e9e76c544af64db41c2723c8720ab0f25bf6f4c14b8d47c81a2790c472bad?referrer=%2fweb-security%2fcross-site-scripting%2fcontexts%2flab-html-context-with-most-tags-and-attributes-blocked)

[PortSwigger XSS Cheat Sheet](https://portswigger.net/web-security/cross-site-scripting/cheat-sheet)

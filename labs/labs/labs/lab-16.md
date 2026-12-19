# Lab 16: Reflected XSS with Some SVG Markup Allowed

**Difficulty:** Practitioner  
**Status:** Solved  
**Category:** Reflected XSS / SVG Injection

## Lab Description

This lab contains a reflected XSS vulnerability in the search functionality.

The application blocks common HTML tags but allows some SVG markup and event attributes. This incomplete filtering can allow an attacker to inject executable content.

## Objective

Identify an allowed SVG element and event attribute to trigger the `alert()` function.

## Steps Performed

1. Tested a standard HTML XSS payload and observed that it was blocked.
2. Intercepted the search request using Burp Suite.
3. Sent the request to Burp Intruder.
4. Used the PortSwigger XSS Cheat Sheet to test different HTML and SVG tags.
5. Compared HTTP response codes to identify allowed SVG-related tags.
6. Tested event-handler attributes using Burp Intruder.
7. Identified that the application allowed certain SVG markup and an event attribute.
8. Used the lab-provided test URL to verify JavaScript execution.
9. Confirmed that the lab was solved.

## Vulnerability Analysis

The application uses incomplete filtering to block common HTML tags and attributes.

However, some SVG elements and event handlers are still accepted. This allows user-controlled input to create an SVG-based XSS vector.

Blocking only common HTML elements is not sufficient to prevent XSS.

## Impact

An attacker may be able to execute JavaScript in a victim's browser under the vulnerable application's origin.

## Remediation

- Use a trusted HTML sanitization library.
- Apply context-aware output encoding.
- Safely handle SVG content and remove unsafe event attributes.
- Avoid relying on tag and attribute blacklists.
- Implement a restrictive Content Security Policy (CSP).

## Tools Used

- Burp Suite Proxy
- Burp Suite Intruder
- Burp Suite Repeater
- PortSwigger XSS Cheat Sheet
- Web Browser

## Learning Outcome

Learned how SVG elements and event attributes can be used in reflected XSS attacks, and how Burp Intruder can help identify weaknesses in filtering mechanisms.

## Reference

[PortSwigger Web Security Academy – SVG Markup Allowed Lab](https://portswigger.net/academy/labs/launch/20812d5112754ad4d73aab3069147bf39635016f2005c5c0062a7e766fd72ffb?referrer=%2fweb-security%2fcross-site-scripting%2fcontexts%2flab-some-svg-markup-allowed)

[PortSwigger XSS Cheat Sheet](https://portswigger.net/web-security/cross-site-scripting/cheat-sheet)

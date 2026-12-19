# Lab 15: Reflected XSS into HTML Context with All Tags Blocked Except Custom Ones

**Difficulty:** Practitioner  
**Status:** Solved  
**Category:** Reflected XSS / Custom HTML Tags

## Lab Description

This lab blocks all standard HTML tags but allows custom HTML elements.

The search functionality reflects user-controlled input into the HTML page. This creates an opportunity to demonstrate XSS using a custom HTML element and an automatically triggered event handler.

## Objective

Inject a custom HTML tag and automatically trigger the lab's JavaScript alert demonstration.

## Steps Performed

1. Opened the PortSwigger Exploit Server.
2. Identified that the lab blocks standard HTML tags but permits custom elements.
3. Prepared the lab-provided exploit using a custom HTML element.
4. Used an element ID and focus-related event handling to demonstrate automatic execution.
5. Stored the exploit on the Exploit Server.
6. Delivered the exploit to the lab victim using the provided lab functionality.
7. Verified that the lab was solved.

## Vulnerability Analysis

The application attempts to prevent XSS by blocking standard HTML tags.

However, custom HTML elements are still accepted. If user-controlled custom elements can include event handlers and receive automatic focus, JavaScript execution may still be possible.

This demonstrates that blocking standard HTML tags alone is not a complete XSS defense.

## Impact

An attacker may be able to execute JavaScript in a victim's browser under the vulnerable application's origin.

## Remediation

- Use context-aware output encoding.
- Sanitize untrusted HTML using a trusted sanitization library.
- Do not rely only on blocking standard HTML tags.
- Remove unsafe event-handler attributes from untrusted content.
- Implement a restrictive Content Security Policy (CSP).

## Tools Used

- Web Browser
- PortSwigger Web Security Academy Exploit Server

## Learning Outcome

Learned how custom HTML elements can be abused when standard HTML tags are blocked, and how automatically triggered event handlers can create XSS vulnerabilities.

## Reference

[PortSwigger Web Security Academy – Custom HTML Tags Lab](https://portswigger.net/academy/labs/launch/35d25a422af775cc93101fff0b686ae37e3ccb4844d3272061e090aa0c854ced?referrer=%2fweb-security%2fcross-site-scripting%2fcontexts%2flab-html-context-with-all-standard-tags-blocked)

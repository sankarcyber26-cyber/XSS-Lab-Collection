# Lab 09: Reflected XSS into a JavaScript String with Angle Brackets HTML Encoded

**Difficulty:** Apprentice  
**Status:** Solved  
**Category:** Reflected Cross-Site Scripting (XSS)

## Lab Description

This lab contains a reflected XSS vulnerability in the search query tracking functionality. Angle brackets are HTML encoded, but the input is reflected inside a JavaScript string.

The vulnerability can be exploited by breaking out of the JavaScript string context and triggering JavaScript execution.

## Objective

Break out of the JavaScript string and call the `alert()` function.

## Steps Performed

1. Submitted a random alphanumeric string in the search box.
2. Intercepted the search request using Burp Suite.
3. Sent the request to Burp Repeater.
4. Observed that the search input was reflected inside a JavaScript string.
5. Identified that angle brackets were HTML encoded, but JavaScript string escaping was insufficient.
6. Used the lab-provided JavaScript string breakout technique to trigger `alert(1)`.
7. Copied the resulting URL and opened it in the browser to verify the alert.

## Payload Used

```javascript
'-alert(1)-'
```

## Vulnerability Analysis

The application reflected user-controlled input inside a JavaScript string without safely handling the JavaScript context.

HTML encoding angle brackets alone does not prevent JavaScript string injection. Input must be safely encoded for the specific output context.

## Impact

An attacker may be able to execute JavaScript in a victim's browser when the vulnerable page processes a crafted search URL.

## Remediation

- Avoid inserting untrusted input directly into JavaScript code.
- Use context-aware output encoding.
- Prefer safe DOM APIs instead of dynamically constructing JavaScript.
- Validate and safely handle user-controlled input.

## Tools Used

- Burp Suite
- Web Browser
- PortSwigger Web Security Academy

## Learning Outcome

Learned how reflected XSS can occur inside a JavaScript string even when HTML angle brackets are encoded, and how JavaScript context handling is important for XSS prevention.

## Reference

[PortSwigger Web Security Academy – Lab](https://portswigger.net/academy/labs/launch/164e6fe824ef894ffa05160602259af63f6266c2e82f19714daf79a0be75e363?referrer=%2fweb-security%2fcross-site-scripting%2fcontexts%2flab-javascript-string-angle-brackets-html-encoded)

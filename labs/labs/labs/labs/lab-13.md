# Lab 13: Stored DOM XSS

**Difficulty:** Practitioner  
**Status:** Solved  
**Category:** Stored DOM-Based Cross-Site Scripting (XSS)

## Lab Description

This lab demonstrates a stored DOM-based XSS vulnerability in the blog comment functionality.

The application attempts to prevent XSS by encoding angle brackets using JavaScript's `replace()` function. However, the filtering implementation only replaces the first occurrence when a string is supplied as the first argument.

## Objective

Exploit the stored DOM vulnerability to execute the `alert()` function.

## Steps Performed

1. Opened the blog post and located the comment functionality.
2. Inspected how the application processes and displays submitted comments.
3. Identified that the application uses JavaScript's `replace()` function to encode angle brackets.
4. Recognized that the implementation only replaces the first matching occurrence.
5. Submitted the lab-provided test vector as a comment.
6. Returned to the blog post and verified that the injected HTML was processed by the browser.
7. Confirmed that the JavaScript alert executed and the lab was solved.

## Payload Used

```html
<><img src=1 onerror=alert(1)>
```

## Vulnerability Analysis

The application uses an incomplete input-filtering mechanism.

When `replace()` is called with a string as its first argument, it replaces only the first occurrence. Additional matching characters may remain unencoded.

Because the comment is stored and later processed by client-side JavaScript, the filtering weakness allows HTML injection and JavaScript execution.

## Impact

Stored DOM XSS can affect users who view the malicious comment. The injected content may execute in their browsers under the vulnerable application's origin.

## Remediation

- Do not rely on simple string replacement for HTML sanitization.
- Use a reputable HTML sanitization library when HTML input is required.
- Prefer `textContent` instead of `innerHTML` for displaying untrusted text.
- Apply context-aware output encoding.
- Treat stored user-generated content as untrusted.

## Tools Used

- Web Browser
- Browser Developer Tools
- PortSwigger Web Security Academy

## Learning Outcome

Learned how incomplete character replacement can create a stored DOM XSS vulnerability and why reliable output encoding and sanitization are important.

## Reference

[PortSwigger Web Security Academy – Stored DOM XSS Lab](https://portswigger.net/academy/labs/launch/a2e1b73b9b37946f3a6b2d3bef063907db04eede2ec15f0b9c17518818b81ec8?referrer=%2fweb-security%2fcross-site-scripting%2fdom-based%2flab-dom-xss-stored)

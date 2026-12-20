# Lab 27 – Reflected XSS Protected by Very Strict CSP, with Dangling Markup Attack

## Lab Information
- **Platform:** PortSwigger Web Security Academy
- **Category:** Cross-Site Scripting (XSS) – Content Security Policy
- **Difficulty:** Practitioner
- **Status:** Solved
- **Main Concepts:** Strict CSP, Dangling Markup, Form Hijacking, CSRF Token, Client-side Validation

## Objective
Understand how a reflected XSS vulnerability can be combined with a dangling markup technique to interfere with a form submission, even when a strict Content Security Policy blocks common script-based attacks.

The lab objective involves abusing the victim's account form and its CSRF protection to change the email address.

## Vulnerability Overview

The application reflects user-controlled input into an HTML page.

Although common JavaScript-based XSS payloads are blocked, the reflected input can still affect the structure of the HTML document.

This creates an opportunity for a dangling markup attack.

### What is Strict CSP?

Content Security Policy (CSP) is a browser security mechanism that restricts which resources and scripts a page can load or execute.

A strict CSP can block:
- Inline JavaScript.
- Scripts from unauthorized external domains.
- Other unauthorized resource loads.

However, CSP must be configured carefully. Missing or weak directives can leave other browser behaviors insufficiently restricted.

### What is Dangling Markup?

Dangling markup occurs when attacker-controlled input causes the browser to interpret HTML differently from the developer's intended structure.

It can affect how the browser parses elements and form-related markup, even when ordinary JavaScript execution is blocked.

### What is Form Hijacking?

Form hijacking occurs when an injected HTML element changes where or how an existing form submits its data.

This can be dangerous when the form contains sensitive information, such as a CSRF token.

## Lab Analysis

### 1. Inspect the Email Form

After logging in with the provided lab account, I inspected the change-email functionality.

I observed:
- The email field used client-side validation.
- The form contained a hidden CSRF token.
- The token was required for the email-change operation.

### 2. Examine Client-side Validation

The email field's input type and browser-side validation affected which values could be submitted.

This demonstrated that client-side validation is not a security boundary. Server-side validation must independently verify submitted data.

### 3. Identify the Reflected Input

I examined how the `email` query parameter was reflected in the account page.

The input was reflected into the HTML, but common script-based payloads did not execute.

### 4. Confirm CSP Protection

Browser DevTools showed that the Content Security Policy prevented the attempted inline script execution.

This confirmed that the application had an additional browser-side security control.

### 5. Investigate Form Handling

I examined how the existing form handled its submission destination and HTTP method.

The important security observation was that form behavior could be influenced through injected markup.

The lab demonstrated why CSP should be combined with secure HTML output handling and restrictive form policies.

### 6. Understand the CSRF Token Exposure Risk

The form's hidden CSRF token was important to the email-change operation.

The lab demonstrated how a form hijacking technique could expose sensitive form data through an attacker-controlled submission destination.

For safety, this write-up does not include the executable token-capture script or victim-targeted attack URL.

### 7. Understand the Impact

If an attacker can manipulate a victim's form and obtain its CSRF token, the attacker may be able to perform an account action in the victim's authenticated session.

In this lab, the demonstrated impact was an unauthorized email-address change.

## Security Impact

- Sensitive form data may be exposed.
- CSRF protections may be undermined if tokens are disclosed.
- Account settings may be changed without the user's intended action.
- A strict CSP alone may not prevent every HTML injection technique.

## Key Learnings

1. CSP is an important additional security layer, not a replacement for output encoding.
2. Client-side validation can be modified or bypassed by users.
3. Hidden form fields should not be treated as secret from the browser.
4. CSRF tokens must be protected against disclosure.
5. Form destinations and methods should be controlled by trusted application code.
6. Dangling markup can create security risks even when inline JavaScript is blocked.

## Recommended Mitigations

- Apply context-aware output encoding to all untrusted input.
- Avoid inserting untrusted data into HTML markup.
- Use a strict CSP with an appropriate `form-action` directive.
- Validate all input on the server.
- Protect CSRF tokens and avoid exposing them to untrusted destinations.
- Use secure form construction and trusted submission destinations.
- Test CSP and HTML injection protections together.

## Conclusion

This lab demonstrated that blocking inline JavaScript with a strict CSP does not automatically eliminate all XSS-related risks.

Dangling markup and form hijacking can create a separate attack path involving sensitive form data.

The key lesson is to combine CSP with secure output encoding, strict form policies, and robust CSRF protection.

## Reference

[PortSwigger – Reflected XSS protected by very strict CSP, with dangling markup attack](https://portswigger.net/academy/labs/launch/417f3bdbf234c3c15104e0712f05c5f080950e7ecc18c37b7fdafde0149be0eb)

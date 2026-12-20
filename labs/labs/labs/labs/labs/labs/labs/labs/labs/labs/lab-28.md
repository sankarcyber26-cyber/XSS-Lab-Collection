# Lab 28 – Reflected XSS Protected by CSP, with CSP Bypass

## Lab Information
- **Platform:** PortSwigger Web Security Academy
- **Category:** Cross-Site Scripting (XSS) – Content Security Policy
- **Difficulty:** Expert
- **Status:** Solved
- **Main Concepts:** Reflected XSS, CSP, CSP Directive Injection, `script-src-elem`, `report-uri`

## Objective

Perform a reflected XSS attack that bypasses the Content Security Policy (CSP) and executes JavaScript in the browser.

## Vulnerability Overview

The application contains a reflected XSS vulnerability. However, its Content Security Policy blocks the execution of injected JavaScript.

During analysis, I identified that the CSP configuration included a `report-uri` directive containing a user-controllable `token` parameter.

This created an opportunity to influence the CSP policy itself.

## Lab Analysis

### 1. Identify Reflected XSS

I submitted a harmless XSS test input through the search functionality.

The input was reflected in the response, but the browser did not execute the injected JavaScript.

### 2. Inspect the CSP Header

Using Burp Suite Proxy, I inspected the HTTP response headers.

I identified the `Content-Security-Policy` header and examined its directives.

The `report-uri` directive contained a parameter named `token`.

### 3. Identify the CSP Configuration Weakness

The application allowed user-controlled input to influence part of the CSP configuration.

This was the important weakness: untrusted input was being incorporated into a security policy.

### 4. Understand the CSP Directive

The lab demonstrated the role of the `script-src-elem` directive.

This directive controls the sources from which JavaScript elements, such as script tags, can load or execute code.

CSP directives have different scopes and precedence rules. A more specific directive can affect how a browser applies script restrictions.

### 5. Verify the CSP Bypass

The intended lab solution manipulated the CSP configuration through the token parameter and demonstrated that the browser could execute the reflected JavaScript.

The lab's intended solution works in Chrome.

For safety, this public write-up describes the policy weakness without reproducing the complete CSP-bypass URL.

## Security Impact

- An attacker may weaken the application's CSP.
- Reflected XSS may become exploitable despite an existing CSP.
- JavaScript execution may occur in the application's origin.
- Users may be exposed to malicious browser-side actions.

## Key Learnings

1. CSP is an additional security layer, not a replacement for proper output encoding.
2. Security headers must never be constructed using untrusted input.
3. `report-uri` and other CSP-related configuration values must be handled carefully.
4. `script-src-elem` specifically controls script elements.
5. CSP directive precedence and browser behavior are important during security testing.
6. Browser differences can affect CSP bypass techniques.

## Recommended Mitigations

- Never construct CSP directives from untrusted user input.
- Generate security headers using trusted server-side configuration.
- Apply context-aware output encoding.
- Use a strict CSP with carefully selected directives.
- Prefer nonces or hashes for authorized inline scripts.
- Review CSP headers using browser DevTools and security testing tools.
- Test CSP behavior across supported browsers.

## Conclusion

This lab demonstrated how a reflected XSS vulnerability can become exploitable when an application allows user-controlled input to influence its Content Security Policy.

The main lesson is that CSP itself must be securely generated and configured. A weak CSP implementation can undermine the protection it is intended to provide.

## Reference

[PortSwigger – Reflected XSS protected by CSP, with CSP bypass](https://portswigger.net/academy/labs/launch/81ee8accf0de217426c4c6c3b260eece41c471f80271541fc170ba4a66492339)

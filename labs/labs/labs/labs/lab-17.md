# Lab 17: Reflected XSS into a JavaScript String with Single Quote and Backslash Escaped

**Difficulty:** Practitioner  
**Status:** Solved  
**Category:** Reflected XSS / JavaScript String Context

## Lab Description

This lab contains a reflected XSS vulnerability in the search query tracking functionality.

The application reflects user-controlled input inside a JavaScript string. Single quotes and backslashes are escaped, but the input is still vulnerable because it is placed inside a script block.

## Objective

Break out of the JavaScript string and execute the `alert()` function.

## Steps Performed

1. Submitted a random alphanumeric string in the search box.
2. Intercepted the search request using Burp Suite Proxy.
3. Sent the request to Burp Repeater.
4. Observed that the search input was reflected inside a JavaScript string.
5. Tested a single quote and confirmed that it was escaped with a backslash.
6. Identified that the input was still inside an HTML script block.
7. Used the lab-provided script-context breakout technique.
8. Copied the resulting URL and opened it in the browser.
9. Verified that the JavaScript alert executed and the lab was solved.

## Payload Used

```html
</script><script>alert(1)</script>
```

## Vulnerability Analysis

The application escapes single quotes and backslashes but does not safely handle the HTML script context.

The HTML parser recognizes a closing `</script>` tag even when it appears within JavaScript string content. This allows an attacker to terminate the existing script block and introduce another script element.

## Impact

An attacker may be able to execute arbitrary JavaScript in a victim's browser under the vulnerable application's origin.

## Remediation

- Avoid inserting untrusted data directly into script blocks.
- Use context-aware output encoding.
- Prefer external JavaScript files and safe data handling.
- Serialize data safely instead of concatenating it into JavaScript source.
- Apply a restrictive Content Security Policy (CSP).

## Tools Used

- Burp Suite Proxy
- Burp Suite Repeater
- Web Browser
- PortSwigger Web Security Academy

## Learning Outcome

Learned the difference between JavaScript string escaping and HTML script-context protection. Also understood why escaping quotes alone does not prevent reflected XSS inside a script block.

## Reference

[PortSwigger Web Security Academy – Lab](https://portswigger.net/academy/labs/launch/d926f2eb65b5882b27710e31d931b82bff5eccf019671ce0d921d6d23fd97442?referrer=%2fweb-security%2fcross-site-scripting%2fcontexts%2flab-javascript-string-single-quote-backslash-escaped)

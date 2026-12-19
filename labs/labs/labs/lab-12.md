# Lab 12: Reflected DOM XSS

**Difficulty:** Practitioner  
**Status:** Solved  
**Category:** Reflected DOM-Based Cross-Site Scripting (XSS)

## Lab Description

This lab demonstrates a reflected DOM vulnerability.

The server processes data from a request and reflects it in the response. A JavaScript script on the page then processes this reflected data unsafely and writes it to a dangerous sink.

## Objective

Create an injection that calls the `alert()` function.

## Steps Performed

1. Enabled Intercept in Burp Suite Proxy.
2. Used the lab search bar to submit a random test string.
3. Forwarded the intercepted request.
4. Observed that the search string was reflected in a JSON response named `search-results`.
5. Opened `searchResults.js` from the Burp Suite Site Map.
6. Identified that the JSON response was processed using an `eval()` function.
7. Tested how special characters were handled and identified an issue with backslash escaping.
8. Used the lab-provided test input to demonstrate the reflected DOM XSS vulnerability.
9. Verified that the `alert()` function executed and the lab was solved.

## Vulnerability Analysis

The vulnerability occurs because data reflected by the server is processed unsafely by client-side JavaScript.

The application uses `eval()` to process a JSON response. Incorrect handling of backslashes and quotation marks allows user-controlled input to alter the JavaScript expression.

Using `eval()` with untrusted data can turn a data-processing operation into JavaScript execution.

## Impact

An attacker may be able to execute JavaScript in a victim's browser under the vulnerable application's origin.

## Remediation

- Avoid using `eval()` to process JSON or user-controlled data.
- Use `JSON.parse()` for JSON responses.
- Apply correct JSON and JavaScript escaping.
- Treat all reflected user input as untrusted.
- Use safe DOM APIs when displaying user-controlled content.

## Tools Used

- Burp Suite Proxy
- Burp Suite Site Map
- Burp Suite HTTP History
- Web Browser

## Learning Outcome

Learned how reflected server-side data can become a DOM-based XSS vulnerability when client-side JavaScript processes it unsafely. Also learned why `eval()` and incorrect character escaping are dangerous.

## Reference

[PortSwigger Web Security Academy – Reflected DOM XSS Lab](https://portswigger.net/academy/labs/launch/954173de38d3d0f6588c4a98d6400a1335a3ef78d9a8ce701a6609fb87941e96?referrer=%2fweb-security%2fcross-site-scripting%2fdom-based%2flab-dom-xss-reflected)

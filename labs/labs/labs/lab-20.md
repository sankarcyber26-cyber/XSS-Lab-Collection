# Lab 20 – Reflected XSS into a Template Literal with HTML-Encoded Characters and Escaped Backticks

## Lab Information
- **Platform:** PortSwigger Web Security Academy
- **Category:** Cross-Site Scripting (XSS)
- **Difficulty:** Practitioner
- **Lab Status:** Solved
- **Vulnerability Type:** Reflected XSS
- **Injection Context:** JavaScript Template Literal

## Objective
Perform a Cross-Site Scripting attack that executes the JavaScript `alert()` function inside a template literal.

## Vulnerability Explanation
The search functionality reflects user input inside a JavaScript template string.

The application applies the following protections:
- Angle brackets are HTML-encoded.
- Single and double quotes are HTML-encoded.
- Backslashes and backticks are escaped.

However, the application does not safely handle JavaScript template literal expressions.

JavaScript template literals support expressions inside `${...}`. Improper handling of user input in this context can lead to XSS.

## Steps to Solve

1. Enter a random alphanumeric string in the search box.
2. Intercept the search request using Burp Suite.
3. Send the request to Burp Repeater.
4. Inspect the response and observe that the search input is reflected inside a JavaScript template literal.
5. Modify the search input using the lab's demonstrated template expression.
6. Send the modified request.
7. Copy the resulting URL and open it in the browser.
8. Verify that the JavaScript alert executes.

## Key Payload

```javascript
${alert(1)}
```

## Root Cause
The application reflects user-controlled input inside a JavaScript template literal without safely preventing expression evaluation.

## Learning Outcomes
- Understood JavaScript template literals.
- Learned how `${...}` expressions work.
- Identified reflected input inside JavaScript code.
- Practiced request analysis using Burp Suite Repeater.
- Understood why context-specific output encoding is important.

## Tools Used
- Burp Suite
- Browser Developer Tools
- PortSwigger Web Security Academy

## Lab Link
[Open PortSwigger Lab](https://portswigger.net/academy/labs/launch/0a88d8a0c7685665c8baff00182659bf0a53f478d01725b703663bc726d81776?referrer=%2fweb-security%2fcross-site-scripting%2fcontexts%2flab-javascript-template-literal-angle-brackets-single-double-quotes-backslash-backticks-escaped)

## Conclusion
Successfully completed the Practitioner-level Reflected XSS lab and learned how unsafe input handling inside JavaScript template literals can allow expression injection.

# Lab 18 – Reflected XSS into a JavaScript string with angle brackets and double quotes HTML-encoded and single quotes escaped

## Lab Information
- **Platform:** PortSwigger Web Security Academy
- **Category:** Cross-Site Scripting (XSS)
- **Difficulty:** Practitioner
- **Lab Status:** Solved
- **Vulnerability Type:** Reflected XSS
- **Context:** JavaScript String

## Objective
Perform a Cross-Site Scripting attack that breaks out of a JavaScript string and executes the `alert()` function.

## Vulnerability Explanation
The search query is reflected inside a JavaScript string.

The application applies these protections:
- Angle brackets are HTML-encoded.
- Double quotes are HTML-encoded.
- Single quotes are escaped.
- Backslashes are not properly escaped.

This creates an opportunity to break out of the JavaScript string by taking advantage of incorrect escaping.

## Steps to Solve

1. Enter a random alphanumeric string in the search box.
2. Intercept the search request using Burp Suite.
3. Send the request to Burp Repeater.
4. Observe how the search input is reflected inside a JavaScript string.
5. Test a single quote and observe that it is escaped.
6. Test a backslash and observe that it is not properly escaped.
7. Use the lab's demonstrated input to break out of the JavaScript string and trigger an alert.
8. Copy the resulting URL and open it in the browser to verify the alert.

## Key Payload

```javascript
\'-alert(1)//
```

## Root Cause
The application escapes single quotes but does not correctly escape backslashes.

This inconsistent escaping can allow an attacker to bypass the intended JavaScript string protection.

## Learning Outcomes
- Understood JavaScript string context.
- Learned the difference between HTML encoding and JavaScript escaping.
- Understood why backslash escaping is important.
- Practiced reflected XSS testing using Burp Suite Repeater.
- Learned how inconsistent output encoding can cause XSS.

## Tools Used
- Burp Suite
- Browser Developer Tools
- PortSwigger Web Security Academy

## Lab Link
[Open PortSwigger Lab](https://portswigger.net/academy/labs/launch/1bf4b9250fa4c31d4444f2adf45736c70dd7e5515f1e35a50f3e5d1f74969d63?referrer=%2fweb-security%2fcross-site-scripting%2fcontexts%2flab-javascript-string-angle-brackets-double-quotes-encoded-single-quotes-escaped)

## Conclusion
Successfully completed the Practitioner-level reflected XSS lab and understood how improper backslash escaping can lead to JavaScript string breakout.

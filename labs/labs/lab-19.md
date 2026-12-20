# Lab 19 – Stored XSS into onclick Event with Angle Brackets and Double Quotes HTML-Encoded and Single Quotes and Backslash Escaped

## Lab Information
- **Platform:** PortSwigger Web Security Academy
- **Category:** Cross-Site Scripting (XSS)
- **Difficulty:** Practitioner
- **Lab Status:** Solved
- **Vulnerability Type:** Stored XSS
- **Injection Context:** onclick Event Handler

## Objective
Submit a comment that triggers the JavaScript `alert()` function when the comment author's name is clicked.

## Vulnerability Explanation
The application contains a stored XSS vulnerability in its comment functionality.

The website input is reflected inside an HTML `onclick` event handler attribute.

The application applies several encoding protections:
- Angle brackets are HTML-encoded.
- Double quotes are HTML-encoded.
- Single quotes and backslashes are escaped.

However, the JavaScript event-handler context is not handled safely, allowing an attacker to break out of the intended JavaScript expression.

## Steps to Solve

1. Open the blog post and submit a comment with a random alphanumeric string in the Website field.
2. Intercept the comment submission request using Burp Suite.
3. Send the request to Burp Repeater.
4. Make another browser request to view the blog post.
5. Intercept that request and send it to a second Repeater tab.
6. Inspect the response and locate the reflected Website value inside the `onclick` event handler.
7. Repeat the comment submission with the lab's demonstrated input to inject JavaScript that calls `alert()`.
8. Open the resulting blog post and click the comment author's name to verify the alert.

## Key Concept
**Stored XSS in an event handler**

An event handler such as `onclick` executes JavaScript when a user interacts with an HTML element.

Unsafe insertion of user-controlled data into an event handler can result in JavaScript execution.

## Root Cause
The application does not correctly handle user-controlled input in the JavaScript event-handler context.

HTML encoding alone is not sufficient to make dynamically constructed JavaScript safe.

## Learning Outcomes
- Understood Stored XSS.
- Learned how HTML event handlers work.
- Identified reflected user input inside an `onclick` attribute.
- Practiced request and response inspection using Burp Suite.
- Understood context-specific output encoding.

## Tools Used
- Burp Suite
- Browser Developer Tools
- PortSwigger Web Security Academy

## Lab Link
[Open PortSwigger Lab](https://portswigger.net/academy/labs/launch/53ddf9ef1abeee631133a34645f234b5a0115eb9e739c4cebbe2a4668735893b?referrer=%2fweb-security%2fcross-site-scripting%2fcontexts%2flab-onclick-event-angle-brackets-double-quotes-html-encoded-single-quotes-backslash-escaped)

## Conclusion
Successfully completed the Practitioner-level Stored XSS lab and learned how unsafe user input inside JavaScript event-handler attributes can lead to XSS.

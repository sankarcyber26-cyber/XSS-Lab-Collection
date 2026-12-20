# Lab 26 – Reflected XSS in a JavaScript URL with Some Characters Blocked

## Lab Information
- **Platform:** PortSwigger Web Security Academy
- **Category:** Cross-Site Scripting (XSS)
- **Difficulty:** Expert
- **Lab Status:** Solved
- **Vulnerability Type:** Reflected XSS
- **Injection Context:** JavaScript URL

## Objective
Perform a Reflected XSS attack that calls the JavaScript `alert()` function with the string `1337` included in the alert message.

## Vulnerability Explanation

The application reflects user-controlled input inside a JavaScript URL.

However, the application blocks certain characters in an attempt to prevent XSS.

The challenge is to understand how JavaScript syntax and exception handling can be used when ordinary characters and expressions are restricted.

## Steps to Solve

1. Open the PortSwigger lab.
2. Inspect the blog post and its JavaScript URL functionality.
3. Identify how user-controlled input is reflected.
4. Analyze which characters are blocked by the application.
5. Study JavaScript exception handling and arrow functions.
6. Understand how the `throw` statement and `onerror` handler interact.
7. Test the lab's demonstrated URL in the authorized lab environment.
8. Click **Back to blog** at the bottom of the page.
9. Verify that the alert displays a message containing `1337`.

## Technical Concepts

### 1. JavaScript URL
A JavaScript URL can execute JavaScript when the browser navigates to it.

Unsafe handling of user-controlled values in this context can create XSS vulnerabilities.

### 2. Character Filtering
Some applications block selected characters to prevent injection.

However, blocking individual characters is not a reliable substitute for safe output handling.

### 3. Exception Handling
JavaScript provides mechanisms such as `throw` and `onerror` for handling exceptions.

Unsafe combinations can create unexpected execution paths.

### 4. Arrow Functions
Arrow functions support block bodies, which can contain JavaScript statements.

### 5. String Conversion
JavaScript can convert objects into strings, invoking their conversion behavior.

## Attack Analysis

The lab demonstrates a combination of JavaScript features:

1. Working around character restrictions.
2. Using a JavaScript arrow function.
3. Understanding the `throw` statement.
4. Assigning an error handler.
5. Triggering string conversion.
6. Executing the harmless alert demonstration after user interaction.

The alert is triggered when the user clicks **Back to blog**.

## Root Cause

The application places untrusted input into a JavaScript URL without safely validating and handling the resulting value.

Character blocking alone does not prevent all possible JavaScript execution paths.

## Prevention and Mitigation

1. Avoid constructing JavaScript URLs from untrusted input.
2. Use safe URL allowlists.
3. Apply context-aware output encoding.
4. Validate URL schemes before using them.
5. Avoid relying on character blacklists.
6. Implement a restrictive Content Security Policy.
7. Sanitize untrusted content before rendering.

## Key Learning Outcomes

- Understood Reflected XSS in JavaScript URLs.
- Learned why character blacklists are insufficient.
- Studied JavaScript exception handling.
- Understood the `throw` statement and `onerror`.
- Learned arrow function behavior.
- Practiced advanced JavaScript analysis.
- Understood interaction-triggered XSS.

## Tools Used
- Browser Developer Tools
- JavaScript
- PortSwigger Web Security Academy

## Lab Link
[Open PortSwigger Lab](https://portswigger.net/academy/labs/launch/c29f5f30a0c79a94f6a847a63911bfbb403f8d60977b3e3b09110d166711a345?referrer=%2fweb-security%2fcross-site-scripting%2fcontexts%2flab-javascript-url-some-characters-blocked)

## Conclusion

Successfully studied an Expert-level Reflected XSS challenge involving JavaScript URLs, character restrictions, exception handling, and user interaction.

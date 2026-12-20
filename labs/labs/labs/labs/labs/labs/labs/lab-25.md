# Lab 25 – Reflected XSS with Event Handlers and href Attributes Blocked

## Lab Information
- **Platform:** PortSwigger Web Security Academy
- **Category:** Cross-Site Scripting (XSS)
- **Difficulty:** Expert
- **Lab Status:** Solved
- **Vulnerability Type:** Reflected XSS
- **Technique:** HTML Tag and Attribute Restrictions

## Objective
Perform a Reflected XSS attack by injecting an HTML vector that triggers the JavaScript `alert()` function when clicked by the simulated lab user.

## Vulnerability Explanation

This lab contains a Reflected XSS vulnerability.

The application:
- Allows certain HTML tags.
- Blocks event-handler attributes.
- Blocks anchor `href` attributes.
- Reflects user-controlled search input into the page.

The challenge is to identify an allowed HTML structure that can still produce the required interaction.

## Steps to Solve

1. Open the PortSwigger lab.
2. Inspect the search functionality.
3. Identify how the search parameter is reflected in the response.
4. Analyze which HTML tags are allowed.
5. Understand that event-handler attributes and anchor `href` attributes are blocked.
6. Investigate how allowed HTML elements can be nested.
7. Construct the lab's required clickable vector.
8. Include the word **Click** in the vector so the simulated user recognizes it.
9. Verify that clicking the vector triggers the expected alert.

## Technical Concepts

### 1. HTML Tag Filtering
Applications sometimes use allowlists to restrict which HTML tags users can submit.

### 2. Attribute Filtering
Blocking event handlers and `href` attributes can reduce certain XSS attack paths, but does not guarantee safety.

### 3. HTML Element Nesting
Nested HTML elements can have different browser parsing and interaction behavior.

### 4. User Interaction
This lab demonstrates that XSS can require a user interaction rather than executing automatically.

## Root Cause

The application reflects untrusted input into an HTML context while relying on incomplete tag and attribute filtering.

Allowing unsafe HTML structures can still create an XSS vulnerability.

## Prevention and Mitigation

1. Apply context-aware output encoding.
2. Avoid inserting untrusted input as raw HTML.
3. Use a trusted HTML sanitization library.
4. Implement a strict HTML tag and attribute allowlist.
5. Validate input on the server side.
6. Use Content Security Policy as an additional security layer.
7. Test browser parsing behavior when implementing HTML sanitization.

## Key Learning Outcomes

- Understood Reflected XSS.
- Learned about HTML tag allowlists.
- Studied event-handler and `href` attribute restrictions.
- Understood nested HTML element behavior.
- Learned about user-interaction-based XSS.
- Practiced analyzing HTML filtering behavior.

## Tools Used
- Browser Developer Tools
- PortSwigger Web Security Academy
- HTML
- JavaScript

## Lab Link
[Open PortSwigger Lab](https://portswigger.net/academy/labs/launch/8d3b6a32167c58218b1807a6070d8d24bd5fd88ac74f6eb74127cd73aae46cb8?referrer=%2fweb-security%2fcross-site-scripting%2fcontexts%2flab-event-handlers-and-href-attributes-blocked)

## Conclusion

Studied an Expert-level Reflected XSS challenge and learned why incomplete HTML tag and attribute filtering can still result in exploitable XSS vulnerabilities.

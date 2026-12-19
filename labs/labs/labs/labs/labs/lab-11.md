# Lab 11: DOM XSS in AngularJS Expression with Angle Brackets and Double Quotes HTML-Encoded

**Difficulty:** Practitioner  
**Status:** Solved  
**Category:** DOM-Based Cross-Site Scripting (AngularJS)

## Lab Description

This lab contains a DOM-based XSS vulnerability in an AngularJS expression within the search functionality.

AngularJS processes HTML elements containing the `ng-app` directive. It can evaluate expressions written inside double curly braces. This behavior can introduce XSS vulnerabilities when untrusted input is included in an AngularJS expression.

## Objective

Execute an AngularJS expression that calls the `alert()` function.

## Steps Performed

1. Entered a random alphanumeric string into the search box.
2. Viewed the page source and observed that the reflected input was enclosed within an AngularJS `ng-app` directive.
3. Identified that AngularJS could evaluate expressions inside double curly braces.
4. Replaced the search input with the lab-provided AngularJS test expression.
5. Clicked the Search button.
6. Verified that the JavaScript alert was triggered and the lab was solved.

## Payload Used

```javascript
{{$on.constructor('alert(1)')()}}
```

## Vulnerability Analysis

The application reflects user-controlled input into an area processed by AngularJS.

Although angle brackets and double quotes are HTML encoded, AngularJS still evaluates expressions inside its interpolation syntax. This can allow an attacker to execute JavaScript through an AngularJS expression.

## Impact

An attacker may be able to execute JavaScript in a user's browser under the vulnerable application's origin.

## Remediation

- Avoid placing untrusted input inside AngularJS expressions.
- Use context-aware output encoding.
- Keep AngularJS templates separate from user-controlled content.
- Avoid dynamically compiling untrusted HTML.
- Use a maintained framework and follow its security recommendations.

## Tools Used

- Web Browser
- Browser Developer Tools
- PortSwigger Web Security Academy

## Learning Outcome

Learned how AngularJS expression evaluation can introduce DOM-based XSS vulnerabilities, even when HTML angle brackets and double quotes are encoded.

## Reference

[PortSwigger Web Security Academy – Lab](https://portswigger.net/academy/labs/launch/7dd0e73fe7cd3372360932722c0dfa1b3d73637170c9107ab1fb90c1ae2b4ae1?referrer=%2fweb-security%2fcross-site-scripting%2fdom-based%2flab-angularjs-expression)

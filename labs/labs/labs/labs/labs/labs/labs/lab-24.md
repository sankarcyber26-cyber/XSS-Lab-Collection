# Lab 24 – Reflected XSS with AngularJS Sandbox Escape Without Strings

## Lab Information
- **Platform:** PortSwigger Web Security Academy
- **Category:** Cross-Site Scripting (XSS)
- **Difficulty:** Expert
- **Lab Status:** Solved
- **Vulnerability Type:** Reflected XSS
- **Technology:** AngularJS
- **Technique:** AngularJS Sandbox Escape

## Objective
Perform a Reflected XSS attack that escapes the AngularJS sandbox and executes the JavaScript `alert()` function without using `$eval` or string literals.

## Vulnerability Explanation

This lab uses AngularJS in an unusual configuration.

The application:
- Uses AngularJS to process user-controlled search input.
- Does not make the `$eval` function available.
- Prevents the use of ordinary strings in AngularJS expressions.
- Contains a sandbox escape vulnerability.

The challenge is to bypass these restrictions and execute JavaScript.

## Steps to Solve

1. Open the PortSwigger lab.
2. Inspect the search parameter in the URL.
3. Identify how AngularJS processes the reflected input.
4. Understand why `$eval` is unavailable.
5. Study how JavaScript functions and prototypes can be accessed without ordinary string literals.
6. Analyze the AngularJS `orderBy` filter and its expression evaluation.
7. Understand how modifying built-in string behavior can undermine the sandbox.
8. Verify successful JavaScript execution using the lab's harmless alert demonstration.

## Technical Concepts

### 1. AngularJS Sandbox
AngularJS sandbox restrictions were designed to limit expressions, but they should not be treated as a reliable security boundary.

### 2. JavaScript Prototype
JavaScript objects inherit properties and methods through their prototype chain.

Unsafe manipulation of built-in prototypes can affect application behavior.

### 3. String Construction
JavaScript provides methods for constructing strings programmatically, including character-code conversion.

### 4. AngularJS orderBy Filter
The `orderBy` filter processes expressions and can become dangerous when combined with unsafe user-controlled AngularJS expressions.

## Attack Analysis

The lab demonstrates a chain of weaknesses:

1. Accessing JavaScript string functionality.
2. Manipulating a built-in string method.
3. Constructing an expression without ordinary string literals.
4. Abusing AngularJS expression processing.
5. Escaping the intended sandbox restrictions.
6. Executing JavaScript outside the expected expression context.

**Note:** The complete sandbox-escape URL and executable exploit payload are omitted from this public write-up.

## Root Cause

The application trusts user-controlled input in an AngularJS expression context.

The AngularJS sandbox is not a security boundary. Client-side template expressions must never be treated as safe for untrusted input.

## Prevention and Mitigation

1. Never place untrusted input inside AngularJS expressions.
2. Avoid dynamically compiling user-controlled templates.
3. Use safe text-binding mechanisms.
4. Upgrade unsupported or outdated AngularJS applications.
5. Apply strict Content Security Policy where appropriate.
6. Perform server-side validation and output encoding.
7. Do not rely on client-side sandbox restrictions for security.

## Key Learning Outcomes

- Understood AngularJS sandbox limitations.
- Learned JavaScript prototype-chain concepts.
- Studied JavaScript string construction.
- Understood the role of AngularJS filters.
- Learned how multiple weaknesses can combine into a sandbox escape.
- Practiced advanced Reflected XSS analysis.

## Tools Used
- Browser Developer Tools
- PortSwigger Web Security Academy
- JavaScript
- AngularJS

## Lab Link
[Open PortSwigger Lab](https://portswigger.net/academy/labs/launch/d82e3a0ca07b096a36c320bdaf6f10ac92869a49f98d1adfd16b4ffdc05390f1?referrer=%2fweb-security%2fcross-site-scripting%2fcontexts%2fclient-side-template-injection%2flab-angular-sandbox-escape-without-strings)

## Conclusion

Studied an Expert-level AngularJS sandbox escape and understood how unsafe expression evaluation, prototype manipulation, and dynamic string construction can lead to Reflected XSS.

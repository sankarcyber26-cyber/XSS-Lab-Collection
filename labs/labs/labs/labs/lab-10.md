# Lab 10: DOM XSS in `document.write` Sink Using `location.search` Inside a Select Element

**Difficulty:** Practitioner  
**Status:** Solved  
**Category:** DOM-Based Cross-Site Scripting (XSS)

## Lab Description

This lab contains a DOM-based XSS vulnerability in the stock checker functionality.

The application reads the `storeId` parameter from `location.search` and passes its value to JavaScript's `document.write()` function. The value is inserted inside a `<select>` element without proper sanitization.

## Objective

Break out of the select element and execute JavaScript using the `alert()` function.

## Steps Performed

1. Opened a product page and inspected the stock checker functionality.
2. Identified that the application extracts the `storeId` parameter from `location.search`.
3. Observed that `document.write()` uses this value to create an option inside the select element.
4. Added a `storeId` query parameter containing a random alphanumeric value.
5. Confirmed that the supplied value appeared as an option in the stock checker dropdown.
6. Inspected the dropdown element and identified the HTML context where the input was inserted.
7. Modified the `storeId` parameter with the lab-provided test payload to break out of the select element.
8. Reloaded the page and verified that the JavaScript alert was triggered.

## Payload Used

```html
"></select><img src=1 onerror=alert(1)>
```

## Vulnerability Analysis

The application uses a dangerous DOM sink: `document.write()`.

User-controlled data from `location.search` is written directly into the page inside a select element. Because the input is not safely handled for its HTML context, an attacker can break out of the existing element and inject HTML containing executable JavaScript.

## Impact

A successful DOM-based XSS attack may allow an attacker to execute JavaScript in a user's browser under the vulnerable application's origin.

## Remediation

- Avoid using `document.write()` with untrusted input.
- Use safe DOM methods such as `document.createElement()` and `textContent`.
- Validate and safely handle URL parameters.
- Apply context-aware output encoding.
- Never assume URL parameters are trustworthy.

## Tools Used

- Web Browser
- Browser Developer Tools
- PortSwigger Web Security Academy

## Learning Outcome

Learned how `location.search` can act as a controllable source, how `document.write()` can become a dangerous DOM sink, and why context-aware handling is necessary when inserting data inside HTML elements.

## Reference

[PortSwigger Web Security Academy – Lab](https://portswigger.net/academy/labs/launch/20f0960254c2299d1e38d95c6131eed58e897552311335c61ea0c8d324d7ca71?referrer=%2fweb-security%2fcross-site-scripting%2fdom-based%2flab-document-write-sink-inside-select-element)

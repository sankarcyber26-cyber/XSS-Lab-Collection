# Lab 07 – Reflected XSS into attribute with angle brackets HTML-encoded

**Platform:** PortSwigger Web Security Academy  
**Difficulty:** Apprentice  
**Vulnerability:** Reflected Cross-Site Scripting (XSS)  
**Context:** HTML Attribute  
**Status:** Solved

---

## Lab Description

This lab contains a reflected cross-site scripting vulnerability in the search blog functionality.

Although angle brackets are HTML-encoded, user input is reflected inside a quoted HTML attribute.

The objective is to inject an event handler that calls the `alert` function.

## Solution

### Step 1 – Open the Lab

[Access Lab – Reflected XSS into attribute with angle brackets HTML-encoded](https://portswigger.net/academy/labs/launch/8db2d4d5d579849ca64098e4415c35888c0af17e8f9b0849462456d7b14b8087?referrer=%2fweb-security%2fcross-site-scripting%2fcontexts%2flab-attribute-angle-brackets-html-encoded)

### Step 2 – Intercept the Search Request

Enter a random alphanumeric string in the search box.

Use Burp Suite to intercept the request and send it to Repeater.

### Step 3 – Analyze the Reflection

Observe that the input is reflected inside a quoted HTML attribute.

### Step 4 – Understand the Attribute Injection

The lab demonstrates how an unsafe quoted attribute can allow event-handler injection even when angle brackets are HTML-encoded.

The provided lab solution uses an event-handler payload to trigger `alert(1)`.

### Step 5 – Verify

Open the resulting lab URL in the browser and move the mouse over the injected element to verify the alert.

## Result

**Lab Status: Solved**

## Key Learning

- Reflected Cross-Site Scripting
- HTML attribute context
- HTML encoding limitations
- Attribute breakout
- Event-handler injection
- Burp Suite Repeater testing

## Security Recommendation

Always apply context-aware output encoding. Properly quote HTML attributes and avoid inserting untrusted input into executable event-handler attributes.

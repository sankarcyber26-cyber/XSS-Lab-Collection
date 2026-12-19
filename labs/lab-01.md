# Lab 01 – Reflected XSS into HTML context with nothing encoded

**Platform:** PortSwigger Web Security Academy  
**Difficulty:** Apprentice  
**Vulnerability:** Reflected Cross-Site Scripting (XSS)  
**Status:** Solved

---

## Lab Description

This lab contains a simple reflected cross-site scripting vulnerability in the search functionality.

The objective is to perform a cross-site scripting attack that calls the `alert` function.

## Solution

### Step 1 – Open the Lab

Open the PortSwigger lab using the link below.

[Access Lab – Reflected XSS into HTML context with nothing encoded](https://portswigger.net/academy/labs/launch/9e3414ee887ebaed9f7ed25b58dd639959bb28a3b926f53c831c1d86e03d8813?referrer=%2fweb-security%2fcross-site-scripting%2freflected%2flab-html-context-nothing-encoded)

### Step 2 – Enter the XSS Payload

Copy and paste this payload into the search box:

```html
<script>alert(1)</script>
```

### Step 3 – Click Search

Click the **Search** button.

The JavaScript alert function executes, demonstrating the reflected XSS vulnerability.

## Result

**Lab Status: Solved**

## Key Learning

- Reflected Cross-Site Scripting (XSS)
- HTML context injection
- JavaScript execution through reflected user input

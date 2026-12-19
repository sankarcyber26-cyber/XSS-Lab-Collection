# Lab 08 – Stored XSS into anchor `href` attribute with double quotes HTML-encoded

**Platform:** PortSwigger Web Security Academy  
**Difficulty:** Apprentice  
**Vulnerability:** Stored Cross-Site Scripting (XSS)  
**Context:** Anchor `href` Attribute  
**Status:** Solved

---

## Lab Description

This lab contains a stored cross-site scripting vulnerability in the comment functionality.

The objective is to submit a comment that calls the `alert` function when the comment author's name is clicked.

## Solution

### Step 1 – Open the Lab

[Access Lab – Stored XSS into anchor href attribute](https://portswigger.net/academy/labs/launch/837b80f7b6cb679ddb307a046af6df7c851399e3337726434ac2681cba79f639?referrer=%2fweb-security%2fcross-site-scripting%2fcontexts%2flab-href-attribute-double-quotes-html-encoded)

### Step 2 – Submit a Test Comment

Post a comment with a random alphanumeric string in the **Website** input.

Use Burp Suite to intercept the request and send it to Repeater.

### Step 3 – Analyze the Reflected Attribute

Make another request in the browser to view the post. Intercept it and send it to a second Repeater tab.

Observe that the website value is reflected inside an anchor `href` attribute.

### Step 4 – Understand the JavaScript URL

The lab demonstrates how an unsafe URL scheme inside an anchor `href` can result in JavaScript execution.

### Step 5 – Verify the Result

In the authorized lab, follow the supplied solution to verify that clicking the comment author's name triggers the required alert.

## Result

**Lab Status: Solved**

## Key Learning

- Stored Cross-Site Scripting
- Anchor `href` attribute injection
- HTML attribute encoding limitations
- JavaScript URL schemes
- Burp Suite request analysis

## Security Recommendation

Validate URL schemes using an allowlist such as `https` and `http`. Never trust user-controlled URLs inserted into anchor attributes.

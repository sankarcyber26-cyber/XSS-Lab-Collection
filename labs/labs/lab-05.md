# Lab 05 – DOM XSS in jQuery anchor `href` attribute sink using `location.search` source

**Platform:** PortSwigger Web Security Academy  
**Difficulty:** Apprentice  
**Vulnerability:** DOM-Based Cross-Site Scripting (XSS)  
**Source:** `location.search`  
**Sink:** jQuery `href` attribute  
**Status:** Solved

---

## Lab Description

This lab contains a DOM-based cross-site scripting vulnerability in the Submit feedback page.

The application uses jQuery's `$` selector function to find an anchor element and changes its `href` attribute using data from `location.search`.

The objective is to make the Back link trigger a JavaScript alert displaying `document.cookie` in this authorized lab.

## Solution

### Step 1 – Open the Lab

[Access Lab – DOM XSS in jQuery anchor href attribute sink](https://portswigger.net/academy/labs/launch/fde8784b9c158cac28b9d1a29d6331d2a28cf38742e1c59454be9a1fe37cff54?referrer=%2fweb-security%2fcross-site-scripting%2fdom-based%2flab-jquery-href-attribute-sink)

### Step 2 – Open Submit Feedback

Navigate to the **Submit feedback** page.

### Step 3 – Inspect the Return Path

Change the `returnPath` query parameter to `/` followed by a random alphanumeric string.

Right-click the Back link and select **Inspect**.

Observe that the supplied value appears inside the anchor's `href` attribute.

### Step 4 – Understand the JavaScript URL Context

The lab demonstrates how an untrusted value can become a JavaScript URL when assigned to an anchor's `href` attribute.

### Step 5 – Verify the Lab

In the authorized lab, use the provided solution to make the Back link trigger the required alert, then click the Back link.

## Result

**Lab Status: Solved**

## Key Learning

- DOM-Based Cross-Site Scripting
- jQuery selector and attribute manipulation
- `location.search` as an untrusted source
- Anchor `href` attribute as a security-sensitive sink
- JavaScript URL schemes

## Security Recommendation

Validate URL values against an allowlist of permitted destinations. Avoid assigning untrusted input directly to `href` attributes.


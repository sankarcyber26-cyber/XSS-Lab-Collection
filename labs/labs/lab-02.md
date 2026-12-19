# Lab 02 – Stored XSS into HTML context with nothing encoded

**Platform:** PortSwigger Web Security Academy  
**Difficulty:** Apprentice  
**Vulnerability:** Stored Cross-Site Scripting (XSS)  
**Status:** Solved

---

## Lab Description

This lab contains a stored cross-site scripting vulnerability in the comment functionality.

The objective is to submit a comment that calls the `alert` function when the blog post is viewed.

## Solution

### Step 1 – Open the Lab

[Access Lab – Stored XSS into HTML context with nothing encoded](https://portswigger.net/academy/labs/launch/09e0bee59e32e92a78e614589793110f95c397459ed0ab96a3dbaf100e3b7cde?referrer=%2fweb-security%2fcross-site-scripting%2fstored%2flab-html-context-nothing-encoded)

### Step 2 – Enter the XSS Payload

Enter the following payload into the comment box:

```html
<script>alert(1)</script>
```

### Step 3 – Fill in Comment Details

Enter a name, email address, and website in the respective fields.

### Step 4 – Submit the Comment

Click the **Post comment** button.

### Step 5 – Verify the Result

Go back to the blog post and verify that the JavaScript alert executes when the stored comment is displayed.

## Result

**Lab Status: Solved**

## Key Learning

- Stored Cross-Site Scripting (XSS)
- HTML context injection
- Persistent execution of injected JavaScript
- User-generated content security

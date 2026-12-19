# Lab 04 – DOM XSS in `innerHTML` sink using source `location.search`

**Platform:** PortSwigger Web Security Academy  
**Difficulty:** Apprentice  
**Vulnerability:** DOM-Based Cross-Site Scripting (XSS)  
**Source:** `location.search`  
**Sink:** `innerHTML`  
**Status:** Solved

---

## Lab Description

This lab contains a DOM-based cross-site scripting vulnerability in the search blog functionality.

The application uses an `innerHTML` assignment to change the HTML contents of a `div` element using data from `location.search`.

The objective is to perform an XSS attack that calls the `alert` function.

## Solution

### Step 1 – Open the Lab

[Access Lab – DOM XSS in innerHTML sink](https://portswigger.net/academy/labs/launch/643e053e185d7855c6c7ea780bb082fa545fdd40e72aabc79f1742eb2ad07914?referrer=%2fweb-security%2fcross-site-scripting%2fdom-based%2flab-innerhtml-sink)

### Step 2 – Enter the XSS Payload

Enter the following payload into the search box:

```html
<img src=1 onerror=alert(1)>
```

### Step 3 – Click Search

Click the **Search** button.

### Step 4 – Observe the Result

The `src` attribute contains an invalid value, causing an error when the browser attempts to load the image.

The `onerror` event handler executes and calls the `alert()` function.

## Result

**Lab Status: Solved**

## Key Learning

- DOM-Based Cross-Site Scripting
- `location.search` as an untrusted source
- `innerHTML` as a dangerous sink
- HTML injection through image elements
- JavaScript event handlers such as `onerror`

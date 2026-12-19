# Lab 03 – DOM XSS in `document.write` sink using source `location.search`

**Platform:** PortSwigger Web Security Academy  
**Difficulty:** Apprentice  
**Vulnerability:** DOM-Based Cross-Site Scripting (XSS)  
**Source:** `location.search`  
**Sink:** `document.write()`  
**Status:** Solved

---

## Lab Description

This lab contains a DOM-based cross-site scripting vulnerability in the search query tracking functionality.

The application uses JavaScript `document.write()` to write data into the page. The data comes from `location.search`, which can be controlled through the website URL.

The objective is to perform an XSS attack that calls the `alert` function.

## Solution

### Step 1 – Open the Lab

[Access Lab – DOM XSS in document.write sink](https://portswigger.net/academy/labs/launch/6127df9244c9acedc241085d647719a0d9975c5af692444a9c913566fd2fd88b?referrer=%2fweb-security%2fcross-site-scripting%2fdom-based%2flab-document-write-sink)

### Step 2 – Test the Search Functionality

Enter a random alphanumeric string into the search box.

### Step 3 – Inspect the Element

Right-click the page and select **Inspect**.

Observe that the random search string has been inserted into an `img src` attribute.

### Step 4 – Test the XSS Context

The lab solution uses this payload in the search box:

```html
"><svg onload=alert(1)>
```

This demonstrates how the input can break out of the HTML attribute context and trigger JavaScript execution.

## Result

**Lab Status: Solved**

## Key Learning

- DOM-Based Cross-Site Scripting
- Understanding sources and sinks
- `location.search` as an untrusted source
- `document.write()` as a dangerous sink
- HTML attribute context analysis

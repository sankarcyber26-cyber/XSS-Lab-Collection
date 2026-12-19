# Lab 06 – DOM XSS in jQuery selector sink using a hashchange event

**Platform:** PortSwigger Web Security Academy  
**Difficulty:** Apprentice  
**Vulnerability:** DOM-Based Cross-Site Scripting (XSS)  
**Source:** `location.hash`  
**Sink:** jQuery `$()` selector  
**Event:** `hashchange`  
**Status:** Solved

---

## Lab Description

This lab contains a DOM-based cross-site scripting vulnerability on the home page.

The application uses jQuery's `$()` selector function to automatically scroll to a post. The post title is supplied through the `location.hash` property.

The objective is to deliver an exploit in the authorized lab environment that calls the browser's `print()` function.

## Solution

### Step 1 – Inspect the Vulnerable Code

Use Burp Suite or browser DevTools to inspect the home page and identify how the URL fragment is used by the jQuery selector.

### Step 2 – Open the Exploit Server

Use the link provided in the lab banner to open the PortSwigger exploit server.

### Step 3 – Understand the Exploit

The lab demonstrates how an attacker-controlled URL fragment can reach a jQuery selector and trigger unsafe HTML processing during a hash-change event.

### Step 4 – Test the Exploit

Store the lab exploit and use **View exploit** to verify that the browser's `print()` function is called.

### Step 5 – Deliver the Lab Test

Use **Deliver to victim** in the authorized PortSwigger lab environment to complete the exercise.

## Result

**Lab Status: Solved**

## Key Learning

- DOM-Based Cross-Site Scripting
- jQuery `$()` selector behavior
- `location.hash` as an untrusted source
- `hashchange` event handling
- Unsafe HTML processing

## Security Recommendation

Avoid passing untrusted URL fragments into jQuery selectors. Use safe DOM APIs and validate or encode user-controlled values according to their intended context.

# 🛡️ Information Exposure Through Error Message (Stack Trace)

This repository contains a Proof of Concept (PoC) for an Information Exposure vulnerability found in OWASP Juice Shop. The application is running in debug mode and leaks sensitive server information through HTTP error responses.

## 🎯 Vulnerability Details

*   **Target Application:** OWASP Juice Shop
*   **Vulnerable Endpoint:** `GET /api/Users/%`
*   **Vulnerability Type:** Information Exposure Through an Error Message (Stack Trace)
*   **Severity:** 🟡 Medium
*   **CWE:** [CWE-209](https://cwe.mitre.org/data/definitions/209.html)
*   **OWASP Top 10:** A02:2025 – Security Misconfiguration / A10:2025 – Mishandling of Exceptional Conditions

## 📝 Description

When sending a malformed request containing a URI control character (`%`) to the API endpoint, the Express.js router fails to decode the parameter. Instead of returning a safe, generic error message, the server responds with a `400 Bad Request` and a full **Stack Trace** in the HTTP response body.

## 🚨 Exposed Information

The Stack Trace reveals critical internal details:
1.  **Framework Version:** `Express ^4.22.1` (allows attackers to look up specific CVEs).
2.  **Absolute File Paths:** `/home/chompos/Desktop/juice-shop/node_modules/...` (exposes the server's directory structure and username).

## 🚀 Proof of Concept (PoC)

**Request:**
```http
GET /api/Users/% HTTP/1.1
Host: localhost:3000

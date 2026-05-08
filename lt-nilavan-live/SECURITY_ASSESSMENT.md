# Security Vulnerability Assessment

This report provides a detailed security review of the application source code, structured according to the OWASP Top 10 2021 standards.

---

## 1. HTML Injection / Cross-Site Scripting (XSS)
*   **Vulnerability Name**: Unsanitized HTML Email Injection
*   **OWASP Category**: [A03:2021-Injection](https://owasp.org/Top10/A03_2021-Injection/)
*   **Affected File & Line Number**: [app/api/sendgrid/route.ts](file:///c:/Users/sivabalasankar.a/Downloads/lt-nilavan-live/lt-nilavan-live/app/api/sendgrid/route.ts) (Lines 29-47)
*   **Severity**: High
*   **Description**: The application takes user input from the contact form (`name`, `email`, `phone`, `message`) and directly embeds it into an HTML template for an email sent via SendGrid. There is no escaping or sanitization of these strings.
*   **Business Impact**: An attacker can send malicious scripts or HTML to the recipient. If the recipient views the email in a vulnerable mail client, the script could execute, potentially stealing session information or redirecting the user to a phishing site.
*   **Proof of Concept**:
    ```bash
    curl -X POST http://localhost:3000/api/sendgrid \
    -H "Content-Type: application/json" \
    -d '{
      "name": "<img src=x onerror=alert(\"XSS\")>",
      "email": "attacker@example.com",
      "phone": "123",
      "message": "<a href=\"https://malicious-site.com\">Click here for your prize!</a>"
    }'
    ```
*   **Recommended Fix**: Escape HTML characters before injecting them into the template or use plain-text emails.
    ```typescript
    const escapeHTML = (str: string) => str.replace(/[&<>"']/g, 
      tag => ({
        '&': '&amp;',
        '<': '&lt;',
        '>': '&gt;',
        '"': '&quot;',
        "'": '&#39;'
      }[tag] || tag)
    );

    // Usage:
    // <strong>Name:</strong> ${escapeHTML(name)}
    ```

---

## 2. Lack of Rate Limiting
*   **Vulnerability Name**: Unprotected API Endpoint (Email Flooding)
*   **OWASP Category**: [A05:2021-Security Misconfiguration](https://owasp.org/Top10/A05_2021-Security_Misconfiguration/)
*   **Affected File & Line Number**: [app/api/sendgrid/route.ts](file:///c:/Users/sivabalasankar.a/Downloads/lt-nilavan-live/lt-nilavan-live/app/api/sendgrid/route.ts) (Entire file)
*   **Severity**: Medium
*   **Description**: The `/api/sendgrid` endpoint is publicly accessible and lacks any rate limiting or bot detection. An attacker can automate POST requests to this endpoint.
*   **Business Impact**: An attacker can spam the recipient inbox, exhaust the SendGrid API quota, and increase operational costs.
*   **Proof of Concept**:
    ```bash
    for i in {1..50}; do
      curl -X POST http://localhost:3000/api/sendgrid \
      -H "Content-Type: application/json" \
      -d '{"name":"Bot","email":"bot@spam.com","message":"Spam"}'
    done
    ```
*   **Recommended Fix**: Implement rate limiting (e.g., using Upstash or custom middleware) and add a CAPTCHA to the frontend form.

---

## 3. Missing Server-Side Input Validation
*   **Vulnerability Name**: Insecure Data Handling
*   **OWASP Category**: [A03:2021-Injection](https://owasp.org/Top10/A03_2021-Injection/)
*   **Affected File & Line Number**: [app/api/sendgrid/route.ts](file:///c:/Users/sivabalasankar.a/Downloads/lt-nilavan-live/lt-nilavan-live/app/api/sendgrid/route.ts) (Line 6-7)
*   **Severity**: Medium
*   **Description**: The server accepts the JSON body without validating the length or format of fields, relying solely on frontend checks.
*   **Business Impact**: An attacker can send massive payloads to cause memory exhaustion or bypass format requirements.
*   **Proof of Concept**:
    ```bash
    # Sending a massive payload
    curl -X POST http://localhost:3000/api/sendgrid \
    -H "Content-Type: application/json" \
    -d "{\"name\":\"$(printf 'a%.0s' {1..1000000})\",\"email\":\"invalid\",\"message\":\"test\"}"
    ```
*   **Recommended Fix**: Use a validation library like **Zod** to enforce strict schemas on the server side.

---

## 4. Client-Side CSS Injection
*   **Vulnerability Name**: Potential CSS Injection via `dangerouslySetInnerHTML`
*   **OWASP Category**: [A03:2021-Injection](https://owasp.org/Top10/A03_2021-Injection/)
*   **Affected File & Line Number**: [components/ui/chart.tsx](file:///c:/Users/sivabalasankar.a/Downloads/lt-nilavan-live/lt-nilavan-live/components/ui/chart.tsx) (Line 81)
*   **Severity**: Low
*   **Description**: The component injects dynamic styles using `dangerouslySetInnerHTML`. If the variables used are ever user-controlled, it could lead to CSS injection.
*   **Business Impact**: UI manipulation or "defacement" of the chart component for users.
*   **Proof of Concept**: Harder to exploit without direct user-controlled props, but a vulnerability exists if chart configs are loaded from untrusted URLs or params.
*   **Recommended Fix**: Use standard React style objects instead of raw HTML style tags where possible.

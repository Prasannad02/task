# Security Audit Report

This report outlines the security vulnerabilities and recommended improvements found in the project.

## 1. High Risk: HTML Injection / XSS in Email Template
**File**: [route.ts](file:///c:/Users/sivabalasankar.a/Downloads/lt-nilavan-live/lt-nilavan-live/app/api/sendgrid/route.ts)

### Description
The `POST` handler in the SendGrid API route takes user-provided data directly from the request body and injects it into an HTML template:

```typescript
html: `
  ...
  <p style="margin: 0 0 8px 0;"><strong>Name:</strong> ${name}</p>
  <p style="margin: 0 0 8px 0;"><strong>Message:</strong> ${message}</p>
  ...
`,
```

If a user submits a value like `<script>alert('XSS')</script>` in the name or message field, it will be rendered as part of the HTML email. While many modern email clients (like Gmail) block scripts, this remains a significant risk for HTML injection and potential XSS in less secure clients.

### Recommendation
- **Sanitize Input**: Use a library like `dompurify` or `isomorphic-dompurify` to clean the HTML before sending.
- **Escape HTML**: Convert special characters like `<` and `>` to their HTML entities (`&lt;`, `&gt;`).
- **Use Plain Text**: For contact forms, plain text emails are often safer and sufficient.

---

## 2. Medium Risk: Lack of Rate Limiting and Bot Protection
**File**: [route.ts](file:///c:/Users/sivabalasankar.a/Downloads/lt-nilavan-live/lt-nilavan-live/app/api/sendgrid/route.ts)

### Description
The `/api/sendgrid` endpoint is public and has no protection against automated attacks. An attacker could:
- Spam the recipient email address.
- Exhaust your SendGrid API quota/credits.

### Recommendation
- **Rate Limiting**: Implement rate limiting at the API level (e.g., using `upstash/ratelimit` or a custom middleware).
- **CAPTCHA**: Add a CAPTCHA (like Cloudflare Turnstile) to the [contact-section.tsx](file:///c:/Users/sivabalasankar.a/Downloads/lt-nilavan-live/lt-nilavan-live/components/contact-section.tsx).

---

## 3. Medium Risk: Missing Server-Side Validation
**File**: [route.ts](file:///c:/Users/sivabalasankar.a/Downloads/lt-nilavan-live/lt-nilavan-live/app/api/sendgrid/route.ts)

### Description
The server assumes the incoming JSON body is correctly formatted. It doesn't check for:
- Excessively long strings (potential DoS).
- Malformed email addresses.
- Missing required fields (it checks for existence but not format).

### Recommendation
- **Use Zod**: Define a schema for the contact form and validate it before processing.

```typescript
const schema = zod.object({
  name: zod.string().min(1).max(100),
  email: zod.string().email(),
  message: zod.string().min(1).max(5000),
});
```

---

## 4. Low Risk: CSS Injection in Chart Component
**File**: [chart.tsx](file:///c:/Users/sivabalasankar.a/Downloads/lt-nilavan-live/lt-nilavan-live/components/ui/chart.tsx)

### Description
The `ChartStyle` component uses `dangerouslySetInnerHTML` to inject CSS variables into a `<style>` tag.

```typescript
<style
  dangerouslySetInnerHTML={{
    __html: ...
  }}
/>
```

### Recommendation
While usually safe for static configs, ensure that `id` and `colorConfig` keys are sanitized if they are ever derived from user input.

---

## Conclusion
The overall security posture is good for a frontend-heavy project, but the **SendGrid route** requires immediate attention to prevent spam and potential injection attacks.

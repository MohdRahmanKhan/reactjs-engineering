
# Frontend Application Security

## Overview

Frontend security protects users and reduces
application attack surfaces.

Critical security decisions must also be enforced
by trusted backend services.

## Cross-Site Scripting (XSS)

XSS occurs when untrusted content executes as
JavaScript in a user's browser.

Prevention:
- Rely on React's default text escaping.
- Avoid unsafe HTML injection.
- Sanitize untrusted HTML when rendering is necessary.
- Validate untrusted URLs.
- Use an appropriate Content Security Policy.

## Cross-Site Request Forgery (CSRF)

CSRF causes a user's browser to submit unwanted
authenticated requests.

Prevention may include:
- CSRF tokens
- Appropriate SameSite cookie settings
- Origin validation
- Avoiding state-changing GET requests

## Authentication

Authentication verifies user identity.

Common mechanisms:
- Session-based authentication
- Token-based authentication
- OAuth and OpenID Connect

## Token Storage

JavaScript-accessible storage can expose tokens
to successful XSS attacks.

Secure, HttpOnly cookies reduce direct JavaScript
access but require appropriate CSRF protections.

Choose an authentication architecture based on
the application's threat model.

## Authorization

Authorization determines which resources and
operations a user can access.

Frontend role checks improve user experience.

The backend must independently enforce permissions
for every protected operation.

## CORS

Cross-Origin Resource Sharing controls whether
browser JavaScript can access cross-origin responses.

CORS is not an authentication or authorization mechanism.

## Environment Variables

Values included in client-side bundles are not secrets.

Never expose:
- Private API keys
- Database credentials
- Signing secrets
- Internal service credentials

## Dependency Security

- Review dependency updates.
- Monitor known vulnerabilities.
- Remove unused packages.
- Avoid untrusted dependencies.

## Security Checklist

- HTTPS
- Server-side authorization
- Input validation
- Safe output handling
- Secure authentication
- Appropriate security headers
- Dependency monitoring
- Sensitive data protection

## References

- https://cheatsheetseries.owasp.org/
- https://react.dev/reference/react-dom/components/common

[Back to Handbook](../README.md)


# Next.js Rendering Strategies

## Overview

Next.js supports different rendering and caching
strategies for different application requirements.

## Client-Side Rendering (CSR)

UI rendering and data fetching can occur in
the browser.

Advantages:
- Rich interactive experiences
- Client-side state management
- Dynamic user interactions

Considerations:
- Initial JavaScript cost
- Loading states
- Search indexing requirements

## Server-Side Rendering (SSR)

HTML is generated on the server for a request
when request-time rendering is required.

Suitable for:
- Personalized pages
- Request-dependent content
- Frequently changing information

Trade-offs:
- Server processing cost
- Response latency
- Infrastructure requirements

## Static Site Generation (SSG)

Pages are generated ahead of requests where
the content can be statically produced.

Suitable for:
- Documentation
- Marketing pages
- Relatively stable public content

## Incremental Static Regeneration (ISR)

Allows cached static content to be regenerated
according to configured revalidation behavior.

Suitable for:
- Product catalogs
- Content platforms
- Public pages with periodic updates

## React Server Components

Server Components execute on the server and can
access server-side resources.

They reduce the need to send component JavaScript
to the browser.

They cannot use client-only state, effects or
browser APIs.

## Client Components

Client Components support state, effects and
interactive browser behavior.

They can still participate in server-generated
initial HTML and subsequent hydration.

## Hydration

Hydration attaches React behavior to server-generated
HTML in the browser.

Avoid mismatches between server and initial client output.

## Strategy Selection

| Application Requirement | Suitable Approach |
|---|---|
| Documentation | Static rendering |
| Personalized dashboard | Request-time rendering and client interactivity |
| Product catalog | Cached rendering with revalidation |
| Interactive editor | Client Components |
| Secure server data access | Server Components |

## Important Consideration

Rendering and caching behavior depends on the Next.js
version, router and project configuration.

Consult the official documentation for exact defaults.

## References

- https://nextjs.org/docs

[Back to Handbook](../README.md)

# HTTP Security Headers and CSP

## Header names recorded
`Access-Control-Allow-Origin`, `Age`, `Cache-Control`, `Date`, `ETag`, `Server`, `Vary`, `X-Vercel-Cache`, `X-Vercel-Id`.

The inspected response-header view did not show a `Content-Security-Policy` header. This is a single-view observation and does not prove the header is absent on every route or response.

## CSP alerts reported during earlier inspection
- CSP failure to define directive with no fallback.
- CSP wildcard directive.
- CSP script unsafe-eval.
- CSP script unsafe-inline.
- CSP style unsafe-inline.

At least the first two were reported as Medium risk and High confidence by the user during the earlier inspection. The archived ZAP export includes both Internee.pk and localhost as included sites; verify the site-specific alert breakdown before assigning each alert to Internee.pk.

## Recommendations
Define a restrictive CSP with explicit `default-src`, `script-src`, `style-src`, `img-src`, `connect-src`, and `frame-ancestors` as appropriate. Avoid wildcard sources and `unsafe-inline`/`unsafe-eval` where feasible. Test policy changes for compatibility before deployment.

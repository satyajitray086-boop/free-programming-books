# Original-URL Evidence for Catalogue Changes (`casts/free-podcasts-screencasts-ru.md`)

Observed on: `2026-12-13` (`Sun, 13 Dec 2026 13:03:30 GMT` – `13:06:07 GMT`)

## 1. Noise Security Bit (`https://noisebit.podster.fm` -> `https://podster.fm/podcasts/noisebit`)

Command:
```bash
curl -sSI --max-time 10 https://noisebit.podster.fm
```

Output:
```http
HTTP/2 301 
alt-svc: h3=":443"; ma=2592000
content-type: text/html; charset=UTF-8
date: Sun, 13 Dec 2026 13:03:30 GMT
location: https://podster.fm/podcasts/noisebit
server: BitNinja-WafPro
strict-transport-security: max-age=31536000;
vary: X-Inertia
x-content-type-options: nosniff
```

Outcome: `301` permanent redirect from `https://noisebit.podster.fm` to `https://podster.fm/podcasts/noisebit`.

## 2. LinkMeUp (`http://linkmeup.ru` -> `https://linkmeup.ru`)

Command (original HTTP URL):
```bash
curl -sSI --max-time 10 http://linkmeup.ru
```

Output:
```http
HTTP/1.1 403 Forbidden
X-Frame-Options: SAMEORIGIN
X-XSS-Protection: 1; mode=block
X-Content-Type-Options: nosniff
Content-Security-Policy: frame-ancestors 'self'
Content-Type: text/html; charset="utf-8"
Content-Length: 35156
Connection: Close
```

Command (HTTPS URL):
```bash
curl -sSI --max-time 10 https://linkmeup.ru
```

Output:
```http
HTTP/2 200 
server: Angie/1.12.6
date: Sun, 13 Dec 2026 13:06:07 GMT
content-type: text/html; charset=UTF-8
x-powered-by: PHP/8.4.28
vary: Accept-Encoding, Cookie
cache-control: max-age=3, must-revalidate
strict-transport-security: max-age=63072000
```

Outcome: Plain HTTP (`http://linkmeup.ru`) returned `403 Forbidden` (local network filter), while `https://linkmeup.ru` returned `HTTP/2 200` with `strict-transport-security: max-age=63072000`.

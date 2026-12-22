# 0.1.2

- Datum: 2026-12-22

## Wijzigingen

- Security headers toegevoegd in `vercel.json`: Content-Security-Policy,
  X-Content-Type-Options, Referrer-Policy, X-Frame-Options en Permissions-Policy.
- `/keystatic` heeft een eigen, ruimere Content-Security-Policy, zodat het
  beheerscherm blijft werken.
- Astro zet scripts niet meer inline in de HTML, zodat de policy zonder
  `'unsafe-inline'` voor scripts kan.

# AI Cost Auditor

> Monitor, analyze, and cut AI API spend across OpenAI, Anthropic, AWS Bedrock

**Live URL:** https://aicostauditor.base44.app  
**Pricing:** Free / Pro $29/mo / Team $99/mo  
**Current Status:** Deployment incomplete; see the verification record below. /savings must always stay public.

---

## Implementation Priority: #7 / 13

## Deployment Verification (2026-11-30)

This repository currently contains implementation and QA documentation, not the
Base44 application source. It therefore cannot provide direct evidence for the
public homepage, dashboard data, protected routes, or suite navigation.

| Verification target | Repository evidence | Deployment evidence |
| --- | --- | --- |
| Public homepage | No homepage component or Base44 export is checked in | Logged-out browser GET [`/`](https://aicostauditor.base44.app/) returned HTTP 200 and rendered “Cut your AI spend without slowing your team down.” It also displayed estimated savings of 32%, $412/mo, $186/mo, $94/mo, and $58/mo without an identifiable source; these figures are not verified real data. |
| Dashboard data | No data model or entity query code is checked in | [`/dashboard`](https://aicostauditor.base44.app/dashboard) redirected to login when logged out; live cost records, panel queries, and the AI summary remain unverified without an authenticated test account and data. |
| Protected routes | Route list is documented below | In a logged-out browser, each of `/dashboard`, `/explorer`, `/reports`, `/sessions`, `/budgets`, `/alerts`, and `/billing` redirected to `/login?returnTo=` with the requested path. This observes UI navigation only, not server-side data authorization. |
| Suite navigation | No `suiteConfig.js` or navigation components are checked in | The public homepage showed product links and a RITAC footer, but no suite app navigation. Self-exclusion, the full `SUITE_APPS` URL list, and rollout to other apps remain unverified. |
| Payment functions | Endpoint URLs are documented below | Not tested: the shell could not resolve the documented function host. No POST requests were sent; checkout, portal, usage gate, export gate, and audit logger behavior remains unverified. |
| SEO and mobile QA | No public route or application source is checked in | On `/`, the title was `AI Cost Auditor`, not the requested title; description and OG description were generic Base44 text. The initial HTTP HTML contained a visually hidden builder SEO snapshot, not the rendered marketing heading. At 375×812, `document.documentElement.scrollWidth` was 438px versus a 375px viewport; footer links overflowed. Other routes remain unverified. |

These observations were made on 2026-11-30 in a logged-out browser, with
JavaScript enabled except for inspection of the initial HTML response. The shell
`getent ahosts` and `curl -I` could not resolve `aicostauditor.base44.app`,
`superagent-b2d614b7.base44.app`, or `oneclickitonboarding.base44.app`; this
client-specific DNS failure does not establish that the hosts are down, since
the browser reached the app. No authenticated or payment operations were tested.

Before closing the deployment issue, obtain the Base44 application source or
editor access and address the findings above. Verify the provenance of public
metrics and the product screenshot, live scoped dashboard data and summary,
server-side authorization, each suite URL and self-exclusion, the five function
responses, and SEO and mobile behavior across the relevant routes. Attach fresh
evidence after changes are deployed.

This section is the canonical verification record. Do not mark the deployment
complete based only on the QA checkboxes below.

## Enforcement Gate Checklist

| Gate | Status |
|------|--------|
| Routing (Public/Protected/Admin classification) | Unverified; see deployment record |
| Auth (Login + Signup pages) | Unverified; see deployment record |
| Pricing (/pricing page with Stripe CTAs) | ❌ |
| Entitlements (PlanGate on premium features) | ❌ |
| Stripe Webhook | ✅ Registered May 29 2026 |
| Admin Safety (AuthGuard adminOnly) | ❌ |

---

## Protected Routes

- `/dashboard`
- `/explorer`
- `/reports`
- `/sessions`
- `/budgets`
- `/alerts`
- `/billing`

## Plan Gates

- `/router (pro)`
- `/guardrails (pro)`
- `/batch (pro)`
- `/unit-economics (team)`

---

## Backend Function Endpoints (not independently verified)

| Function | Endpoint |
|----------|----------|
| Stripe Checkout | `POST https://superagent-b2d614b7.base44.app/functions/createStripeCheckout` |
| Billing Portal | `POST https://superagent-b2d614b7.base44.app/functions/createBillingPortal` |
| Usage Gate | `POST https://superagent-b2d614b7.base44.app/functions/checkUsageGate` |
| Export Gate | `POST https://superagent-b2d614b7.base44.app/functions/exportGate` |
| Audit Logger | `POST https://superagent-b2d614b7.base44.app/functions/auditLogger` |

---

## Universal Components Required

- `AuthGuard.jsx` — wraps all protected routes
- `PlanGate.jsx` — wraps premium features with upgrade prompt
- `BillingPortalButton.jsx` — opens Stripe customer self-serve portal

---

## QA Checklist

- [ ] Logged-out users cannot access protected routes (test in incognito)
- [ ] /login and /signup are separate with correct redirect behavior
- [ ] Public homepage shows marketing content — not dashboard UI
- [ ] /pricing page exists and is publicly accessible
- [ ] Pricing CTAs trigger createStripeCheckout correctly
- [ ] Premium features show upgrade prompt to free users
- [ ] Premium features blocked at logic layer (not just UI)
- [ ] Admin routes return 403 for non-admin authenticated users
- [ ] BillingPortalButton opens Stripe customer portal
- [ ] No demo/test data visible to real users
- [ ] Mobile layout (375px) — no overflow or broken elements

---

## Related Apps (Cross-sell)

All 13 apps: https://oneclickitonboarding.base44.app  
Book a demo: https://calendly.com/oneclickitllc

---

*Managed by RITAC Solutions · RITAC Command AI Agent · May 2026*

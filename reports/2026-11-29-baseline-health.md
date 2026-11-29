# Baseline Health Report — 2026-11-29

Scope: 8 apps, read-only audit of code at HEAD. **No live logs or usage data**: Cloudflare/Supabase access is blocked by the environment network policy, so free-tier figures are estimates from code.

## Summary

| App | Platform | Tests | Build/Check | Free-tier risk | Escalations |
|---|---|---|---|---|---|
| trackit | GH Pages + Supabase (shared w/ hero-board) + Gemini + Brevo | none | node/deno check OK (3 type-only errors) | **HIGH – Storage 1 GB** (card photos) | 7 |
| hero-board | GH Pages + Supabase (shared) + R2 | none | OK | Low (realtime connections shared w/ trackit) | 6 |
| wastage-tracker-hm | Netlify + Supabase (separate project) | none | OK | Low (egress) | 6 (incl. stored XSS) |
| task-outline | CF Worker + D1 | typecheck only | OK | **MED-HIGH – D1 rows read** (/api/home/summary) | 5 |
| green-beans | CF Worker + D1 + R2 (+ forwarder) | none | typecheck+build OK | **MED – CPU 10 ms** (PBKDF2 25k), shared 100K req/day via proxy | 5 |
| hm-calibration-log | CF Worker + D1, 3 crons | none | typecheck+build OK | **MED – 50 subrequests** (push), cron reads, shared proxy quota | 8 |
| hm-labor-optimization- | CF Worker/Pages + D1 + R2 | none runnable offline | build OK; npm audit moderate | **MED – CPU 10 ms** (PBKDF2 100k) | 7 |
| mugs-sop | CF Worker + D1 + R2, CI auto-deploy | engine test PASS | OK | Low | 8 (incl. admin takeover) |

## Cross-cutting free-tier findings
1. **Supabase `rcufmnidwyycbrtqgqga` is shared by trackit + hero-board** — one 1 GB storage / 5 GB egress / 200 realtime connection quota. Trackit card photos (~200–500 KB × 2–3K staff) can fill storage; deleted staff leave orphaned photos.
2. **hmreport.com Cloudflare account** proxies green-beans and hm-calibration-log; every request incl. static assets counts against that account's 100K/day. The calibration usage monitor watches the wrong account.
3. **PBKDF2 CPU vs 10 ms limit**: green-beans (25k, legacy 100k) and labor-optimization (100k) likely hit error 1102 on login/password change.
4. **Cron budget**: calibration-log alone uses 3 of 5 cron triggers in its account; runs every minute (1,440/day).
5. **Gemini free tier** (trackit-ask): free tier allows Google to use inputs — staff names/stores/remarks are sent.

## PR-ready fixes (queued)
| Repo | Fix | Confidence |
|---|---|---|
| task-outline | Run admin-only aggregates in /api/home/summary only for admins (D1 reads) | 85% |
| task-outline | Guard submit with `status='draft'`; remove 400-store cap in summary | 60% / 30% |
| wastage-tracker-hm | Timezone-safe date parsing (Riyadh shifts dates −1 day) | 75% |
| wastage-tracker-hm | Reset sales/records on new upload (stale sales auto-published) | 70% |
| wastage-tracker-hm | Avoid `Math.min(...arr)` stack overflow | 40% |
| green-beans | Return 409 on UNIQUE race for sample code | 85% |
| hm-calibration-log | Cap push fan-out under 50-subrequest limit | 75% |
| hm-labor-optimization- | 400 (not 500) on malformed actions; atomic roster upload | 85% / 70% |
| mugs-sop | Mapping sync 500 when `branches` missing | 90% |
| trackit | Paginate reminders (1000-row cap); ordered paging in backup/loadReminders; Gemini retry within wall-clock | 70% / 55% / 45% |
| hero-board | Docs drift (SETUP.md) | — |

## Escalated to Shuja (email sent) — not being fixed without approval
See email "[Escalation] Baseline audit — security & auth findings". Highest severity:
1. **mugs-sop – admin account takeover via signup** with an ADMIN_EMAIL address (no email verification).
2. **wastage-tracker-hm – stored XSS** via uploaded xlsx category names; can steal passwords in localStorage.
3. **green-beans – `/api/setup` open if `SETUP_KEY` unset.**
4. **hm-calibration-log – no CSRF guard** (sibling *.hmreport.com can reset all store PINs); PIN oracle; 4-digit PINs.
5. **Plaintext passwords**: trackit `trackit_login_creds`, hero-board `hb_stores.pass_plain`.
6. **trackit – PII (Iqama, mobile) in emailed reports/backups** contrary to UI claim; data sent to Gemini free tier.
7. **mugs-sop – CI auto-applies remote D1 migrations on every push to main.**
8. Lockout-abuse (any account lockable) in task-outline, labor-opt, mugs-sop, green-beans; sessions not revoked on password change.
9. Non-atomic delete paths (R2 deleted before D1) in green-beans, labor-opt, mugs-sop, trackit.
10. Schema/RLS not in version control: trackit, wastage-tracker backend functions.

## What's needed to improve this report
- Network allowlist: `api.cloudflare.com`, `*.mcp.cloudflare.com`, `api.supabase.com`, `*.supabase.co`
- Secrets: `CLOUDFLARE_API_TOKEN` (read-only), `CLOUDFLARE_ACCOUNT_ID`, optional `SUPABASE_ACCESS_TOKEN`

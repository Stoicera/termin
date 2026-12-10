# Runbook — Cal.diy "Termin buchen" (termin.stoicera.com) — deployed 2026-10-27 (see AGENTS.md, SSOT ops/runlog.md)

Goal: `core/26` Ziel 1 (one CTA "Termin buchen" for everything). Source prompt: SSOT `ai/prompts/deploy-cal.md` (15.10.2026). State 2026-10-21: templates in `deploy/cal/`, nothing running. Decision 2026-10-21 (orchestrator): Ghost first; Cal waits for its open human steps and a week of real Ghost memory numbers.

## Facts re-checked 2026-10-21

- `calcom/cal.com` → `calcom/cal.diy`, licence MIT, last push 2026-10-19. `main` = `0f19cc46ef6b6426ee398c670575b3c96be7af9e` (86 checks success, 14 skipped) — pinned in `deploy/cal/build.yml` and `deploy/cal/compose.yml`.
- The Dockerfile still sets `MAX_OLD_SPACE_SIZE=6144` and has `ENV NEXT_PUBLIC_WEBAPP_URL=` first in the builder stage, so the signup-closing `sed` in `build.yml` applies unchanged. Build in GitHub Actions only, never on the app node.
- `postgres:16.15-alpine` is still the newest 16.x.
- Host: skdevserver1 had 5035 MB available before Ghost (2026-10-21) → by the rule Ghost and Cal both fit. Re-measure after Ghost has run a week; Cal only if ≥ 2 GB remain.

## Files

| File | Becomes |
|---|---|
| `deploy/cal/build.yml` | `.github/workflows/build.yml` in `Stoicera/termin` (workflow_dispatch, GHCR `ghcr.io/stoicera/termin-cal:<commit>`, Trivy report) |
| `deploy/cal/compose.yml` | `deploy/compose.yml` there; Dokploy compose `termin` on skdevserver1, same raw-source pattern as `scripts/deploy-dokploy.sh` |
| `deploy/cal/cal.env.tpl` | env via `op inject` into the Dokploy API |
| `deploy/cal/backup.sh` | `/opt/termin/scripts/backup.sh`, cron 02:50 UTC, restic + `offsite-sync.sh` |

## Human steps (in this order)

| Nr | Who | Step |
|---|---|---|
| C0 | Org owner (Sebastian) | Create the **public** repo `Stoicera/termin` (MIT notice pointing to upstream); the agent then copies `deploy/cal/*` into it and runs the build once |
| C1 | — | ssh + Dokploy API key: done 2026-10-21 (shared with Ghost) |
| C2 | Agent with the `Cloudflare` token, Sebastian checks | A `termin` → skdevserver1, grey until the certificate exists, then proxied; rate-limit rule `/api/auth`, `/api/book` 20 req / 10 s per IP; WAF block for `/signup` |
| C3 | Sebastian | Resend: second send-only key `termin-smtp` on `mail.stoicera.com` (needs Ghost E4 first), in `Agents/Resend SMTP Termin` |
| C4 | Sebastian, **right after the first healthy start** | `https://termin.stoicera.com/auth/setup` → admin account sebastian.kern@stoicera.com, username `sebastian`, own password, 2FA. Until then anyone could run the setup |
| C5 | Sebastian — **the one question that changes the build** | Where do your appointments actually live: Google or Zoho calendar? Google → OAuth client (redirect `https://termin.stoicera.com/api/integrations/googlecalendar/callback`, status "In production"); Zoho → `zohocalendar` app with a Zoho API Console client |
| C6 | Sebastian | Availability (proposal Mon–Fri 09–12 and 14–16 Europe/Vienna) and the Zoho Meet room link |
| C7 | Sebastian | Privacy notice stoicera.com/datenschutz: section "Terminbuchung" (purpose, legal basis, retention, recipients Resend and Google or Zoho) before the first public link |
| C8 | Sebastian, Raphael | Release the links in CTAs only after the browser booking test |

## Agent commands once C0 exists

```bash
gh repo clone Stoicera/termin ~/Work/stoicera/termin && cd ~/Work/stoicera/termin
mkdir -p .github/workflows deploy scripts docs
cp ../werkbank-site/deploy/cal/build.yml .github/workflows/build.yml
cp ../werkbank-site/deploy/cal/compose.yml deploy/compose.yml
cp ../werkbank-site/deploy/cal/cal.env.tpl deploy/cal.env.tpl
cp ../werkbank-site/deploy/cal/backup.sh scripts/backup.sh
git add -A && git commit -m "Cal.diy-Bau und Deploy-Vorlagen aus werkbank-site" && git push
gh workflow run build-cal -f cal_ref=0f19cc46ef6b6426ee398c670575b3c96be7af9e && gh run watch
docker logout ghcr.io; docker pull ghcr.io/stoicera/termin-cal:0f19cc46ef6b6426ee398c670575b3c96be7af9e   # anonymous pull must work

# secrets (three different values, never rotate encryption_key without a plan)
jq -n --arg a "$(openssl rand -hex 32)" --arg b "$(openssl rand -base64 32)" --arg c "$(openssl rand -base64 24)" \
  '{title:"Termin Cal",category:"SECURE_NOTE",fields:[{id:"db_password",label:"db_password",type:"CONCEALED",value:$a},{id:"nextauth_secret",label:"nextauth_secret",type:"CONCEALED",value:$b},{id:"encryption_key",label:"encryption_key",type:"CONCEALED",value:$c}]}' \
  | cat | op item create --vault Agents -
# then: a copy of scripts/deploy-dokploy.sh with PROJECT/COMPOSE=termin and deploy/cal.env.tpl, steps 5–11 of the SSOT prompt
```

Rollback and runlog template: SSOT `ai/prompts/deploy-cal.md`.

## State 2026-10-31 — live, link released

- Admin `sebastian` (2FA) exists since 27.10. Access app "Termin (Cal) Anmeldung und Verwaltung" covers only `/auth`, `/api/auth/callback`, `/api/auth/signin` and the admin pages (event-types, bookings, availability, settings, apps, …); booking pages, `/api/trpc`, `/api/book` are public. Before-state: SSOT `~/Work/.backups/termin-2026-10-31/` (laptop).
- Event types (user `sebastian`): `erstgespraech` 20 min, `demo-kfz-digital` 30, `demo-mealtime` 30, `demo-wachsam` 30 hidden until Tor W. Location: attendee phone (we call). Field "Firma oder Organisation" optional. Notice 12 h, buffer after 10 min, bookable 45 days ahead, title `{Event type title} mit {Scheduler} (Stoicera)`.
- Schedule "Geschäftszeiten": Mon–Fri 09–12 and 14–16 Europe/Vienna. Account locale de, 24 h, week starts Monday.
- Calendar: Sebastian's Nextcloud business calendar (Hetzner Storage Share) as ICS feed, "check for conflicts" on (verified 31.10.: 4.11. shows only the slots outside his entries). ICS is read-only: bookings arrive as e-mail invitations; writing into Nextcloud needs the CalDAV app with a Nextcloud app password (human step, entered by Sebastian in Apps → CalDAV).
- `/` and the short paths redirect to `/sebastian/...` (Traefik `termin-kurz`).
- Booking test 31.10.: booking → confirmation via Resend delivered (organizer de, attendee in browser language) → slot gone → cancel → cancellation mails → slot free; test booking deleted.
- Retention: `scripts/retention.sh` → `/opt/termin/scripts/retention.sh`, cron 03:15 UTC on the 1st, deletes bookings 12 months after the appointment (privacy notices stoicera.com and Werkbank).
- 2026-11-23: five more types (`website`, `bid-desk`, `sicherheit`, `fernwartung`, `kunden`), required field `quelle`, see SSOT runlog.

## State 2026-12-10 — public choice reduced to five

- Public on `/sebastian` (position): `erstgespraech` 50, `website` 40, `demo-kfz-digital` 30, `demo-mealtime` 20, `sicherheit` 10.
- Hidden (`hidden = true`, position 0; direct links still book, bookings untouched): `demo-wachsam` (until Tor W), `bid-desk`, `fernwartung`, `kunden`.
- Done by one SQL UPDATE in a transaction inside `cal-db` (scoped to user `sebastian`); backup before: `/var/backups/termin/cal-pre-eventtypes-20261210T211707Z.dump` (sha256 `5f6c2071…`). Rollback: set `hidden = false` and the old positions (erstgespraech 90, website 80, demo-kfz-digital 70, bid-desk 60, demo-mealtime 50, demo-wachsam 40 hidden, sicherheit 30, fernwartung 20, kunden 10) or `pg_restore` the dump.
- Open: booking page footer says "Cal.diy's Terms" (upstream string; links point to stoicera.com) — set the app name at the next monthly rebuild; M3 Trivy findings (rebuild, next-auth 4.24.15).

## State 2026-12-10 (22:45) — second account `raphael`

- Created in Admin → Users → Add (role User, locale de, Europe/Vienna, no password). No Cal Pro feature is involved; the user sees only his own bookings.
- Prepared by one SQL transaction in `cal-db`: schedule "Geschäftszeiten" (copy of Mon–Fri 09–12 and 14–16), event type `erstgespraech` as a hidden copy of Sebastian's (direct link `/raphael/erstgespraech` books), onboarding marked complete, e-mail marked verified. Backup before: `/var/backups/termin/cal-pre-raphael-user-20261210T214218Z.dump`.
- Cloudflare Access "Termin (Cal) Anmeldung und Verwaltung" allows every @stoicera.com address by one-time PIN, so no Access change was needed.
- Human steps (Raphael): set a password via `/auth/forgot-password` (untested for an account without a password; fallback Admin → Users → Reset password), 2FA, connect his calendar, avatar, adjust hours, then unhide the event type. Until the calendar is connected Cal checks no conflicts for him.
- Rollback: Admin → Users → raphael → Delete, or `pg_restore` the dump.
- Still open: the image was built once (27.10.); rebuild and add a scheduled monthly build (covers M3 and the footer string).

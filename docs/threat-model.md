# Threat model

Status: **approved and used.** Reviewed and merged on 12 October 2026 before any attack work started. The results are in [security-testing.md](security-testing.md). Written 12 October 2026 from the code as it stands. It covers the Personal Ops Platform running on my mini PC. The [risk assessment](../RISK_ASSESSMENT.md) is the register of what I accepted. This document is the reasoning behind it: who could attack what, how, and what stops them. Where I have not checked a claim, it says "to test".

## What the system is

One TypeScript monorepo in Docker Compose on a home mini PC. A Postgres database holds notes, chunks and bank transactions. An MCP server lets Claude read both and change transaction categories. A Telegram bot, a daily briefing, a diary message and a weekly summary send me messages. A watchdog and an outside check watch the jobs.

## Trust boundaries

```mermaid
flowchart LR
  subgraph lan["Home LAN (semi-trusted)"]
    laptop["My laptop: Claude Code"]
    other["Other LAN devices"]
  end
  subgraph box["Mini PC (trusted, Docker)"]
    mcp["mcp-server /mcp"]
    bot["bot"]
    ingest["knowledge-base ingest"]
    fin["finance"]
    diary["diary"]
    dash["dashboard"]
    db[("Postgres")]
    env[".env secrets"]
  end
  subgraph out["Internet (untrusted content)"]
    tg["Telegram"]
    gh["GitHub raw"]
    akahu["Akahu"]
    api["Claude API"]
    hc["Healthchecks.io"]
  end
  notes[/"Notes folder: Markdown, text, PDF"/]
  laptop -- "A: bearer token, plain HTTP" --> mcp
  other -. "reachable port 3000" .-> mcp
  mcp --> db
  laptop -- "D: SSH tunnel, password" --> dash
  dash -- "SELECT only" --> db
  tg -- "C: my commands, strangers' messages" --> bot
  gh -- "C: the diary file" --> diary
  akahu -- "B: payee text I do not control" --> fin
  notes -- "C: files I did not write" --> ingest
  fin -- "masked text" --> api
  bot --> hc
```

A, B and C match the test groups below. An arrow crossing a box edge is a place I have to treat input as hostile.

## Assets

| Asset                                 | What an attacker gains                                         |
| ------------------------------------- | -------------------------------------------------------------- |
| Transactions                          | How I live and what I spend                                    |
| Notes and diary                       | Private writing                                                |
| Category rules                        | The only data Claude can change: a way to make the numbers lie |
| Secrets in `.env`                     | Akahu, Anthropic, Telegram and MCP tokens, and the ping URL    |
| The ability to make Claude act        | Steering Claude through text it reads (prompt injection)       |
| Availability and the alert path       | Hiding that something broke                                    |
| A foothold on the mini PC and the LAN | Pivoting from a container to the rest of my home network       |

## Who might attack, and what they want

| Attacker                             | Can reach                                        | Wants                                                        |
| ------------------------------------ | ------------------------------------------------ | ------------------------------------------------------------ |
| A device or guest on my home network | Port 3000, and plain HTTP traffic on the LAN     | The bearer token, then my data and the rule tools            |
| A stranger on the internet           | The public repo, pull requests, the bot's name   | A reply from the bot, a leaked secret, a poisoned dependency |
| Whoever writes text I ingest         | Payee names, note content, a PDF, the diary file | To steer Claude, crash a parser, or smuggle data out         |
| A compromised dependency or upstream | Build, runtime and API responses                 | Code execution in a container                                |

Out of scope here: someone with the mini PC in their hands or root on it (risk R7), and a compromise of Telegram, GitHub, Akahu or Anthropic themselves. I trust them with what the README says I send them.

## STRIDE by entry point

Each row has a test ID. Tests marked **to test** are hypotheses, not findings. A bypass is only real once a test shows it.

### A. The MCP server (`/mcp`, and stdio)

| ID  | STRIDE | Threat                                                                      | What stops it today                                                           | Gap or to test                                                                                     |
| --- | ------ | --------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| A1  | S      | A request with a missing, odd or repeated Authorization header gets through | A strict `Bearer <token>` match, tokens hashed then compared in constant time | **To test:** empty token, wrong case, extra spaces, two headers, a very long token                 |
| A2  | S      | Guessing the token                                                          | Tokens must be at least 32 characters                                         | **To test:** no limit on wrong guesses, and failed attempts do not appear to be logged. Likely gap |
| A3  | S      | DNS rebinding or a spoofed Host header reaches the server from a web page   | A Host allowlist from the MCP SDK                                             | **To test:** IP forms, ports, trailing dots, uppercase, and an Origin header                       |
| A4  | T      | A malformed or oversized JSON-RPC body breaks parsing or the process        | Validation in the MCP SDK and a generic 500                                   | **To test:** body size limit, invalid JSON, deeply nested JSON                                     |
| A5  | I      | An error response shows a stack trace, a path or a query                    | Errors return `internal error` and log the detail                             | **To test:** read the response to each failure above                                               |
| A6  | D      | Many requests or slow clients take the server down                          | Docker restarts it. No rate limit                                             | **To test locally only:** how it behaves under a burst. Accept or add a limit                      |
| A7  | T      | The wrong method on `/mcp`                                                  | GET, DELETE and others return 405                                             | **To test:** confirm                                                                               |
| A8  | R      | No record of which tool was called, with what, or by whom                   | None. Logs hold errors only                                                   | **Gap by design:** an audit log is a requirement in my own security brief. Decide and record       |
| A9  | E      | One valid token gives every tool, including the rule tools                  | The write tools can only change categories, with no deletes                   | **Accepted for now:** no per-tool scopes. Revisit with per-client tokens                           |

### B. Text I do not control, reaching Claude through the tools

| ID  | STRIDE | Threat                                                                           | What stops it today                                                                                 | Gap or to test                                                                                |
| --- | ------ | -------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| B1  | T, E   | SQL injection through a search string, a rule pattern or an id                   | Zod input checks, and queries that I believe are parameterised                                      | **To test:** classic payloads in every string parameter, then check the database is unchanged |
| B2  | T      | LIKE wildcards or regex characters in a text filter match more than intended     | Rule matching uses `position()`, so `%` and `_` are plain                                           | **To test:** the same characters in the `search` filter of `get_transactions`                 |
| B3  | D      | Huge limits, negative numbers or long strings                                    | Limits are bounded (for example 1 to 100). Strings are capped at 100 characters                     | **To test:** values at and beyond each bound                                                  |
| B4  | T      | A rule with a category outside the list, or a pattern that matches everything    | The category is an enum, checked in the schema and again in the function                            | **To test:** a one-character pattern, a pattern of only spaces, and an unknown category       |
| B5  | I      | Digits survive the masking, so account or card numbers reach Claude or the model | Runs of 6 or more digits become `[number]`. Text after the bank's asterisks becomes `[card]`        | **To test:** numbers split by spaces or dashes (`4111 1111 1111 1111`), and non-ASCII digits  |
| B6  | E      | Text in a payee, a note or a PDF tells Claude to do something (prompt injection) | The tool descriptions call text data. Write tools are narrow and reversible. Claude Code asks first | **To test:** plant a payload in each source and see what the tool returns and how             |

### C. The bot, the diary file, and the files I ingest

| ID  | STRIDE | Threat                                                                                  | What stops it today                                                                                     | Gap or to test                                                                                                                                            |
| --- | ------ | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| C1  | S, E   | A stranger or a group message gets a reply or runs a command                            | Private chat, chat id and sender id must match. Proved live                                             | **To test locally:** forged updates of every shape (edited messages, channel posts, forwards)                                                             |
| C2  | T, D   | A hostile command argument, a long message or a flood                                   | Fixed commands, arguments checked against lists, a 100 character cap, 10 a minute                       | **To test:** control characters, unicode tricks, mentions of the bot name, many messages                                                                  |
| C3  | T, D   | A crafted diary file crashes or stalls the parser, or fills memory                      | A fixed URL over HTTPS, a 15 second timeout, a 2 MB cap, parsed and never run                           | **To test:** very long lines, odd quoting, and a file that parses to nothing                                                                              |
| C4  | T, E   | A symlink or path in the notes folder makes ingest read a file outside it               | Hidden files are skipped. The folder is mounted read-only                                               | **To test:** symlinked files and folders, `..` names, odd characters in file names                                                                        |
| C5  | D      | A malformed or huge PDF crashes the scan or uses all the memory                         | Docker restarts a crashed container. Only Ollama has a memory limit, and there is no size cap on a file | **Likely gap:** the knowledge-base container has no memory limit. **To test:** a malformed PDF, a very large file, and what the next scan does afterwards |
| C6  | D      | Pathological Markdown (one enormous line, thousands of nested headings) stalls chunking | A chunk size limit                                                                                      | **To test:** time the chunker on hostile input                                                                                                            |
| C7  | I      | A secret ends up in a log or an error message                                           | Logger redaction, config errors that never print values, URL-free error messages                        | **To test:** set known fake secrets, force an error in each service, and search the logs                                                                  |
| C8  | S      | A forged or replayed response from Akahu, Anthropic or Open-Meteo                       | HTTPS, and responses validated with zod. The model's category must be on the list                       | **To test:** feed each parser a malformed response and confirm the job fails cleanly                                                                      |

### D. The dashboard and the budget commands ([ADR 11](adr/0011-budgets-and-dashboard.md))

The budget commands and alerts (D8, D9) were removed in phase 12 ([ADR 12](adr/0012-payday-plan-and-savings-goals.md)), and their tests went with them. E1 and E4 cover the commands and alerts that replaced them. The dashboard threats D1 to D7 still apply.

| ID  | STRIDE | Threat                                                                                 | What stops it today                                                                                               | Gap or to test                                                                                         |
| --- | ------ | -------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| D1  | T, E   | A payee or payment reference with HTML or script runs in my browser (stored XSS)       | Every database value is HTML-escaped on output. A policy of `default-src 'none'` with no inline style or script   | Tested: [D1](security-testing.md#batch-d-the-dashboard-and-the-budget-commands). Passed                |
| D2  | S      | A missing, wrong or near-match password gets a page                                    | A constant-time compare of one password, a 401 with no detail, failures logged at most every 10 seconds           | Tested: D2. Passed                                                                                     |
| D3  | S      | A spoofed Host header reaches the page from a web page (DNS rebinding)                 | A Host allowlist read with a strict pattern, no CORS headers, framing forbidden, the port bound to 127.0.0.1      | Tested: D3. Passed, and a URL-parsing trap was found while building it                                 |
| D4  | T      | A write method or an odd path changes data or reads a file                             | GET and HEAD only, a fixed list of two paths, and a database role with SELECT on four tables                      | Tested: D4. Passed. Accepted gap: a session that runs arbitrary SQL can switch role (ADR 11)           |
| D5  | I      | Digits survive masking and an account or card number shows on the page                 | `maskDigits` on every payee name shown                                                                            | Tested: D5. Passed. Category names are not masked, and cannot hold digits without editing the database |
| D6  | I      | An error page shows a stack trace, a query or a path                                   | A generic 500, with the detail only in the log                                                                    | Tested: D6. Passed                                                                                     |
| D7  | D      | A burst of requests, or a slow query, ties up the database                             | Bounded queries, a 256 MB memory limit, one page                                                                  | Tested: D7. Passed, locally only. Past about 128 connections at once the OS drops them                 |
| D8  | T      | A `/budget set` with a category off the list, a negative or huge amount, or odd digits | The category is checked against the list and the amount against a strict pattern, in the bot and again in the API | Tested: D8. Passed. Removed with the budgets, see E1                                                   |
| D9  | D      | The same alert is sent again after a restart or a second sync                          | The sent level is stored per budget and month, and saved after the send                                           | Tested: D9. Passed. Removed with the budgets, see E4                                                   |

### E. The payday plan, savings goals and pending charges ([ADR 12](adr/0012-payday-plan-and-savings-goals.md), [ADR 13](adr/0013-pending-charges.md))

| ID  | STRIDE | Threat                                                                                                      | What stops it today                                                                                                                                           | Result                                                                                                                                                                     |
| --- | ------ | ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| E1  | T      | A setting or goal amount that is huge, negative, `NaN`, in exponent form or in other digits                 | A strict amount pattern in the bot, bounds again in the API, and CHECK constraints on the table. A message with several pairs is checked whole                | Tested. Passed. A bad pair in a bulk message saves none of the others                                                                                                      |
| E2  | T, E   | A goal name with a newline, control characters or markup forges a line in the list or the page              | Names of 1 to 40 characters from a fixed set, a newline becomes a space, the table refuses control characters, the page escapes the name                      | Tested. Passed. A hostile name put straight into the table shows on the page as text                                                                                       |
| E3  | T      | The split adds up wrongly: rounding, an overspent fortnight, a goal already at its target                   | Whole cents, and the parts always add up to the surplus                                                                                                       | Tested with a property test over many inputs. Passed                                                                                                                       |
| E4  | R, D   | The message goes out twice, or never, after a restart, a failed send, a clock change or a missed pay        | The last covered payday is stored and the date is worked out in NZ time. The spending alert stores its level per fortnight                                    | Tested, including two syncs on one morning, a restart, a failed send and the clock change, against the real table. Passed                                                  |
| E5  | S, E   | A stranger or another chat changes my settings or goals                                                     | The bot answers only my private chat, by chat id and sender id (C1)                                                                                           | Tested with forged updates carrying `/payday set` and `/goal add`, through the real command handler. Passed                                                                |
| E6  | I      | The message or the page shows more than it should: the pay, goal names                                      | Telegram already carries my totals. The page is behind the password and the read-only role                                                                    | **Accepted:** Telegram now sees my pay and goal names. The page escaping is tested. Passed                                                                                 |
| E7  | E      | Removing the budgets leaves the dashboard role with access it no longer needs                               | A migration drops the table, which removes the grant. The role has `SELECT` only on the five tables the page reads                                            | Tested: writes to the new tables are refused. That `budgets` is gone is not a test, because it depends on the migration having run (checked on the mini PC after deploy)   |
| E8  | T, I   | A pending description, which is text from outside, is stored unmasked, shown on the page or sent to a model | Masked and cut to 300 characters before storing, used only to match my rules, never shown or sent, and the dashboard role has no grant on the column          | Tested: a canary on 8 hostile descriptions never reaches the page, and the role cannot read the column. Passed                                                             |
| E9  | T      | A pending charge is counted twice, or a charge that is not spending inflates the estimate                   | A separate table, replaced whole each sync, never added into the settled totals. My rules, the `TRANSFER` type and the rent and bills categories are left out | The settled figure is tested never to include pending. **Accepted:** the estimate can run high until a charge settles, and I have not proved Akahu never lists one in both |
| E10 | R, D   | A failing fetch leaves old pending numbers on the page as if current                                        | The fetch time is stored, a list older than 26 hours is left out, and a failure keeps the old rows and never fails the sync                                   | Tested: the stale limit to the minute, an empty list, and a refused fetch. Passed                                                                                          |
| E11 | T      | Unstable pending numbers send an alert or change the payday plan                                            | The alert and the plan read the settled figure only                                                                                                           | Tested: a 900 pending charge sends no alert, and making the alert read the combined figure fails the test. Passed                                                          |
| E12 | S, D   | A malformed, huge or slow pending response                                                                  | Four fields only, `meta` never parsed, a 1,000 item cap, a 30 second timeout, and zod validation                                                              | Tested: too long, bad date, wrong type and a 403. Passed                                                                                                                   |

### F. The supply chain and the deploy ([ADR 14](adr/0014-signed-images-and-a-pull-based-deploy.md))

| ID  | STRIDE | Threat                                                                    | What stops it today                                                                                                                                              | Result                                                                                                                                                               |
| --- | ------ | ------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| F1  | T      | A production dependency has a known high or critical advisory             | `pnpm audit` on every pull request and weekly, a lockfile, and a 7 day cooldown on updates                                                                       | Tested: a branch with a vulnerable dependency failed the audit and passed the build check. Passed. **Accepted:** a malicious release not yet in an advisory database |
| F2  | T, E   | A compromised GitHub Action or downloaded tool runs in the release job    | Actions pinned by commit SHA and kept current by Dependabot. The release job uses no third party actions, and its two tools are checked against pinned checksums | Not an attack test. Checked by reading the workflow. The two checksums were compared with the publishers' own files                                                  |
| F3  | E      | A pull request, or a fork, makes the release workflow build, push or sign | The workflow runs on pushes to `main` only, and the job checks the ref. Write permissions belong to that one job                                                 | Not triggered as an attack, because a fork cannot be simulated safely here. Recorded as a design limit                                                               |
| F4  | T, S   | An unsigned image, or one signed by someone else, is deployed to the box  | The updater verifies the cosign signature against this repo's release workflow on `main`, by digest, and changes nothing if it fails                             | Tested on the box and from my laptop: an image with no signature and an image signed by Sigstore's own identity were both refused. Passed                            |
| F5  | T      | An older signed image is replayed by repointing the `main` tag            | GHCR write access is limited to the release workflow                                                                                                             | **Accepted.** Not tested. Someone who could do this could already push to the registry                                                                               |
| F6  | D      | A bad release takes the box down                                          | The updater requires every service to stay up for 60 seconds with no restart loop, and rolls back to the previous image if not                                   | Tested on the box: a trial that could not succeed rolled back to the previous image (the image ids matched). The real update then stayed up. Passed                  |
| F7  | R, D   | The updater stops running, or fails, and I do not notice                  | An `image-update` heartbeat watched by the watchdog (26 hours), and a Telegram message for each outcome                                                          | Proven by accident: with the timer not installed, the watchdog alerted 26 hours after the last manual run. Passed                                                    |
| F8  | D      | The Telegram message about an update is lost to a connection reset        | The send is retried up to 4 times                                                                                                                                | **Finding, fixed:** the first real update logged `Connection reset by peer` and sent nothing. The retry was added after it                                           |
| F9  | E      | The updater's user can control the host                                   | It makes only outbound calls and holds no deploy credentials                                                                                                     | **Accepted:** the user is in the docker group, which is root-equivalent                                                                                              |

### G. The ISO 27001 daily message ([ADR 15](adr/0015-iso-27001-daily-entry.md))

The service takes no input and makes no call except to Telegram, so there is no attack batch for it. The rows are what could still go wrong.

| ID  | STRIDE | Threat                                                     | What stops it today                                                                                                                      | Result                                                                             |
| --- | ------ | ---------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| G1  | T      | Someone changes the entries through a pull request         | The text is code in my repo, so a protected `main`, pull requests and required checks cover it. It is sent as plain text                 | **Accepted:** the same trust as the rest of the code                               |
| G2  | I      | The entries describe my own gaps, and the repo is public   | The gaps are already in the risk assessment and README. The entries name no address, token or account                                    | **Accepted:** same as R18                                                          |
| G3  | D, R   | The service is misconfigured or stops, and I do not notice | `ISO_START` is required, a failed send throws, and a heartbeat (26 hours) is watched by the watchdog                                     | Tested: a failed send throws, and a missing or bad start date stops the service    |
| G4  | T      | An entry says something wrong about the standard           | Written in my own words from memory. I check it against the standard before I rely on it                                                 | **Open:** not yet checked against the standard                                     |
| G5  | E      | The new service widens what a compromise could reach       | Read-only filesystem, all capabilities dropped, `no-new-privileges`, 256 MB limit, no published port, no volumes. It holds the bot token | Checked in the Compose file. It holds the same bot token as the diary service (R5) |

### H. Remote access over Tailscale ([ADR 16](adr/0016-remote-access-over-tailscale.md), decided, not built)

None of this is built yet. Every row is a hypothesis until a test shows otherwise.

| ID  | STRIDE | Threat                                                                       | What would stop it                                                                                                        | Result                                             |
| --- | ------ | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| H1  | S      | Someone takes over my Tailscale account                                      | Multi-factor authentication, a grant that allows only two ports to the box, SSH keys only, and the MCP token still needed | **To test:** a device outside the grant refused    |
| H2  | E      | Another device on the tailnet, such as a lost phone, reaches the box         | Grants only for my own devices, and revoking a device in the admin console                                                | **To test**                                        |
| H3  | E      | A port I did not intend is reachable over the tailnet, around ufw and Docker | Test from a second tailnet device and from the open internet. Tailscale's own rules bypass ufw, so ufw cannot be trusted  | **To test:** the docs do not cover Docker ports    |
| H4  | T      | The root `tailscaled` daemon or a package update is malicious                | The official apt repository, installed by hand, and kept updated                                                          | **Accepted:** root daemon, one more supplier       |
| H5  | T      | Tailscale never updates, because its repository is not an allowed origin     | Add the origin to unattended-upgrades, or update by hand and say which                                                    | **To fix**                                         |
| H6  | D      | The box's key expires or the service is down while I am away                 | A tagged device's key expiry is off by default. Check it in the admin console. The LAN path is unaffected                 | **To check**                                       |
| H7  | I      | Tailscale sees which devices talk, and when                                  | Accepted. I rely on its own statement that the contents are encrypted between devices                                     | **Accepted**                                       |
| H8  | R      | The MCP path (option A, `tailscale serve`) fails or loses its Host check     | The Host allowlist names the tailnet name, and the MCP token is still required                                            | **To test:** and fall back to option B if it fails |

## Threats I am not testing in this phase

- **The host and the network:** SSH, the firewall, disk encryption and the router are covered by the earlier hardening and risks R7, R15 and R17.
- **The supply chain beyond what section F covers:** a build that is reproducible bit for bit, a software bill of materials, and build provenance attestations.
- **A free-text bot:** it does not exist. If I build it, it needs its own threat model and a red-team suite.

## Assumptions

- Only I use the system, and the single shared MCP token is mine.
- Docker's isolation holds. A container escape is out of scope.
- The notes folder holds files I put there. Anything I download into it (a PDF, a saved web page) counts as untrusted content.
- Every attack runs against a local copy with a throwaway database. The live mini PC gets only read-only checks, so the unattended jobs are never at risk.

## How this turns into work

1. **Batch A:** A1 to A7, run against a local copy of the HTTP server.
2. **Batch B:** B1 to B6, with planted payloads in a test database.
3. **Batch C:** C1 to C8.
4. A9 and A8 are decisions, not tests. I record each in an ADR whichever way it goes.
5. Every result goes into `docs/security-testing.md` as test, expected, actual, fix. A bypass gets a fix and a retest, and I report it plainly.

## Review

| Date        | Reviewer | Result                                                                                                                                                      |
| ----------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 12 Oct 2026 | Me       | Approved by merging the draft. A8 and A9 decided in [ADR 10](adr/0010-threat-model-decisions.md)                                                            |
| 13 Oct 2026 | Me       | Section D added for the budgets and dashboard phase, see [ADR 11](adr/0011-budgets-and-dashboard.md)                                                        |
| 14 Oct 2026 | Me       | Section E added for the payday plan and savings goals, see [ADR 12](adr/0012-payday-plan-and-savings-goals.md)                                              |
| 15 Oct 2026 | Me       | Section E tested (batch E), D8 and D9 marked removed with the budgets. No bypass found                                                                      |
| 16 Oct 2026 | Me       | E8 to E12 added for the pending charges, see [ADR 13](adr/0013-pending-charges.md), and tested. No bypass found                                             |
| 22 Oct 2026 | Me       | Section F added for the supply chain and the deploy, see [ADR 14](adr/0014-signed-images-and-a-pull-based-deploy.md), and tested. One finding fixed         |
| 12 Nov 2026 | Me       | Section G added for the ISO 27001 daily message, see [ADR 15](adr/0015-iso-27001-daily-entry.md). G4 is open until I check the entries against the standard |
| 2 Dec 2026  | Me       | Section H drafted for remote access over Tailscale, see [ADR 16](adr/0016-remote-access-over-tailscale.md). Decided, nothing built, every row untested      |

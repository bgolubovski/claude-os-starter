# Production Smoke Test

Run the production health checks and report a pass/fail checklist. Run everything yourself with curl/Bash - never ask the user to run a command.

<!-- Adapt the checks to your project. The pattern: test every discrete,
     high-stakes endpoint that can break silently. Money flows, auth gates,
     and webhooks first. Examples: -->

1. `GET https://{your-domain}/` - expect 200
2. Start a checkout session via the checkout API - expect a live session ID
3. POST an unsigned payload to the payment webhook - expect 400 (signature verification is alive)
4. `GET /admin` unauthenticated - expect 403 or a redirect to login
5. Key pages render (list them) - 200 and non-empty HTML

Report each check with the actual response observed. If anything fails, diagnose before proposing a fix - do not change production code as part of this command.

Run this after every deploy and after any env-var change.

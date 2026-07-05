# Ship

Take the current work from working tree to verified production. The goal: the user never has to ask "did you push?" or "is it deployed?".

1. Show a short summary of what is being shipped (changed files, one-line intent).
2. Commit on the current branch with a clear message. If on a feature branch: push, verify CI is green, then merge to main per the project's flow.
3. Push main and confirm the deploy completed for the right project.
   <!-- Adapt: Vercel/Netlify auto-deploy on push, or your deploy command -->
4. Verify production is actually serving the change (fetch the live URL or check the deployed version). A successful push is not a successful deploy.
5. Check the error tracker for new errors in the minutes after deploy.
   <!-- Adapt: Sentry, logs, or delete if none -->
6. Report: commit hash, CI status, deploy status, production verification, error-tracker status - as a single checklist.

If any step fails, stop and report exactly where and why. Never report shipped without completing step 4.

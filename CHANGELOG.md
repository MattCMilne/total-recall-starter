# Fixes to this kit

Already built your app from an earlier copy? It doesn't update itself. Paste this into Codex or Claude Code, in your project folder:

```
Read https://raw.githubusercontent.com/MattCMilne/total-recall-starter/main/CHANGELOG.md and compare my app with it. Tell me in plain words which fixes I'm missing. Wait for my yes, back up first, then bring in only those fixes and keep everything I've customized. Prove each one works on my real app.
```

## 1.0.1 (December 24, 2026)

**The OK button works again.** When your agent asked permission, tapping Approve or Deny gave an error, and your agent waited until it gave up.

- **Why:** current Hermes only accepts a decision that sends back exactly three things: `request_id`, `execution_generation` and `choice`. It also calls the id `prompt_id` when it asks. The app left out the generation and didn't recognize the new name.
- **The card shows the exact command.** Before, it showed only the reason, so you couldn't see what you were approving.
- **A request that runs out of time says so.** Before, its buttons stayed up and did nothing.
- **Your data is safe.** One column is added to the `approvals` table by itself the next time the app starts. Nothing is removed.
- **Older Hermes versions** get the same answer as before.

Files: `server/hermes.js`, `server/chat.js`, `server/schema.sql`, `public/app.js`, `scripts/mock-hermes.js`, `test/units.test.js`.

**Check it on your real app:** ask your agent to run `python3 -c "print('audit test')"`. If it asks for your OK, the card shows that command. Tap Approve once, and "audit test" comes back. If it never asks, your Hermes is set to decide small things by itself.

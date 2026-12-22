# Agency AI Kit

An insurance agency's AI workspace. Skills live in `.claude/skills/` and are
discovered automatically.

## Two files everything depends on

- `config/agency.json` — **facts.** The only claims allowed on this agency's behalf.
  If it is not in this file, it does not go in a job post, an ad, or an email.
- `BRAND.md` — **voice.** How this agency sounds and the stories it tells.

If either is missing, run the `agency-setup` skill before doing anything else.

## Standing rules

- Never invent an agency fact. A real person's insurance license is on this content.
- Client-facing copy goes through the `compliance` skill before it is sent or published.
- Publishing, sending, or messaging anyone requires explicit approval in the
  conversation. Drafting is not sending.
- Credentials live in `.env` only. Never in `config/agency.json`, `BRAND.md`, or any
  committed file.
- Find files fast: `CODE-MAP.md`.
- Before adding a feature, read `SCOPE.md`. This kit writes things and pushes them
  into tools the agency already pays for. It does not host, syndicate, or store
  candidate data, and those omissions are deliberate.

# Coding rules (Ben, 2026-12-22)

Four working rules for every agent in this repo. They sit below the repo-specific
rules in this file; where one conflicts, the repo-specific rule wins.

1. **Think before you start.** State what you are about to do and what you are
   assuming. If the ask can be read two ways and the wrong one is costly to undo,
   ask. Otherwise pick the likelier reading and say which one you chose.
2. **Keep it simple.** Write the least code that solves the problem. No new
   abstraction, option, or file for a case nobody asked for. If 200 lines can be 50,
   write 50.
3. **Change only what was asked.** No drive-by refactors, reformatting, renames or
   "while I was here" fixes. Mention unrelated problems you notice; do not fix them
   in the same change.
4. **Check your own work.** Define what "done" looks like first, then run it (tests,
   the page, the query) and keep going until it actually passes. Report what you
   verified and what you could not.

# PengPal 朋派: notes for AI coding assistants

PengPal matches first-time visitors to China with a young, English-speaking local host.
This repo is a clickable prototype: plain HTML, CSS and JavaScript in `docs/`, served by
GitHub Pages, with one Supabase table for the parts that are real.

Most of the app is sample data. **Two things are real and must keep working:**
the match request (a traveler's contact and trip dates) and the commitment screen
("This part is real": the $10 deposit question). Real people's answers land in Supabase.

## Files

| Path | What it is |
| --- | --- |
| `docs/index.html` | The page shell and the phone frame |
| `docs/app.js` | Every screen, the app state, and saving to Supabase |
| `docs/hosts-data.js` | Sample hosts, cities, option lists, `REAL_HOSTS_READY` |
| `docs/style.css` | All styles; brand colors are the CSS variables at the top |
| `docs/config.js` | Supabase URL and public anon key |
| `supabase/schema.sql` | Table, cleaning functions, `save_session()`, the `leads` view |

Run it locally: `cd docs && python3 -m http.server 8000`, then open http://localhost:8000.

## 1. Plan before you change behavior

Where a request says nothing, you will make the decision yourself. That is how problems
got in before, so for any change to what the app does (not wording or styling):

1. Write a short plan first: what changes, **which screens it touches**, and the edge cases.
   For PengPal, always check these:
   - The traveler **skipped** the match request (no contact, no dates).
   - The traveler picked **"My dates are flexible"** (no dates).
   - Saved state from an **older version** is in localStorage (new fields are missing).
   - The traveler goes **back** and changes an earlier answer.
   - **Senior** mode (larger text) and a **390 px** phone screen.
2. Wait for me to confirm the plan, then build it.

## 2. Change only what I asked

- Touch only what the request needs. If something else looks wrong, tell me; don't fix it.
- Before you start, say what will **stay the same**.
- When you finish, list every file you changed and what changed in each.

## 3. Don't ask the traveler the same thing twice

Before adding a question, check whether an earlier screen already asked it
(city on onboarding, dates on the match request, a date on booking). Reuse the answer:
show it as a summary with a **Change** button, like the trip line on the commitment screen.

## 4. Data and Supabase

- The front end may only call `save_session()`. The table stays locked
  (row-level security on, all access revoked). Never loosen this.
- `docs/config.js` may only hold the **anon / publishable** key. Never the `service_role` or secret key.
- A contact is saved only when the traveler presses **Send my request**, and later saves must not erase it.
- Keep stored formats stable: dates `YYYY-MM-DD`, months `YYYY-MM`. Changing a format breaks
  the rows already collected.
- New columns: add them to `supabase/schema.sql` so the file can be run again safely, and tell me
  to run it in the Supabase SQL Editor. The live site breaks until I do.
- **When testing, block every request to Supabase** (for example with Playwright's `route`),
  so tests don't add fake rows to real data.

## 5. Look and feel

- Brand colors come from the 朋 logo: `--red` `#E05A37` and `--gold` `#FBAD27`.
  White text and small red text use `--red-strong` (`#BE4C2F`) so they stay readable (4.5:1 or more).
  Use the variables, not new hex codes.
- Check every visual change at a 390 px phone width and in the desktop frame.
- Motion must stop under `prefers-reduced-motion`.

## 6. Done means checked

A change is done when you have:

- opened the changed screens in a real browser, with Supabase blocked, and looked at a screenshot;
- confirmed there are no errors in the console;
- clicked through the whole flow once, from the welcome screen to the review.

Tell me what you checked and what you could not check.

## 7. Git

- Pull first: `git pull` before any change.
- Commits use **my** identity. Check `git log -1 --format='%an <%ae>'` and use that name and email.
  No `Co-Authored-By` lines and no signing with a key that isn't mine
  (GitHub shows those commits as "Unverified").
- Never force-push without asking me. If I agree, use `--force-with-lease`.
- What's in GitHub is what's live. A change that is only on my laptop (like `config.js`)
  does not reach the site until it is committed and pushed.

## 8. How I review your work

Bigger changes get a cold review by a model from another family before I keep them, so write
code and comments that someone with no context can follow.

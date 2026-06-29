# Porch — landing page (validation test)

A single-file landing page (`index.html`). No build, no dependencies. The whole point
is to learn whether people actually want this *before* anyone spends money.

> **"Porch" is a placeholder name.** Find-and-replace it anywhere you like.

## 1. Preview it now
Just open the file in a browser:
```
open index.html
```
The form already "works" in demo mode (shows the confirmation) so you can feel the flow.
It won't *save* emails until you do step 2.

## 2. Make the waitlist actually collect emails (5 min, free)
1. Go to **formspree.io** → create a free account → **New form**.
2. Copy your form ID (looks like `f/abcdwxyz`).
3. In `index.html`, find this line:
   ```html
   action="https://formspree.io/f/YOUR_ID"
   ```
   Replace `YOUR_ID` with yours. Done — submissions now land in your Formspree inbox,
   including the **"would you switch?"** answer.

(Free tier = 50 submissions/month. Plenty to learn from. Netlify Forms or Google
Forms work too if you prefer.)

## 3. Put it on the internet (free)
Drag the folder onto **netlify.com/drop**, or push to GitHub and connect Vercel/
Netlify/GitHub Pages. You'll get a public URL in under a minute.

## 4. What to actually measure (this is the real test)
The page exists to answer two questions cheaply. Watch these, not vanity numbers:

| Signal | What it tells you | Rough "keep going" bar |
|---|---|---|
| **% who pick "I'd switch"** (not just "curious") | Real demand vs. polite interest | Want a clear majority of signups choosing "I'd switch" |
| **Signups from people you *didn't* personally text** | Whether it spreads on its own | Any organic shares at all is a good sign |
| **Replies when you ask "why did you sign up?"** | The actual pain, in their words | Specific, emotional answers > "seems nice" |

Then the harder, more honest test (no landing page needed): **get ~10 friends to
post on *anything* — even a group chat — every day for two weeks.** A friends-only
social app lives or dies on whether a small group stays active when the feed is quiet.
If 10 friends won't, 10 million strangers won't either — and you've learned it for $0.

## 5. Don't take investment until this pulls
Run the cheap test first. Let the "I'd switch" rate and the 2-week engagement decide
whether it's worth real money — not the inspiration. Good intentions + a friend's
check + weak demand = an awkward dinner later.

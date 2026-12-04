# Client kit: from "yes" to a live page

For turning the tuition-centre demo into a real centre's page. Written 4 Dec 2026. Steps that depend on another company's website (Cloudflare) may have moved by the time you use them: if a button has a different name, look for the nearest match.

## Before you build

1. **Money route agreed with your parent.** Don't take a deposit until this is settled.
2. **They've said yes to the offer and paid the deposit.** Your parent confirms it arrived.
3. **You have their details.** Send them this, then wait:

```text
Thanks! To build your page I need:
1. Your centre's name as it should appear, and your logo if you have one
2. The WhatsApp number parents should book on
3. Your classes: level, subject, day, time and seats left (a photo of your timetable is fine)
4. Your fees, or tell me if you'd rather parents ask you
5. Your address or nearest MRT, plus anything parents always ask (class size, make-up classes, how to pay)
6. Your colours, if you have any
I'll send you a preview to check before anything goes live.
```

## Build it (about an hour, my estimate)

1. On GitHub, open this repo, press **Code → Download ZIP**, and unzip it on your computer.
2. Copy the `tuition-centre` folder somewhere else and rename it after the centre, e.g. `apex-education`. Delete `og.png` inside it (that picture is the demo's).
3. Open `index.html` in a plain text editor (VS Code is free; don't use Word or TextEdit).
4. **Part 1 (top of the file, link previews):** change the title, description and og:title/og:description. Delete the `robots` line. Delete the four `og:image` lines (or make a new 1200×630 picture called `og.png`). Leave `og:url` until you know the final link.
5. **Part 2 (the settings block):** set `demo: false`, then fill in everything else from their details. Put **your own** WhatsApp number in `whatsapp` for now, so tests come to you, not them. Set `timetableNote` to "Updated" plus today's date, and the `footer` to something like "© 2027 Centre name".
   - Shortcut: paste Part 2 and their details into free Claude and ask it to fill the block in without changing its format. Check every line yourself afterwards.
6. Double-click `index.html` to open it in your browser. A red box at the top means a typo: it names the line, and the mistake is usually a missing comma or quote just before it.
7. Test the booking button: the message should arrive on your phone.

## For a home tutor instead

Use the `home-tutor` folder. Same steps, different edits in `index.html`:

- **Part 1** (top): same as above.
- **Part 2** (just above `</head>`): `demo: false`, your own number in `whatsapp` for testing, and `subject` set to `'maths'`, `'science'`, `'english'` or `'chinese'`. The page then shows only that subject.
  - `show`: set a section to `false` to hide it and its menu link (`glance`, `about`, `parents`, `rates`, `faq`). Some tutors don't want rates shown.
  - `achievements` and `photos`: optional extra sections. True things only; photos go in the folder (people in photos must agree).
  - Keep it short: tutors told us pages should be simple, with no information overload.
- **Part 3** (search for "PART 3"): in that subject's entry, change the tutor's name, the headline question, the three "how it works" lines, levels, subjects and rates.
- Then every comment marked `EDIT` in the page (search for it): reply time, "At a glance", their bio, rates note, areas, times, FAQ answers and footer.
- Ask them for: their name as parents should see it, subject and levels, areas or online, rates (or whether to hide them), free time slots, a few lines on how they teach and why (their philosophy), any achievements and photos they want shown, and their WhatsApp number.

## Show them a preview

- Go to [Cloudflare Drop](https://www.cloudflare.com/drop/) and drag the folder in. No account needed. You get a live link that **lasts one hour**, so send it when they're free to look ("Here's your preview, the link works for the next hour").
- Collect their changes in one message, fix, and preview again if needed.

## Go live on their own account

The page lives on **their** free Cloudflare account, and they add you as a member. Reasons:

- Cloudflare's terms don't let you sign up on someone else's behalf or sell access to Cloudflare to others, but they do let account owners give other people access ([terms](https://www.cloudflare.com/terms/), sections 2.2.1 and 2.3).
- Account sharing works on every plan, including Free ([members](https://developers.cloudflare.com/fundamentals/get-started/setup/account-setup/manage-account-members)).
- The free plan has unlimited sites and bandwidth ([Pages](https://pages.cloudflare.com/)).
- They own it. If you're busy with exams, their page keeps running. And you never need their password.

Send them this:

```text
To put your page online under your own name (free):
1. Sign up at dash.cloudflare.com with your email and verify it
2. Go to Members, press Invite, and add my email: [your email]
3. Give me a role that can edit Pages, then tell me when it's done
You keep full control and can remove me anytime. I never need your password.
```

Then:

1. Accept the invite in your email, open their account, go to **Workers & Pages → Create → Pages → Upload assets** ([guide](https://developers.cloudflare.com/pages/get-started/direct-upload/)).
2. Name the project after the centre. That becomes their address, e.g. `apex-education.pages.dev`.
3. Put **their** WhatsApp number in `whatsapp`, put the real link in `og:url`, then drag the folder in and deploy.
4. Open the live link on your phone. Tap a booking button and check it opens a chat with **their** number, but don't press send.
5. Send them the link. Once they're happy, they pay the rest.
6. They paste the link into their Google Business Profile (Website field) and their Instagram bio themselves. Never log into their accounts.

**If they won't make an account:** guide them through it on a call. They must do the sign-up themselves. Hosting a paying client's page in your own account is a grey area under those terms, so avoid it.

## After

- **Keep a copy** of every finished folder in a private GitHub repo (e.g. `client-pages`), never in this public one. Cloudflare can end free services at its own discretion (terms, section 8), and with a copy you can put a page back up anywhere in minutes.
- **Changes:** they WhatsApp you what changed. You edit the settings, then in their Cloudflare project upload the folder again as a new deployment. Same link, new content. Charge per change as agreed.
- **Their own domain** (e.g. apexeducation.com.sg) is optional and theirs to buy, in their name. Connecting it is a later step you guide them through; never ask for their domain password.

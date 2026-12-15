# flagstaff-partners.com

The public website for Flagstaff Partners. Plain HTML/CSS, hosted on **Netlify**, code stored on
**GitHub** (organization: `FlagstaffPartners1`). The domain is registered at **GoDaddy**, which also
holds the DNS records that run company email (Microsoft 365).

## First-time setup (new editors start here)

Everything happens in your web browser; nothing to install, and any computer works.

1. **Accept your invitation** to the `FlagstaffPartners1` organization on GitHub (check your email,
   or go to github.com/orgs/FlagstaffPartners1/invitation). If you're reading this on GitHub,
   you've likely done this already.
2. **Make sure your Claude account includes Claude Code.** Not sure? Ask Madeline.
3. **Go to claude.ai/code** and connect your GitHub account when asked. On GitHub's screen, choose
   **FlagstaffPartners1**. If it says **Request** instead of **Install** or **Authorize**, click it
   and let Madeline know: she approves it once, and you're in.
4. **Pick this repository** (`FlagstaffPartners1/flagstaff-website`) and paste this as your first
   message:

   > I'm a new editor on the Flagstaff Partners website. Please read CLAUDE.md and README.md, explain
   > in two or three sentences how making a change works, then walk me through a small practice change.

That's it. From then on, just tell Claude what you want changed.

## How to make a change (no coding needed)

1. Go to **claude.ai/code** and make sure you're signed in. Pick this repository
   (`FlagstaffPartners1/flagstaff-website`).
2. Tell Claude what you want in plain English. For example:
   *"On the Team page, update Max's bio to: …"* or *"Add a new operating partner, Sarah Lee, with this
   bio and this photo."*
3. Claude makes the change and opens a **pull request** (a proposed change, not yet live).
   It gives you two links: a **preview** and the **pull request**.
4. Open the **preview** link: that's exactly what the site will look like with your change. It takes
   about a minute to be ready; if you see "not found," wait a moment and refresh.
   (The preview link is also on the pull request page, under the checks, as "Deploy Preview ready.")
5. Looks right? Click the green **Merge pull request** button, then **Confirm merge**.
   The live site updates within about a minute.
   Not right? Tell Claude what to fix; the preview refreshes on its own.

Nothing is public until you click Merge.

## How to undo a change

**Quickest:** log in to Netlify → the site → **Deploys** → click the last good deploy →
**Publish deploy**. The site rolls back instantly. Then ask Claude to properly revert the change in
GitHub so the next update doesn't bring the problem back.

## Don't touch without Madeline

- **GoDaddy DNS settings.** Company email depends on records there.
- **Netlify domain settings** and `netlify.toml`.

## Who to call

Madeline Ryerson set this up and can help with anything here.
Logins for GitHub, Netlify and GoDaddy are in the firm's password manager, not in this repository.

## For Claude

See `CLAUDE.md` for how changes must be made.

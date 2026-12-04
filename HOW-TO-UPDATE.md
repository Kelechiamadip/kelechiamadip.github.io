# Your website: how to update it and put it online

## What's in the folder

Everything sits in one folder, with no subfolders:

- `index.html` is the whole website: design and all your content.
- `kelechi-amadi.jpg` is your round profile photo.
- `compost-site-march-2026.jpg` is the cover banner at the top.
- `compost-site-january-2026.jpg` is the photo beside your thesis write-up.
- `Kelechi_Amadi_CV.pdf` is the CV behind the "Download CV" buttons.
- `HOW-TO-UPDATE.md` is this guide. It stays on your computer.

Visitors can switch between light and dark mode with the button at the top right.

## Editing your content

All your text sits in one block inside `index.html`. Open the file in any text editor. VS Code is free, or you can edit straight on GitHub once the site is online. Search for:

```
YOUR CONTENT LIVES HERE
```

Everything below that line, down to the closing `};`, is your content. You never need to touch the design code.

**Three rules:**
1. Only change text inside the quotes `"like this"`.
2. Every item ends with a comma `,`.
3. To add an item, copy an existing one, paste it below, and change the text.

If the page ever shows an orange bar saying "The content block has a typo", look at the last thing you changed. It's almost always a missing comma, quote or bracket.

### Common updates

**Add a new paper**: copy this into `publications: [` (the newest can go first, the site sorts by year anyway):

```js
{ type: "Paper", year: 2027, authors: "Amadi, K., B. A. Snyder, and A. R. VandeVoort",
  title: "Your paper title",
  venue: "Journal name", details: "12, no. 3: 45–60", doi: "10.xxxx/xxxxx",
  summary: "One or two plain sentences on what you found.",
  links: [] },
```

Use `type: "Poster"`, `"Talk"` or `"Preprint"` for other kinds. For a submitted manuscript use `type: "Under review"`: the site then shows "In review" instead of a year and leaves out the journal. When it's accepted, change the type to `"Paper"` and fill in the year, journal and DOI. A new filter button for that type appears on its own. Your name shows in bold automatically wherever `K. Amadi` appears in the author list.

**Add news**: put a new line at the top of `news: [`:

```js
{ when: "May 2027", text: "Presented my compost warming results at ESA." },
```

This fills the **News updates** section. Keep four to six items and delete the oldest. An old news list makes a site look abandoned.

**Move a project from ongoing to past**: when your thesis is finished, copy it as a new card into `items: [` inside `past:` (same shape as the other cards), then put your next project in `ongoing:`.

**Add a past project**: copy any card inside `past: { items: [`. Its `group` decides which filter it sits under: `"gcsu"`, `"course"` or `"ng"`. Change `start:` to pick which filter shows first (`"All"` shows everything).

**Change the photo beside your thesis**: put the new photo in the same folder as `index.html`, then set `image: "your-photo.jpg",` inside `ongoing:`. Write a short `imageAlt` (what the photo shows, for screen readers) and an `imageCaption`.

**Update your CV** (no code needed): edit your CV in Word, save it as a PDF, and name it exactly `Kelechi_Amadi_CV.pdf`. Upload it in place of the old one; on GitHub that's **Add file → Upload files**, which overwrites a file with the same name. Every "Download CV" button now gives the new version. If a visitor still sees the old one, a refresh fixes it.

**Change your profile photo**: save the new photo as `kelechi-amadi.jpg`, replacing the old one. It shows in the circle; keep your face near the top.

**Change the cover banner**: put a wide photo in the same folder and set `cover: "your-photo.jpg",` in `profile`. Landscape photos work best.

**Change your ongoing research text**: edit `ongoing:`. Change the title, the two paragraphs in `text`, or the `tags`.

**Last updated date**: change `updated: "December 2026",` each time you edit. It shows in the footer.

## Putting it online for free (GitHub Pages)

1. Make a free account at github.com. Pick your username carefully, because it becomes part of your address.
2. Click **New repository**. Name it exactly `yourusername.github.io` (with your real username), set it to **Public**, and create it.
3. Click **Add file → Upload files**. Select these five files together and drag them in: `index.html`, `Kelechi_Amadi_CV.pdf`, `kelechi-amadi.jpg`, `compost-site-march-2026.jpg` and `compost-site-january-2026.jpg`. Then click **Commit changes**. Afterwards, the repository's main page should list all five files at the top level, not inside a folder. File names must match exactly, including lower-case letters.
4. Go to **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, then branch **main** and folder **/ (root)**. Save.
5. After a minute or two your site is live at `https://yourusername.github.io`.

**Your own domain (optional, small yearly fee):** buy a name like `kelechiamadi.com` from any domain registrar. Then enter it under **Settings → Pages → Custom domain** and follow GitHub's instructions for pointing the domain at your site. The address stays yours when you change universities.

## Updating it later

On GitHub, open `index.html`, click the pencil icon, make your change, and click **Commit changes**. The live site updates within a minute or two. To add or replace photos, use **Add file → Upload files** on the repository's main page, so they sit next to `index.html`.

## Two things to keep off the public site

- **Your phone number.** Public numbers attract spam calls. Your emails are already there.
- **Unpublished results** your advisors haven't cleared. Describe the questions you're asking instead, as the site does now.

# Nisarg Foundation • GitHub Pages

This folder is a ready-to-publish bilingual demo. The website includes sample projects, generated illustrations, fictional profiles, proposed facilities and example figures. Replace these with approved material before promoting it as a live fundraising site.

## Publish the website

1. Extract the ZIP. Open the folder containing `index.html`, `site.js`, `config.js`, `images`, `fonts`, `en` and `hi`.
2. On GitHub, create a **public** repository, for example `nisarg-foundation`. For a new repository, choose the link to upload existing files. In an existing repository, choose **Add file → Upload files**.
3. Drag the extracted contents into the upload area, keeping the folders intact. Check that `index.html` is at the top level. Commit to `main`. A ZIP alone will not open as a website.
4. Go to **Settings → Pages → Build and deployment → Source → Deploy from a branch**. Select **main** and **/(root)**, then **Save**.
5. After deployment completes, open **Settings → Pages → Visit site**. For the example repository the address is `https://YOUR-USERNAME.github.io/nisarg-foundation/`. For a repository named `YOUR-USERNAME.github.io`, the site opens at the domain root.
6. Open the Hindi switch, play the film, try a funding enquiry, change the financial year and download a report. Use the GitHub Pages URL when sharing.

All page and media references are relative. The project folder can have a different name. The optional hidden `.nojekyll` file skips Jekyll. The public files also use ordinary names for browser uploads that omit hidden files.

## Contact and donations

The default form prepares a downloadable text file on the visitor's device. It sends nothing. To receive enquiries through a visitor’s email app, edit `config.js` on GitHub and set `email` to your official public address. Commit the change. Visitors review the draft and press Send in their email app. Optional `phone` and `whatsapp` values enable contact links. Use international digits with the country code for WhatsApp.

Keep only public values in this repository. For private storage, publishing drafts, upload management, follow-up notes and activity totals, run the optional service from the separate source package. Set `backendOrigin` to its HTTPS origin following that package's README. The static copy is independent of the original private demo. Real payments, recurring debits and automatic email delivery are outside this demo.

## Content and media

- Edit the English and Hindi text in `content.js` together. Leave the opening assignment, quotes, punctuation, section IDs and data types intact. Keep at least one entry in each list and exactly four metrics. The browser uses this file for the interactive page. Rebuild with the developer package to regenerate the pre-rendered HTML for search engines and visitors without JavaScript.
- Replace images inside `images/` using the existing names. Replace `nisarg.mp4` together with both `film-*.vtt` caption files. Fonts, the illustrated campus and photo film are bundled. Google Maps and external directions require internet access.
- To provide approved reports, add files to a folder such as `reports/` and use paths like `reports/annual-en.pdf` in the report fields. Until then the site generates printable HTML reports from the demo data.
- Change `place` and `map` when the campus is confirmed. Depalpur is a proposed locality.
- After any edits, use the Pages URL in a fresh browser tab and check both languages.

[GitHub Pages setup guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

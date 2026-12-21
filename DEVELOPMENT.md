# Engineering notes

Work on `development` and review the temporary VM preview with Krish before merging into `main`. Use the KrishPAdmin account for commits and pushes. Preserve the domain in `CNAME`.

## Site structure

- `index.html` contains the page content, desktop links, mobile menu, social sidebar and footer. The scrollbar picker uses the section links in the mobile menu.
- `css/base.css` and `css/navigation.css` follow the portfolio’s Manrope typography, neon green accents, geometric background and LimeK watermark. Keep the common styles and links aligned across the five companion sites.
- Page styles live in `css/notes.css`. Navigation and scroll behavior live in `js/navigation.js`.
- The site runs independently on GitHub Pages. No build step is required. Serve over HTTP for JavaScript modules.

## Review

Try a course code with and without spaces, filter by year and reset the search. Check the local formula sheets and course PDFs. Keep `js/notes.js` and `css/notes.css` aligned with Tutoring. Preserve author credit.

Check mobile and desktop widths, navigation, keyboard focus, social links and the back-to-top control. Keep preview addresses out of committed files. Production links use the sites’ custom domains.

## Domain check

The custom domain is [notes.krishadmin.com](https://notes.krishadmin.com/). On December 21, 2026, the repository CNAME and GitHub Pages domain matched. Pages served the root of `main`. DNS resolved, HTTP redirected to HTTPS, and the HTTPS page returned the expected site. Recheck after release.

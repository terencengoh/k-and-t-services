# K&T Services website

Static site for K&T Services LLC, Terence Ngoh's small-business practice. The public pages cover website design, marketing consulting, and business management consulting for small businesses across the United States. The practice is remote-first. No street address is published.

## Pages

- `index.html` — Home, with services, how the work proceeds, service area, and questions
- `services.html` — Website design, marketing consulting, and business management consulting
- `about.html` — Terence Ngoh and the way the work is done
- `contact.html` — Phone, email, and inquiry form
- `thank-you.html` — Confirmation page after a form submission (not indexed)
- `404.html` — Missing-page message for GitHub Pages

## Local preview

From this directory:

```bash
python3 -m http.server 8080
```

Then open [http://localhost:8080](http://localhost:8080).

## GitHub Pages

Publish from the repository root. In the GitHub repo, enable Pages (Deploy from a branch, folder `/`). The included `.nojekyll` file stops Jekyll from processing the files.

The contact form posts to [FormSubmit](https://formsubmit.co/) at `terencenjeck52@gmail.com`. After the first submission, FormSubmit sends a one-time activation email to that inbox. Confirm that email or submissions will not be delivered. The contact page also has a direct email link.

The form’s hidden `_next` field returns visitors to `https://terencengoh.github.io/k-and-t-services/thank-you.html`.

`sitemap.xml` lists the public pages. `robots.txt` points at that sitemap. On this GitHub Pages project site, that file is served at `https://terencengoh.github.io/k-and-t-services/robots.txt`, not at the domain root (`https://terencengoh.github.io/robots.txt`). Google only reads a host’s root `robots.txt`, so submit the sitemap URL directly in Google Search Console.

## Owner TODOs

These are marked in HTML comments on the pages as well. Do not invent them into the public copy until they are confirmed.

Confirmed: the business phone is `(202) 821-8165`. Terence Ngoh’s About-page biography is also confirmed: SAFe Agilist, Certified ScrumMaster (CSM), a Bachelor of Science in Computer Science from the University of Buea, more than six years as a Scrum Master and in Agile delivery, and delivery work with Costco, CAVA, U.N. Bank, and CVS Health. Spell the bank exactly `U.N. Bank`.

1. Confirm that `terencenjeck52@gmail.com` is the inbox that should be public. It is a personal Gmail. Replace it in the footer, contact page, form `action`, and structured data if a business address should be used instead.
2. Activate FormSubmit from the confirmation email, or the contact form will not deliver messages. The mailto link still works without that step.
3. Confirm [the Facebook profile](https://www.facebook.com/profile.php?id=61582597083300) is the official page. Do not link `ktechservces.com`. That domain is listed on the Facebook page and looks like a typo.
4. Add a street address only if one should be published. The site lists service areas and does not list a street.
5. Add prices, hours, or testimonials only when you have the real wording. Do not add client or employer names beyond Costco, CAVA, U.N. Bank, and CVS Health unless Terence confirms them.

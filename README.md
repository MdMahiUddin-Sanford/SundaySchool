# MCCSD - Sunday School

Website for MCCSD - Sunday School, hosted on GitHub Pages. The home page lists resources for teachers and volunteers: trainings, learning materials, and more to come.

## Files

| File | Purpose |
|---|---|
| `index.html` | Home page. Shows the school name and a **Resources** list of cards. |
| `safety-training.html` | Armed Intruder Safety Training course. |
| `README.md` | This file. |

## Home page (`index.html`)

- Header: **MCCSD - Sunday School**
- **Resources** list. Each resource is one card (`<a class="item">`) inside the `.list` section.
- Footer: **© year MCCSD - Sunday School** (the year updates automatically).

### Add a new resource

1. Add the new page (for example `learning-materials.html`) to the repository root.
2. In `index.html`, copy an existing `<a class="item">...</a>` card inside `.list`.
3. Change its `href`, title (`<h3>`), and short description (`<p>`). Change the icon `<svg>` if you like.
4. Optionally add a Home link back to `index.html` in the new page's header.

## Resource: Armed Intruder Safety Training (`safety-training.html`)

A mobile-friendly course for MCCSD - Sunday School teachers and volunteers on responding to an armed intruder emergency.

- Asks for the participant's name first
- 9 short illustrated lessons (basic to intermediate)
- A quiz with 10 questions drawn at random from a bank of 39, with answer choices shuffled
- Uses the **Run, Hide, Fight** model, adapted from the "Responding to an Armed Intruder" lesson (sm-5746EN)
- Uses the **Standard Response Protocol (SRP)** vocabulary (Hold, Secure, Lockdown, Evacuate, Shelter) used by Sioux Falls and South Dakota schools
- **80% (8/10) to pass**, then the participant can download a certificate, signed by the Imam (Dr. Ahmed Abdalla) and the Principal (Hajja Fatima), as a **PDF** or **JPG**
- Emphasizes calling **911 as soon as it is safe**
- A **Home** button in the header returns to `index.html`

There are no external libraries, fonts, or images. Everything, including the certificate and PDF generation, is in `safety-training.html`, so it loads quickly on phones and works offline once opened.

### Customize the training

- **Lessons:** edit the `LESSONS` array in `safety-training.html`.
- **Questions:** edit the `BANK` array. The **first** answer in each `a:` list is the correct one; the page shuffles the choices on screen. Keep the answer choices about the same length so the correct one isn't easy to spot.
- **Passing score / number of questions:** change `PASS_PCT` and `NUM_Q`.
- **Certificate wording / signers:** edit `drawCertificate()` in `safety-training.html`.

## Publish with GitHub Pages

1. Create a GitHub repository and add `index.html`, `safety-training.html`, and this README to the root.
2. In the repo, go to **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
4. After a minute, the site is available at `https://<your-username>.github.io/<repo-name>/`. The home page opens first.

## Disclaimer

The safety training is for awareness only. It does not replace MCCSD - Sunday School's emergency procedures or hands-on drills with administrators and local law enforcement.

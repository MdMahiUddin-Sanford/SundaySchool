# MCCSD - Sunday School: Teacher & Volunteer Training

## Files

- `index.html`: home page that lists available resources (trainings, learning materials, and more). Add a new card in the `.list` section when you add more pages.
- `safety-training.html`: Armed Intruder Safety Training.

## Armed Intruder Safety Training

A mobile-friendly training course for MCCSD - Sunday School teachers and volunteers (elementary-age students) on responding to an armed intruder emergency.

- Asks for the participant's name first
- 9 short illustrated lessons (basic to intermediate)
- A quiz with 10 questions drawn at random from a bank of 39, with answer choices shuffled
- Uses the **Run, Hide, Fight** model, adapted for elementary classrooms from the "Responding to an Armed Intruder" lesson (sm-5746EN)
- Uses the **Standard Response Protocol (SRP)** vocabulary (Hold, Secure, Lockdown, Evacuate, Shelter) used by Sioux Falls and South Dakota schools
- **80% (8/10) to pass**, then the participant can download a certificate, signed by the Imam (Dr. Ahmed Abdalla) and the Principal (Hajja Fatima), as a **PDF** or **JPG**
- Emphasizes calling **911 as soon as it is safe**

There are no external libraries, fonts, or images. Everything, including the certificate and PDF generation, is in `safety-training.html`, so it loads quickly on phones and works offline once opened.

## Publish with GitHub Pages

1. Create a GitHub repository and add `index.html`, `safety-training.html`, and this README to the root.
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
4. After a minute, the site is available at `https://<your-username>.github.io/<repo-name>/`.

## Customize

- **Lessons:** edit the `LESSONS` array in `safety-training.html`.
- **Questions:** edit the `BANK` array. The **first** answer in each `a:` list is the correct one; the page shuffles the choices on screen. Keep the answer choices about the same length so the correct one isn't easy to spot.
- **Passing score / number of questions:** change `PASS_PCT` and `NUM_Q`.
- **Certificate wording / signers:** edit `drawCertificate()` in `safety-training.html`.

## Disclaimer

This course is for awareness only. It does not replace MCCSD - Sunday School's emergency procedures or hands-on drills with administrators and local law enforcement.

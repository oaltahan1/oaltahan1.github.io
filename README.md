# Omar Altahan · Engineering portfolio

Website for Omar Altahan, Biomedical Engineering (Co-op) at the University of Guelph.

## Editing the site

- Edit `index.html` for the landing page, project cards, skills, experience, credentials and contact details.
- Edit `projects.html` for project case studies. For a new project, add a card on the landing page and link it to the new section ID.
- Edit `styles.css` for layout, typography and colours. For a visible style update, change the stylesheet’s `?v=` value in both HTML pages so browsers load the new file. Keep image and video filenames lowercase, with hyphens between words.
- Add replacement images alongside the HTML. Update the image paths, width, height, alternative text and captions in the relevant page.
- To replace the portfolio PDF, use the existing filename or update the download link on the landing page.

## Preview and publish

From this directory, run `python3 -m http.server 8000` and open `http://localhost:8000`. There are no dependencies or build steps.

GitHub Pages serves the root of the `main` branch. Commit edits to `main` and check the newest Pages deployment under **Actions** before sharing the updated site.

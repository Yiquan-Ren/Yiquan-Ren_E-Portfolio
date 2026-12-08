# Yiquan's GitHub Pages E-Portfolio

A responsive, multi-page technical writing portfolio built with plain HTML, CSS, and JavaScript.

## 1. Open in VS Code

1. Download and extract this project folder.
2. Open VS Code.
3. Choose **File → Open Folder** and select `yiquan-eportfolio`.
4. Recommended: install the **Live Server** extension.
5. Right-click `index.html` and choose **Open with Live Server** to preview locally.

You can also open `index.html` directly in a browser, but Live Server makes it easier to test navigation and relative paths.

## 2. Before publishing: personalize the content

Search the project for square-bracket placeholders such as `[YOUR PROFESSIONAL EMAIL]` and `[ADD COURSE / SEMESTER]`.

Important edits:

- `index.html`: update the introductory paragraph if you want a different personal positioning.
- `about.html`: add your own story and replace the portrait placeholder if desired.
- `resume.html`: verify your degree title, expected graduation date, email, dates, and every experience bullet. The resume intentionally excludes home address and phone number.
- `writing/definition.html`: paste the complete Technical Definition and Description assignment into the Full Sample section.
- `writing/instructions.html`: paste the complete Instruction Set into the Full Sample section.
- `writing/sample-03.html`: replace the example project with a substantial writing sample or project from another course.
- `writing/sample-04.html`: add the written project material from Health Informatics & AI, or choose another substantial sample.
- Revise each reflection so it accurately describes your own process, choices, challenges, and learning.

**Important course requirement:** the full text of the Technical Definition and Instruction Set must appear on the webpages. A PDF download link alone does not satisfy the assignment.

## 3. Add images and documents

Put images in `assets/images/` and reference them with relative paths.

Example from a root-level page:

```html
<img src="assets/images/project-screenshot.png" alt="Screenshot of the project interface">
```

Example from a page inside `writing/`:

```html
<img src="../assets/images/project-screenshot.png" alt="Screenshot of the project interface">
```

If you add a resume PDF, place it at:

`assets/documents/resume.pdf`

Only use visuals you own or have permission to use. Credit outside sources near the image. Add meaningful `alt` text to informative images.

## 4. Publish with GitHub Pages

1. Create a **public** repository named exactly `YOUR-GITHUB-USERNAME.github.io`.
2. Upload the contents of this project folder to the repository root. Do not upload the outer ZIP file as your site.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose branch `main` and folder `/ (root)`, then save.
6. Wait for the deployment to finish. Your site will be at:

   `https://YOUR-GITHUB-USERNAME.github.io/`

## 5. Update the live site

After editing and saving files in VS Code:

```bash
git add .
git commit -m "Update e-portfolio"
git push
```

GitHub Pages will rebuild the site from the published branch.

## 6. Final quality check

- Test every navigation link and every image.
- Test at desktop and mobile widths.
- Check spelling, grammar, headings, and page titles.
- Confirm that the four samples each have a reflection of about 100–200 words.
- Confirm that both required assignments are displayed as text on their own pages.
- Confirm that the resume contains your email but no address or phone number.
- Remove all instructional placeholders and editor notes before submission.
- Check that all external visuals have source credits.
- Remember that a GitHub Pages site is publicly accessible. Do not publish private or identifying information about research participants or teammates without permission.

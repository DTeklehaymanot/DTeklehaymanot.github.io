# Dawit’s portfolio

A three-page portfolio for GitHub Pages, with all styling included inside each HTML file. No installation, dependencies, or build step required.

## Files

- `index.html`: Home, introduction, about, and interests.
- `projects.html`: Projects and the planned winter project.
- `contact.html`: Email, LinkedIn, and GitHub.

## Preview

Unzip the full package and open `index.html` in a browser. Keep all three HTML files in the same folder so the navigation works.

## Publish or update GitHub Pages

1. Sign in to GitHub as `DTeklehaymanot`.
2. Open your public `DTeklehaymanot.github.io` repository, or create it if it does not exist.
3. Upload **all three HTML files** into the repository root, replacing the previous `index.html`. Do not upload only the ZIP or put the files inside an extra folder. You may also upload this README.
4. Commit the changes to `main`.
5. If Pages is not configured yet, open **Settings → Pages**, choose **Deploy from a branch**, then select `main` and `/ (root)` and save.
6. After deployment, open https://dteklehaymanot.github.io/ . Projects and Contact now open separate pages.

## Personalize

- Update your introduction and interests in `index.html`.
- Add actual projects, your contributions, results, and demo/repository links in `projects.html`. The winter project is currently marked as Planning.
- Update email and social links in `contact.html`.
- Confirm https://www.linkedin.com/in/dteklehaymanot/ opens your profile before publishing.
- To add a résumé button on Home, upload `resume.pdf` alongside the HTML files and change `const resumeUrl = '';` at the bottom of `index.html` to `const resumeUrl = './resume.pdf';`.
- To change colors or shared styling, update the CSS near the top of all three HTML files.

Navigation uses relative links, so it also works in a GitHub Pages project repository. All three pages work without JavaScript; the optional Home résumé button and automatic footer year use JavaScript. No third-party assets or tracking are included.

# Siyao Liu / 刘思遥 Academic CV website

This package contains two separate static CV pages for GitHub Pages:

- `index.html` — English academic CV
- `zh.html` — 中文学术简历
- `.nojekyll` — prevents GitHub Pages from applying Jekyll processing

The Minzu University of China wordmark is embedded directly inside each HTML file as a data URI, so there is no separate logo image file to upload and no image path to break.

## GitHub Pages upload

1. Create or open the repository that will host the CV website.
2. Upload the files in this folder directly to the repository root:
   - `index.html`
   - `zh.html`
   - `.nojekyll`
   - `README_deployment.md` (optional)
3. Do not upload the zip file itself.
4. Do not upload the whole folder as a nested directory.
5. In `Settings → Pages`, use:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/ (root)`

If the repository is `siyao-liu.github.io`, the English page will be:

```text
https://siyao-liu.github.io/
```

The Chinese page will be:

```text
https://siyao-liu.github.io/zh.html
```

## Updating content later

For small changes, edit `index.html` or `zh.html` directly in GitHub and commit.
For larger CV updates, regenerate both HTML files from the updated CV documents and upload them with the same filenames. Keeping filenames unchanged preserves existing links.

# Loomform

[Open Loomform in your browser](https://hiyngit.github.io/Loomform/) · [Explore the weaving gallery](https://hiyngit.github.io/Loomform/#rug-gallery)

Design a geometric rug, turn a photo into an editable weaving chart, and follow a row-by-row plan. The weaving guide includes a photo gallery with object records and image credits.

## Run locally

Clone this repository or choose **Code → Download ZIP** and extract the archive. Open **Loomform.html** in a browser. The studio and gallery work offline without a build step. External reference links require internet access.

## Try one correction

1. Choose **Rug photo**, select **Loomform-practice.png** and choose **Use weaving pattern**. The example is a synthetic rendering.
2. Open **Edit grid cells**, sample the photo with **Eyedropper** and paint one cell of a different color.
3. Apply edits, save the project, reopen its JSON and check the correction in **Weaving plan** and the exported CSV. Saved projects can contain a cropped reference image.

## Continue development

Open **Loomform-Handoff.html** locally for the design history, screenshots, code map, test checklist and next steps. Its embedded downloads are snapshots of the original handoff. Use the top-level **Loomform.html** as the working source for changes. It contains the CSS, JavaScript and embedded gallery data. Avoid reformatting large image strings.

Work on a branch, run the handoff checklist, and include the results and any limitations in your pull request. Check a physical swatch before relying on material estimates. Preserve image credits, licenses and attribution details in the gallery. Generated studies do not establish Diné authorship.

## Automatic publishing

Every push to `main`, including a merged pull request, starts [Publish Loomform](https://github.com/hiyngit/Loomform/actions/workflows/publish.yml). The workflow copies the latest standalone `Loomform.html` to `index.html` on `gh-pages` and checks that GitHub Pages builds that revision. The handoff and practice image stay on `main`. Keep the studio self-contained and make changes on `main` through a tested pull request.

If a deployment fails, check the workflow logs and use **Run workflow** on `main` to retry. To undo an application change, revert it on `main` and push the revert.

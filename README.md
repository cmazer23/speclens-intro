# Publish the SpecLens introduction

This folder contains a static product introduction, not the AI application. SpecLens is developed by Mazton, with team members Charles Mazick and Zander Poston. The introduction includes reviewer feedback, development improvements, and the current 50 MB per-file upload limit.

## Upload these files

- index.html
- sample-report.html
- assets/speclens-comparison.png (keep it inside assets)
- README.md (optional)

The screenshot shows the actual prototype interface rendering the saved Clemson test response. It was captured without sending another inference request. The sample report is unverified model output from public document excerpts, not a real approved project submission. Benefits have not been validated. Comparison history is not implemented and is not advertised as a working feature.

## Publish yourself on GitHub Pages

1. Sign in to your GitHub account with a verified email.
2. Create a public repository, for example speclens-intro.
3. Choose Add file > Upload files. Upload the CONTENTS of this folder, not the outer folder or ZIP. index.html must be at the repository root. Preserve assets/speclens-comparison.png.
4. Commit the upload to main.
5. Open repository Settings > Pages. Choose Deploy from a branch, branch main, folder /(root), then Save. Leave Custom domain empty.
6. Wait for the Pages deployment to succeed under Actions, then open Settings > Pages > Visit site.
7. Open that live website in a private window and on a phone. Check View demo preview, the image, and Read the saved sample report.

Use the resulting github.io website URL for sharing, not the GitHub repository URL or a file:/// or localhost URL. Pages displays the introduction; it does not run the Python backend.

Only publish the files listed above. Do not upload the full SpecLens project, .env, API keys, source documents, or Python scripts.

## Still requires your classmate

Ask a classmate to identify the intended user, the task, and the next action without explanation. Ask for one specific observation, then make one improvement. Do not claim this peer review is complete before it happens.

Submission: your live website URL, one screenshot, and a true sentence about the peer-review change.

Sentence template: After a classmate noted [actual observation], I changed [actual revision] so that [reason].

## Local checks

Local desktop/mobile and link checks are recorded during preparation. Public-link access and peer review remain incomplete until you publish and receive feedback. This package has not been published by the assistant.

Verified during preparation: 1440 px desktop and 390 px mobile layouts had no horizontal overflow; the screenshot loaded; preview and sample-report links opened. These local checks do not replace post-publication checks.

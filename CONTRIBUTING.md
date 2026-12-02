# Contribute to Walkthrough Core

Core turns a browser recording into the steps people click in the inspector, the layers they edit, and the evidence they give their agent. Changes here affect those product surfaces.

Run `bun install` and `bun test src` from this package. Tests use synthetic pages and recordings; no workspace account or API key is needed. Please reduce a capture problem to a small example rather than attaching a private recording.

## Pick a starter issue

- [Name icon buttons from accessible text](https://github.com/walkthrough-design/walkthrough-core/issues/1) has a PR in review. Check the issue before starting.
- [Name captured components from nested headings](https://github.com/walkthrough-design/walkthrough-core/issues/3) starts in the component capture code.
- [Keep separate clicks with the same timeline timestamp](https://github.com/walkthrough-design/walkthrough-core/issues/4) starts in the timeline builder.

Use the linked issue's synthetic reproduction and pick one behaviour to fix.

## How a change reaches the app

1. Add a regression test and show the current and expected output. Run `bun install --frozen-lockfile` and `bun test src`. Run the synthetic CLI example in the README. The public Core workflow runs these checks before merge.
2. The maintainer reviews compatibility with stored recordings and checks what gets captured or exported. After merge, the exact public `main` commit becomes the adoption candidate. A package release is a separate step.
3. The app maintainer reviews a patch from the previously pinned public commit to the new one. The app copies only approved source and synthetic fixture changes and checks any app-specific overlap by hand. The app runs the shared suite and relevant integration checks before it accepts the new commit.
4. The app records the adopted public SHA and credits the contributor in the release notes when the change ships. A public merge does not automatically change the live app.

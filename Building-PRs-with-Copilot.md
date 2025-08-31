# Building PRs
Here are some helpful notes and learnings from working with copilot.

- Any resources or documentation (including github's documentation) must be added to the repository allowlist for copilot to access it.
- Dependencies like stylesheets and external icons need to be included too.
- Setting up development environments is hard for AI, and they like to change versions during setup. We use [copilot-setup-steps.yml](https://github.com/ChaelCodes/MeetAnotherDay/blob/main/.github/workflows/copilot-setup-steps.yml) to avoid that.
- You have to @copilot for it to start working, but it does not keep the context of the comment that summoned it. It just looks at the most recent comments on the PR. It does not see comments on CodeQL code reviews.
- You cannot add it to a PR, it has to create the PR.
- We use [copilot-instructions](https://github.com/ChaelCodes/MeetAnotherDay/blob/main/.github/copilot-instructions.md), I'm not sure how effective these are. I never see them come up in the logs.
- The commits are messy, the branch names suck, and they don't use my PR template. Just squash all the commits.

# Code Reviews
Copilot will come up with something to say, even if the PR is perfectly fine.
I recommend using it to identify issues, but often it suggests the wrong fix.

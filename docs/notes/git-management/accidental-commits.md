First, look closely at your terminal output—you caught something important:

You were actually on branch phase0-planning ([phase0-planning 8e3f49d]), not main, and git push origin main failed because your local main was behind origin/main (fetch first), not because branch protection blocked it. Once you merge your PR from phase0-branch-protection on GitHub, verify that pushing a test commit directly to an up-to-date local main fails with a protected branch error (GH006: Protected branch update failed) so you have real proof.

Here is how your answers hold up:

Moving accidental commits off local main: Incomplete. "Removing cached commits" is vague—the exact sequence is:

Bash
git branch feature-name      # copy the current main pointer (with your new commits) to a new branch
git reset --hard origin/main # rewind local main back to match remote main
git checkout feature-name    # switch to the new branch to push and open a PR

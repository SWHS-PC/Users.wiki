This page describes the workflow you go to any time you want to make changes and
get them into GIT. This assumes you've already cloned the repository, as described
in [Getting Started](Getting-Started).

The [Getting Started](Getting-Started) page walks through this process using the
example of creating your first program. This page is intended mainly as a quick
references, and doesn't repeat all the explanations in Getting Started.

Short version:
1. Create a topic branch.
2. Make changes locally.
3. Commit changes locally (git add and git commit).
4. Push changes to the remote repository (git push).
5. Repeat steps 2-3 or 2-4 as many times as you want.
6. Create a pull request.
7. Optionally make changes based on feedback (and commit and push).
8. Merge the pull request.

## Creating the topic branch

  cd g:\GitHub\SWHS-PC\Users
  git checkout main
  git pull
  git checkout -b TopicBranchName





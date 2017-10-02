This page describes the workflow you go to any time you want to make changes and
get them into GIT. This assumes you've already cloned the repository, as described
in [Getting Started](Getting-Started).

The [Getting Started](Getting-Started) page walks through this process using the
example of creating your first program. This page is intended mainly as a quick
references, and doesn't repeat all the explanations in Getting Started.

Short version:
1. Create a topic branch.
2. Make changes and commit them locally (git add and git commit)
3. Push changes to the remote repository (git push).
4. Repeat steps 2 and/or 3 until you have something that's ready to review.
6. Create a pull request.
7. Optionally make changes based on feedback (and commit and push).
8. Merge the pull request.

## Creating the topic branch

You will create a branch for the purpose of making your change. This branch is
referred to as a *topic branch* because it's dedicated to a particular purpose
or topic.

The topic branch is created off of the main branch, so we'll first check out the
main branch (if it isn't already), then make sure the main branch is up to date
by pulling changes from the remote repo, and finally check out a new topic branch.
Following are the commands:

    cd g:\GitHub\SWHS-PC\Users
    git checkout main
    git pull
    git checkout -b TopicBranchName

## Make changes and commit them locally




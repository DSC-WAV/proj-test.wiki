These instructions are adapted from https://help.github.com/en by Nicholas Horton for use by DSC-WAV teams.

### Step 1: fork the repository (only done once)

This will generally be done into your personal organization (github.com/USERNAME).

### Step 2: specify a new remote upstream repository that will be synced with the fork (only done once)

1. at the shell, change to the location of your forked repository
2. list the current configured remote repository for your fork:

`git remote -v`

3. Specify a new remote upstream repository that will be synced with the fork.

`git remote add upstream https://github.com/DSC-WAV/ORIGINAL_REPOSITORY.git`

4. Verify the new upstream repository you've specified for your fork.

`git remote -v`

This should yield output of the following form:
```
> origin    https://github.com/YOUR_USERNAME/YOUR_FORK.git (fetch)
> origin    https://github.com/YOUR_USERNAME/YOUR_FORK.git (push)
> upstream  https://github.com/DSC-WAV/ORIGINAL_REPOSITORY.git (fetch)
> upstream  https://github.com/DSC-WAV/ORIGINAL_REPOSITORY.git (push)
```

## Syncing a fork (done regularly)

1. Change the current working directory to your local project.

2. Fetch the branches and their respective commits from the upstream repository. Commits to master will be stored in a local branch, upstream/master.

`git fetch upstream`

3. Check out your fork's local master branch:

`git checkout master`

4. Merge the changes from upstream/master into your local master branch. This brings your fork's master branch into sync with the upstream repository, without losing your local changes.

`git merge upstream/master`

If your local branch didn't have any unique commits, Git will instead perform a "fast-forward":

## Creating a pull request (done regularly)

1. On GitHub, navigate to the main page of the repository.

2. In the "Branch" menu, choose the branch that contains your commits.

3. To the right of the Branch menu, click New pull request.

4. Use the base branch dropdown menu to select the branch you'd like to merge your changes into, then use the compare branch drop-down menu to choose the topic branch you made your changes in.

5. Type a title and description for your pull request.

6. To create a pull request that is ready for review, click Create Pull Request from your fork. To create a draft pull request, use the drop-down and select Create Draft Pull Request, then click Draft Pull Request.

## Reviewing a pull request (done one or more times per pull request)

After a pull request is opened, anyone with read access can review and comment on the changes it proposes. You can also suggest specific changes to a line, which the author can apply directly from the pull request. For more information, see "Reviewing proposed changes in a pull request."

Repository owners and collaborators can request a pull request review from a specific person. Organization members can also request a pull request review from a team with read access to the repository. For more information, see "Requesting a pull request review." You can specify a subset of team members to be automatically assigned in the place of the whole team. For more information, see "Managing code review assignment for your team."

Reviews allow for discussion of proposed changes and help ensure that the changes meet the repository's contributing guidelines and other quality standards. You can define which individuals or teams own certain types or areas of code in a CODEOWNERS file. When a pull request modifies code that has a defined owner, that individual or team will automatically be requested as a reviewer.  See https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-request-reviews for more details

## Merging a pull request (done once per pull request)

1. Under your repository name (in the DSC-WAV organization), click on Pull requests.

2. In the "Pull Requests" list, click the pull request you'd like to merge.

3. If prompted, type a commit message, or accept the default message.

4. Below the commit message fields, click the email address drop-down menu and choose a Git author email address. 

5. Click Confirm merge, Confirm squash and merge, or Confirm rebase and merge.

6. Optionally, delete the branch. This keeps the list of branches in your repository tidy.


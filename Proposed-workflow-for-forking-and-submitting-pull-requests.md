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


### Step 1: fork the repository (only done once)

### Step 2: specify a new remote upstream repository that will be synced with the fork (only done once)

1. at the shell, change to the location of your forked repository
2. list the current configured remote repository for your form:

`git remote -v`

3. Specify a new remote upstream repository that will be synced with the fork.

`git remote add upstream https://github.com/DSC-WAV/ORIGINAL_REPOSITORY.git`

Verify the new upstream repository you've specified for your fork.
$ git remote -v
> origin    https://github.com/YOUR_USERNAME/YOUR_FORK.git (fetch)
> origin    https://github.com/YOUR_USERNAME/YOUR_FORK.git (push)
> upstream  https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git (fetch)
> upstream  https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git (pu
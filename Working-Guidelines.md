# 1. Working on the codebase, and creation of PRs (Pull Requests)

As part of making sure that our codebase stays robust, we're going to be having a Code Review process for every ticket assigned. As such, here's what we'll need to do as soon as you are ready to merge your changes into the repo:
```
git add ALL_OF_THE_FILES_YOU_WANT_TO_SUBMIT
git status # Make sure that the files you want to check in are all included
git co -b NEW_BRANCH_NAME # create a new branch name that describes your changes (no spaces allowed)
git ci -m "ADD_A_MESSAGE_TO_DESCRIBE_YOUR_CHANGES"
git push # This command MAY error out - but if it does, it will provide an alternative command. Use that one, and you should be good.
gh pr create --fill # Creates a pull request (which Daniel will review). If this errors because you don't have gh, you can install it with: brew install gh
```

So, for example, if you added `simplecov` to the `Gemfile` and ran `bundle`, there would be changes to your `Gemfile` and `Gemfile.lock`. You can check in your changes and create a pull request with:
```
git add Gemfile Gemfile.lock
git co -b added_simplecov_to_gemfile
git ci -m "Added simplecov into the Gemfile"
git push
git pr create --fill
```

## 2. Adding information to the PR
Once you've created the PR with `gh`, you should see a link in your terminal to the new PR. Click on it to go and visit that webpage.

With the new PR, we'll mainly just need a few bits of information added in so that reviewers can have clarity about what is going on:
1. Add a description of what was worked on in your PR (what are you accomplishing)
2. Add a link to the original ticket
3. Mark this ticket as being in "Code Review" in the top-right panel (you'll need to install the Zenhub web extension for this - see the image below for what it would look like. For reference, it's the box at the top of the image)
<img width="343" alt="Screen Shot 2022-03-22 at 5 07 21 PM" src="https://user-images.githubusercontent.com/1388215/159576144-e9343a6d-6ec6-4127-a7a5-f5faa1105fb8.png">

## 3. Post-Approval
Once your PR has been approved, you can perform the final steps for work:
1. Merge your own PR - you can go the PR page, and click "Merge" near the bottom
2. Move your Ticket from "Code Review" to "QA"

## Then what?
1. If your changes were mostly related to the website code, then Austin will be the one to QA it later.
2. If you're writing test code, Daniel will QA it later
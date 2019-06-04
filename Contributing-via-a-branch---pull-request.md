What do we need help with? See the [issue tracker](https://github.com/seananderson/ecology-trends/issues). 

At this point it would be easiest for me if you worked in Git branches for your edits and then made pull requests when you want me to integrate them into the manuscript.

If you know how to do this or want to learn how to do this in RStudio then great. Feel free to do that. Here's a very useful resource: https://happygitwithr.com/

Whether you are working locally, say with RStudio, or via the website as described below, I will need to add you as a collaborator first. If I have not already done this, then send me your GitHub username and I will add you.

The simplest possible way to edit would be to just work through the GitHub website. To do that, follow these instructions:

Start from the main repository page. You will be there if the URL in your browser is: `https://github.com/seananderson/ecology-trends`

From that page, click on the branch button and create a new branch with some relevant name:

![image2](images/make-branch1.png)

Now make sure that you are editing on your branch:

![image2](images/make-branch.png)

You will know what branch you are on by looking near the top left of the main page:

![image2](images/my-branch.png)

Here I am on the `sean-edits1` branch. If it said `master` then I would be on the master branch. You want to be on your specific branch for edits. Don't touch the master branch.

Navigate to the file to edit on your new branch. `/text/ecograms.Rmd`

Edit the file using the editor:

![image2](images/edit-this-file.png)

Fairly frequently, commit your work at the bottom. Write a relevant commit message and click the button to make a commit.

![image2](images/write-commit-message.png)

When you are ready for your work to be incorporated, make a pull request. If you recently made a commit and you go back to the main page for the repository you will see something like this:

![image2](images/new-pull-request.png)

otherwise it may look like this:

![image2](images/standard-pull-request.png)

Click the button to make a pull request, write a useful message if you have anything to say about it, and click the green button to finish the pull request:

![image](images/pull-request.png)

If you want to come back to your edits before making a pull request, make sure you are editing the file on your branch. See the instructions and screen shot above. If you want to make more edits before I have merged your pull request, then continue editing in your same branch. If you want to make more edits after I have merged your full request, start a new branch and edit in that one. Then make another pull request whenever you are ready.

*Don't merge the pull request yourself.* I'll look at the edits, we can have some back-and-forth discussion if needed and make any additional edits, and then I'll merge it.

### GitHub ninja tips:

- Reference the issue number in any commits that contribute to that issue. E.g., for [this issue](https://github.com/seananderson/ecology-trends/issues/26) if I added `#26` anywhere in my commit message (surrounded by spaces) then that commit will get linked to from the issue automatically. This makes it easier to keep track of which edits are associated with which issues.

- Outside of the GitHub interface I can easily see all of your edits on a word-by-word basis. So don't worry, I can see exactly what you have changed and approve, reject, or edit your changes.

- If you want to flag something for me to look at, add `FIXME` or `TODO` anywhere in the text.

- Don't worry about the citations or figure references. Just do something sensible and I will fix them.

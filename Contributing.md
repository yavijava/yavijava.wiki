# Submitting Contributions

Thank you for your interest in yavijava. Contributions are greatly welcomed. Before you submit a pull request I do ask that you follow a Fork/Branch/Pull Request work flow. What does that mean? Its fairly simple. First what you do is click the fork button on the project. This will create your very own fork of the project. Next you will want to clone that fork to your local machine where you plan to make your changes. Before you make any changes you need to add a "remote". Once you have added the remote you will want to create a local branch for the bug fix or new feature you are going to work on, and check it out. Once your code is done its time to push to your origin located on GitHub, and finally open a pull request. This may sound a bit confusing if you have never done it before but Ill show you an example.

## Step By Step Example
In this example Im going to use my GitHub user name. Where you see `michaelrice` just replace that with your user name.

* To create your fork click the fork button in GitHub.
* Clone your copy of the fork

    `git clone git@github.com:michaelrice/yavijava`

* Change directories into the local cloned fork.

    `cd yavijava`

* Add a remote. Right now it only has the default remote known as "origin" Right now "origin" points at `git@github.com:michaelrice/yavijava`

    `git remote add upstream https://github.com/yavijava/yavijava`

  * This tells git that you have a remote code location named "upstream" that points at the main project. You will need this later to keep your code in sync with the project.
* Create a feature or bug fix branch to make your changes in.

    `git checkout -b bug_123`

  * This will create a new branch called `bug_123` where 123 would be the issue number in GitHub this tracks back to.
* Make your changes. Save your work by doing a git add and a git commit. Please use meaningful commit messages. If your changes fix an issue currently opened in the issue tracker please mention it like so

    `git commit -m "Fixes broken thing in fooFile. Fixes #123"`

  * This will help link your code change to the issue in the tracker. GitHub detects this and does it for us. Once your change is accepted it will also automatically close the issue when the code is merged!
* Now its time to push this code up to GitHub

    `git push origin bug_123`

  * This will push the changes you made to YOUR fork, in a branch called `bug_123` GitHub detects this and automatically updates issue 123 with a link to your commit.
* Now you need to open a pull request. Please open the pull request on the gradle branch unless you have been directed to another branch.
  * Add some info in the dialog box about the issue. Again if you want you can add something like

    `This change set will fix #123 by adjusting logic in fooFile blah blah`

Now if you want go take a look at issue 123 and you will see your pull request is referenced in that issue. Travis-ci will run as soon as you open the pull request and will let you know if your changes broke the build or not. From there someone will review your changes. Your changes may be accepted, or rejected, or a request to change something may be made before your change set is accepted. Once your change set is accepted and merged you can bring these changes into your fork. 

* Update your fork so your gradle branch is in sync with "upstream"

```
    git checkout gradle
    git pull upstream gradle
    git push origin gradle
```


## Thanks! 

Thank you so much for your help making yavijava a better library for our community to use. Please note if you do not follow the work flow described above and you just open a pull request we may still take your code anyway, it will just take longer. If you need help with **any** part of this process I am here to help. You can join the Gitter Chat room [here](https://gitter.im/yavijava/yavijava) and I will be happy to help you out. Responses may be slow so just hang in there.
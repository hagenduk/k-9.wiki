# How To Guide

Want to contribute to k-9, but never used git before? Or just need a refresher? Or want to know how
the k-9 leaders want things done? Then this guide is for you!

##Set Up Git
Here are instructions for setting up git for [Linux](http://help.github.com/linux-set-up-git/), [OSX](http://help.github.com/mac-set-up-git/), and [Windows](http://help.github.com/win-set-up-git/). The Linux page covers installing with Synaptic (Debian/Ubuntu), but also includes important set up instructions for any distribution. Use whatever package manager your distribution uses (Gentoo example: `$ sudo emerge -av dev-vcs/git`).

##Set Up Your Fork

First, set up a GitHub account if you don't already have one at https://github.com/signup/free. Once that is done, fork k-9 by going to https://github.com/k9mail/k-9/ and clicking on "Fork" towards the top right. In a view seconds you'll have your own repo, but it's all still just online.

To clone your repo locally, enter

    $ git clone git@github.com:username/k-9.git

This will create a directory called "k-9" in your current directory. In order for your code to keep up with k-9's development, you need to configure another remote. The default remote named "origin" points to your fork on GitHub. To keep track of the original repo, add a remote named "upstream":

    $ cd k-9
    $ git remote add upstream git://github.com/k9mail/k-9.git
    $ git fetch upstream

Everything is now set up!

See http://help.github.com/fork-a-repo/ for more information.

##Start Coding With Git
###Working with branches

Git starts out in the master branch, but this should be left alone in order to be updated with k-9's master branch. Each feature or bug fix you do should get it's own branch. As [cketti](https://github.com/cketti)(someone who might be approving your pull requests) told me, "if in doubt, create a branch :)". So, to create a new branch named `NEWFEATURE` enter

    $ git branch NEWFEATURE  

and to switch to that branch enter

    $ git checkout NEWFEATURE

You can also combine the above with

    $ git checkout -b NEWFEATURE

Now any changes you make will be isolated to this branch. Running `$ git branch` will show you what branches you have, and which one is active.

###Compiling and installing

To compile the code enter

    $ ant debug

If it compiles, you can install it with

    $ adb install bin/K9-debug.apk

or reinstall it with

    $ adb install -r bin/K9-debug.apk

If you've made any changes to files outside of `src/` then you probably need to `$ ant clean` before you can compile it (definitely true for changes to files in `res/`)

Note: Android apps are signed by signed by the publisher (in k-9's case, [obra](https://github.com/obra)), and the K9-debug.apk is not signed by him, so an install of your build will fail if a released version of k-9 is installed. You can use an emulator, or remove k-9 from your phone first (and probably all of it's data). If you have root on your phone then you can backup your data which is in `/data/data/com.fsck.k9`.
Now you can (re)install your own builds of k-9.

###Committing changes

Once you're happy, you need to add and commit your changes. Make sure not to add any files that were changed just for you (like build.properties, for example) to be able to compile it on your system.

To add changed files enter

    $ git add --interactive

The staged column shows how many changes have been added. The unstaged column shows how many changes have not been added. Enter `u` to update, then to add files 1, 2 and 4 enter `1 2 4`, leaving 3 unstaged.
Press enter again, then `q` to quit.

If you need to add new files enter

    $ git add FILE1 FILE2 ...

Once you're ready to commit these changes enter

    $ git commit

and enter a descriptive summary of your modifications and save the file.

You can also combine "git add --interactive" and "git commit" with

    $ git commit --interactive

Once a commit is done (i.e. you should be really happy with it) you can push it to your fork with

    $ git push origin NEWFEATURE

Now everyone has access to your new feature or bug fix! But if you actually want it included with k-9 and not just your fork, you need to issue a pull request.

###INSERT PULL REQUEST INSTRUCTIONS HERE  


##Some Other Useful Commands

To merge branch `NEWFEATURE` with branch `OTHER`:

    $ git checkout OTHER
    $ git merge NEWFEATURE

To delete a branch:

    $ git branch -d NEWFEATURE

To merge the last two commits together (only if you haven't pushed your commit, or BadThingsWillHappen):

    $ git rebase -i HEAD~2

Or to update a commit (same warning):

    $ git commit --amend  

To delete a branch from GitHub:

    $ git push origin :NEWFEATURE  

To save your work when you're not ready to make a commit:

    $ git stash save

See http://ariejan.net/2008/04/23/git-using-the-stash/ on what to do with the stash.

#######################################################################

So, you've forked k-9 and cloned your fork, maybe have your own branches, but you haven't changed
your master, and some time later k9mail/k-9 is ahead of your master. Now you need your own master
to be up to date so you can make changes where code has been changed by others (or even a pull   
request of yours that was merged!).

0. Make sure you're in master:

    $ git checkout master

   (this step i think can go between 2 and 3)
//1. Create a remote named "upstream": 
//   $ git remote add upstream git://github.com/k9mail/k-9.git
2. Fetch it: 

    $ git fetch upstream

3. Now, merge the changes from upstream/master to your master: git merge upstream/master
4. Finally, update your repo's master: 

    $ git push origin master

Now you can create new braches from the updated master. Yay!

MISSING: setting up system for Android development.
MISSING: bash trick.

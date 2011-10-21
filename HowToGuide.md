# How To Guide

Want to contribute to k-9, but never used git before? Or just need a refresher? Or want to know how
the leaders want things done? Then this guide is for you!

##Purpose
I had never used git before, so I had a lot of headaches figuring this all out, with a large part of that being GitHub didn't point me to the instructions for setting up git below (I installed it separately). [cketti](https://github.com/cketti) gave me lots of help on setting it all up.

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

See http://help.github.com/fork-a-repo/ for more information.

######################################################################

To get started coding:

1. Create a new branch named "NEWFEATURE":

    $ git branch NEWFEATURE  

2. Switch to that branch:   

    $ git checkout NEWFEATURE

*  You can combine the above with:

    $ git checkout -b NEWFEATURE

Now any changes you make will be isolated to this branch.
Running "$ git branch" will show you what branches there are, and the current active branch.

Go ahead and code, test, and debug.

To compile:

    $ ant debug

To install:

    $ adb install bin/K9-debug.apk

To reinstall:

    $ adb install -r bin/K9-debug.apk

Once you're happy, you need to add and commit your changes. Make sure not to add any files that
were changed just for you (like build.properties, for example) to be able to compile it on your
system.

To add changed files:

    $ git add --interactive

The staged column shows how many changes have been added.
The unstaged column shows how many changes have not been added.
Enter "u" to update, then to add files 1, 2 and 4 enter "1 2 4", leaving 3 unstaged.
Press enter again, then "q" to quit.

To add new files:

    $ git add FILE1 FILE2 ...

Once you're ready to commit (i.e. the code compiles and runs as expected):

    $ git commit

Enter a descriptive summary of your modifications and save the file.

You can combine "git add --interactive" and "git commit" with:

    $ git commit --interactive

Once a commit is done, you can push it to your fork:
    $ git push origin NEWFEATURE

Now you just need to do a pull request!
INSERT PULL REQUEST INSTRUCTIONS HERE  


Other commands:

To merge branch NEWFEATURE with branch OTHER:

    $ git checkout OTHER
    $ git merge NEWFEATURE

To delete a branch:

    $ git branch -d NEWFEATURE

If you haven't pushed your commit...
To merge the last two commits together:

    $ git rebase -i HEAD~2

Or to update a commit:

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

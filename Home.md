# **Installation instructions for users** 

The file
[install.sh](https://github.com/nawrockie/vadr/blob/master/install.sh)
is an executable shell script that will install VADR and its
dependencies and then output important instructions for updating your
environment variables so you can run the vadr scripts.

More detailed instructions can be found in VADR's
[README.txt](https://github.com/nawrockie/vadr/blob/master/README.txt)

---
# **Instructions for developers**

The instructions below are relevant only to developers who wish to
develop VADR or modify it in some way. For users interested only in
running VADR, see the 'Installation instructions for users' above.

# **initial checkout**

VADR depends on several other repositories at github:

* epn-options
* epn-ofile
* Bio-Easel

Further, Bio-Easel also depends on easel.

To clone a vadr repository for the first time, and get it set up *for
development* follow the steps below. 

First, move into a directory that you want to keep all the code
in. Below, you will define the $VADRDIR environment variable to this
directory. That directory is referred to as !PATH-TO-VADR-DIR! below:
```bash
   $ cd !PATH-TO-VADR-INSTALL-DIR!
   $ git clone https://github.com/nawrockie/vadr.git
   $ git clone https://github.com/nawrockie/epn-options.git
   $ git clone https://github.com/nawrockie/epn-ofile.git
   $ git clone https://github.com/nawrockie/Bio-Easel.git
   $ (cd Bio-Easel; mkdir src; cd src; git clone https://github.com/EddyRivasLab/easel.git easel)
   # you also need a specific commit of the Infernal repo, and its dependencies (hmmer and easel)
   $ git clone https://github.com/EddyRivasLab/infernal.git infernal-dev
   $ cd infernal-dev
   $ git checkout 7d93882
   $ rm -rf .git
   $ git clone https://github.com/EddyRivasLab/hmmer
   $ (cd hmmer; git checkout 498ec7c; rm -rf .git)
   $ git clone https://github.com/EddyRivasLab/easel
   $ (cd easel; git checkout 5288a95; rm -rf git)
   $ autoconf
   $ sh ./configure 
   $ make
```
and to set up your environment, if you use bash shell, add the following to your ~/.bashrc file:

```bash
export VADRINSTALLDIR=!PATH-TO-VADR-INSTALL-DIR!
export VADRSCRIPTSDIR="$VADRINSTALLDIR/vadr"
export VADRMODELDIR="$VADRINSTALLDIR/vadr-models"
export VADRINFERNALDIR="$VADRINSTALLDIR/infernal-dev/src"
export VADREASELDIR="$VADRINSTALLDIR/infernal-dev/easel/miniapps"
export VADRBIOEASELDIR="$VADRINSTALLDIR/Bio-Easel"
export VADRBLASTDIR="/usr/bin"
export PERL5LIB="$VADRSCRIPTSDIR":"$VADRINSTALLDIR/epn-options":"$VADRINSTALLDIR/epn-ofile":"$VADRBIOEASELDIR/blib/lib":"$VADRBIOEASELDIR/blib/arch":"$PERL5LIB"
export PATH="$VADRSCRIPTSDIR":"$PATH"
```
or if you use C shell, add the following to your ~/.cshrc file:

```bash
setenv VADRINSTALLDIR !PATH-TO-VADR-INSTALL-DIR!
setenv VADRSCRIPTSDIR "$VADRINSTALLDIR/vadr"
setenv VADRMODELDIR "$VADRINSTALLDIR/vadr-models"
setenv VADRINFERNALDIR "$VADRINSTALLDIR/infernal-dev/src"
setenv VADREASELDIR "$VADRINSTALLDIR/infernal-dev/easel/miniapps"
setenv VADRBIOEASELDIR "$VADRINSTALLDIR/Bio-Easel"
setenv VADRBLASTDIR "/usr/bin"
setenv PERL5LIB "$VADRSCRIPTSDIR":"$VADRINSTALLDIR/epn-options":"$VADRINSTALLDIR/epn-ofile":"$VADRBIOEASELDIR/blib/lib":"$VADRBIOEASELDIR/blib/arch":"$PERL5LIB"
setenv PATH "$VADRSCRIPTSDIR":"$PATH"
```
With the actual path replacing !PATH-TO-VADR-INSTALL-DIR! above.

Then, source one of those files with
```bash
source ~/.bashrc
```
Or:
```bash
source ~/.cshrc
```

You're set up on the stable master branches for all four packages. To
do any development, you need to work on the `develop` branch(es),
generally by creating and merging feature branches.

To switch to develop branches:
```bash
   $ cd vadr; git checkout develop
   $ cd ../epn-options; git checkout develop
   $ cd ../epn-ofile; git checkout develop
   $ cd ../Bio-Easel; git checkout develop
```   

For information about our git workflow, read on.

# **git workflow**

VADR uses the popular git workflow that's often just called
"git flow". Go read the [2010 blog post by Vincent
Driessen](http://nvie.com/posts/a-successful-git-branching-model/)
that describes it. But we use it with the difference that 
we don't mind having feature branches on `origin`.

In what follows, first we'll give concise-ish examples of the flow for normal
development, making a release, and making a "hotfix". A summary of the
principles and rationale follows the examples. 

## **Normal development**

Generally, for any changes you make to our code, you will make on a
*feature* branch, off of `develop`. So first you create your branch:

```bash
   $ git checkout -b myfeature develop            
```

Now you work, for however long it takes. You can make commits on your
`myfeature` branch locally, and/or you can push your branch up to the
origin and commit there too, as you see fit.

When you're done, and you've tested your new feature, you merge it to
`develop` (using `--no-ff`, which makes sure a clean new commit object
gets created), and delete your feature branch:

```bash
   $ git checkout develop                     
   $ git merge --no-ff -m "Merges myfeature branch into develop" myfeature
   $ git branch -d myfeature
   $ git push origin --delete myfeature
   $ git push origin develop                  
```

### Small features: single commits can be made to `develop`

Alternatively, if you're sure your change is going to be a single
commit, you can work directly on the `develop` branch.

```bash
   $ git checkout develop                  
     # make your changes
   $ git commit
   $ git push origin develop               
```

### Big features: keeping up to date with `develop`

If your work on a feature is taking a long time (days, weeks...), and
if the `develop` trunk is accumulating changes you want, you might
want to periodically merge them in:

```bash 
   $ git checkout myfeature
   $ git merge --no-ff -m "Merges develop branch into myfeature branch" develop           
```

________________________________________________________________
## **Making a release**

To make a release, you're going to make a *release branch* of the
code, and of the epn-options repo if you made changes there as well.
You assign appropriate version numbers to each, test and
stabilize. When everything is ready, you merge to `master` and tag
that commit with the version number; then you also merge back to
`develop`, and delete the release branch.

For example, here's the git flow for a VADR release,
depending on epn-options, epn-ofile and Bio-Easel. Suppose vadr is currently at
0.16, and epn-options, epn-ofile and Bio-Easel are currently at 0.05.
Suppose we decide this release will be
vadr 0.2, and it does not depend on any new features in
epn-options, epn-ofile, or Bio-Easel, so we can use the last stable
epn-options, epn-ofile and Bio-Easel releases
as they are (this will be the head of the master epn-options, epn-ofile and
Bio-Easel git repos, which is what you should be using unless you made
changes in epn-options, epn-ofile or Bio-Easel). To proceed we first go over to
epn-options, epn-ofile and Bio-Easel and just make a tag:

```bash
   $ cd ../epn-options
   $ git checkout master
   $ git tag -a -m "Tags epn-options 0.02 for vadr-0.2 release" vadr-0.2
   $ git push origin vadr-0.2
   $ cd ../epn-ofile
   $ git checkout master
   $ git tag -a -m "Tags epn-ofile 0.02 for vadr-0.2 release" vadr-0.2
   $ git push origin vadr-0.2
   $ cd ../Bio-Easel
   $ git checkout master
   $ git tag -a -m "Tags Bio-Easel 0.05 for vadr-0.2 release" vadr-0.2
   $ git push origin vadr-0.2
```
then go over and make a new release from vadr's `develop` branch:

```bash 
   $ cd vadr
   $ git checkout develop # only necessary if you're not already on develop
   $ git checkout -b release-0.2 develop
     # change version numbers to 0.2 in all .pl scripts (don't worry about those in old-scripts)
     # update version in vadr.pm
     # also change version/date in README.txt
     # you should also update examples in README*txt 
     # update install.sh to use new versions
   $ git commit -a -m "Bumps version to 0.2"
     # do and commit any other work needed to test/stabilize vadr release.
```
When you're finished merge the vadr release branch as follows:

```bash 
   $ git checkout master
   $ git merge --no-ff -m "Merges release-0.2 branch into master" release-0.2
   $ git tag -a -m "Tags 0.2 release" 0.2
   $ git push origin 0.2
      # Now merge release branch back to develop...
   $ git checkout develop
   $ git merge --no-ff -m "Merges release-0.2 branch into develop" release-0.2
   $ git push
   $ git branch -d release-0.2
      # and if you had pushed release-0.2 to origin:
   $ git push origin --delete release-0.2
```

Finally, run the install.sh script, and make sure the installed files work.

Alternatively, what if our new release depends on some new features in
epn-options and Bio-Easel (but not in epn-ofile). In this case, we
first create tags in epn-ofile just like we did in the example above, but
then we need to make a new epn-options 0.03 release and a new
Bio-Easel 0.06 release:

```bash
   $ cd epn-options
   $ git checkout develop # only necessary if you're not already on develop
   $ git checkout -b release-0.03 develop
     # change version number to 0.03 at one place at top of each README and 
     # epn-options.pm. Update date in README.
   $ git commit -a -m "Version number bumped to 0.03"
     # do and commit any other work needed to test/stabilize epn-options release
   $ cd ../Bio-Easel
   $ git checkout develop # only necessary if you're not already on develop
   $ git checkout -b release-0.06 develop
     # change version numbers to 0.06; also dates, copyrights
     # list of files with versions and dates and copyrights is in Bio-Easel/dev-README
   $ git commit -a -m "Version number bumped to 0.06"
     # do and commit any other work needed to test/stabilize Bio-Easel release
```
then go over and make the vadr release as explained above in
   the example that bundled stable epn-options 0.02, epn-ofile 0.02
   and Bio-Easel 0.05.

When the release is ready we need to merge the epn-options and Bio-Easel release branches:
 
```bash 
   $ cd epn-options
   $ git checkout master
   $ git merge --no-ff -m "Merges release-0.03 branch into master" release-0.03
   $ git tag -a -m "Tags epn-options 0.03 release"
   $ git push origin 0.03
   $ git tag -a -m "Tags epn-options 0.03 for vadr-0.2 release" vadr-0.2  # This records that vadr-0.2 depends on epn-options 0.03
   $ git push origin vadr-0.2
       # Now merge release branch back to develop...
   $ git checkout develop
   $ git merge --no-ff -m "Merges release-0.03 branch into develop" release-0.03
   $ git push
   $ git branch -d release-0.03
   $ git push origin --delete release-0.03
      # And the same drill for Bio-Easel
   $ cd ../Bio-Easel
   $ git checkout master
   $ git merge --no-ff -m "Merges release-0.06 branch into master" release-0.06
   $ git tag -a -m "Tags Bio-Easel 0.06 release"
   $ git push origin 0.06
   $ git tag -a -m "Tags Bio-Easel 0.06 for vadr-0.2 release" vadr-0.2  # This records that vadr-0.2 depends on Bio-Easel 0.06
   $ git push origin vadr-0.2
       # Now merge release branch back to develop...
   $ git checkout develop
   $ git merge --no-ff -m "Merges release-0.06 branch into develop" release-0.06
   $ git push
   $ git branch -d release-0.06
      # and if you had pushed release-0.06 to origin:
   $ git push origin --delete release-0.06
```

and finally, we do the same pattern on vadr itself (see above 'When you're finished merge the vadr branch as follows')

Dependencies always have a tag for their own release (epn-options 0.02, Bio-Easel 0.05), and may have additional tags for packages that depend on them (vadr 0.2 bundles epn-options 0.02? Then there's a vadr-0.02 tag pointing to that epn-options commit object).

And really finally, test the install.sh script to make sure it works.

________________________________________________________________
## **Fixing bugs: "hotfix" branches**

If you need to fix a critical bug and make a new release immediately,
you create a `hotfix` release with an updated version number, and the
hotfix release is named accordingly: for example, if we screwed up
vadr 0.03, `hotfix-0.04` is the updated 0.04 release.

A hotfix branch comes off `master`, but otherwise is much like a
release branch.

```bash 
   $ cd vadr
   $ git checkout -b hotfix-0.04 master                 
     # change version numbers to 0.2 in all .pl scripts (don't worry about those in old-scripts)
     # update version in vadr.pm
     # also change version/date in README.txt
     # you should also update examples in README.txt 
     # update install.sh to use new versions
   $ git commit -a -m "Version number bumped to 0.04"
```

Now you fix the bug(s), in one or more commits. When you're done, the
finishing procedure is just like a release:

```bash 
    $ git checkout master              
    $ git merge --no-ff -m "Merges hotfix-0.04 branch into master" hotfix-0.04
    $ git push
    $ git tag -a -m "Tags 0.04 release" 0.04
    $ git push origin 0.04
    $ git checkout develop              
    $ git merge --no-ff -m "Merges hotfix-0.04 branch into develop" hotfix-0.04
    $ git push
    $ git branch -d hotfix-0.04
      # and if you had pushed hotfix-0.04 to origin:
    $ git push origin --delete hotfix-0.04
```

And make a tag in all the dependencies: 

```bash
   $ cd ../epn-options
   $ git checkout master
   $ git tag -a -m "Tags epn-options 0.02 for vadr-0.04 release" vadr-0.04
   $ git push origin vadr-0.04
   $ cd ../epn-ofile
   $ git checkout master
   $ git tag -a -m "Tags epn-ofile 0.02 for vadr-0.04 release" vadr-0.04
   $ git push origin vadr-0.04
   $ cd ../Bio-Easel
   $ git checkout master
   $ git tag -a -m "Tags Bio-Easel 0.05 for vadr-0.04 release" vadr-0.04
   $ git push origin vadr-0.04
```
And finally, test the install.sh script to make sure it works.
________________________________________________________________
________________________________________________________________
## **Summary of main principles**

There are two long-lived vadr branches: `origin/master`, and `origin/develop`. All other branches
have limited lifetimes.

`master` is stable.  Every commit object on `master` is a tagged
release, and vice versa.

`develop` is for ongoing development destined to be in the next
release. `develop` should be in a _close-to-release_ state. Another
package (e.g. vadr) may need to create a release of a downstream
dependency (e.g. epn-options) at short notice. Therefore, commit objects on
`develop` are either small features in a single commit, or a merge of
a finished feature branch.

We make a *feature branch* off `develop` for any nontrivial new work --
anything that you aren't sure will be a single commit on `develop`. A
feature branch:
 * comes from `develop`
 * is named anything informative (except `master`, `develop`, `hotfix-*` or `release-*`)
 * is merged back to `develop` (and deleted) when you're done
 * is deleted once merged

We make a *release branch* off `develop` when we're making a release.
A release branch:
 * comes from `develop`
 * is named `release-<version>`, such as `release-1.2`
 * first commit on the hotfix branch consists of bumping version/date/copyright
 * is merged to `master` when you're done, and that new commit gets
   tagged as a release
 * is then merged back to `develop` too
 * is deleted once merged

We make a *hotfix branch* off `master` for a critical immediate fix to
the current release. A hotfix branch:
 * comes from `master`
 * is named `hotfix-<version>`, such as `hotfix-1.2.1`
 * first commit on the hotfix branch consists of bumping version/date/copyright
 * is merged back to `master` when you're done, and that new commit
   object gets tagged as a release.
 * is then merged back to `develop` too
 * is deleted once merged

-------------------------
The text above was borrowed and modified with permission from Sean Eddy, from the HMMER github repository.

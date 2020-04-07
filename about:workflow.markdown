## Contents

1. <a href="#introduction">Introduction</a>
1. <a href="#repositories">Repositories</a>
    1. <a href="#pkgsrc">pkgsrc</a>
    1. <a href="#pkgsrc-joyent">pkgsrc-joyent</a>
    1. <a href="#pkgsrc-wip">pkgsrc-wip</a>
1. <a href="#repository-flows">Repository Flows</a>
1. <a href="#branches">Branches</a>
    1. <a href="#pkgsrc-yyyyqq">pkgsrc-YYYYQQ</a>
    1. <a href="#backports">backports</a>
    1. <a href="#ctf">ctf</a>
    1. <a href="#miscfix">miscfix</a>
    1. <a href="#multiarch">multiarch</a>
    1. <a href="#pbulk">pbulk</a>
    1. <a href="#pbulkmulti">pbulkmulti</a>
    1. <a href="#release">release</a>
1. <a href="#new-release-branch">Creating A New Release Branch</a>
1. <a href="#handling-forced-updates">Handling Forced Updates</a>
1. <a href="#faq">FAQ</a>
    1. <a href="#faq-pkgpath">Find which repository a package came from</a>

<a name="introduction"/>

## Introduction

Our pkgsrc releases are made up from a number of different repositories and
branches, which can be confusing for newcomers.  This document aims to explain
the relationships clearly and make it easy for users to know where issues and
pull requests should go.

<a name="repositories"/>

## Repositories

We have three main repositories, though two of them are themselves forks of
upstream repositories:

<a name="pkgsrc"/>

### pkgsrc

This is the primary repository, located at <https://github.com/joyent/pkgsrc/>,
and contains the majority of packages.  It is a downstream fork of the official
<https://github.com/netbsd/pkgsrc/> repository.

<a name="pkgsrc-joyent"/>

### pkgsrc-joyent

This is a secondary repository, located at
<https://github.com/joyent/pkgsrc-joyent/>.  This repository contains a number
of packages that are not (yet) suitable for committing either to pkgsrc or
pkgsrc-wip, mostly because they have Joyent-specific requirements.

<a name="pkgsrc-wip"/>

### pkgsrc-wip

This is another secondary repository, located at
<https://github.com/joyent/pkgsrc-wip/>, and based on the pkgsrc-wip project.
This repository contains packages that are considered as not yet ready for
inclusion into the main pkgsrc repository, but we find enough merit in some of
them to include them in our package repositories.

<a name="repository-flows"/>

## Repository Flows

The following diagram shows how changes flow through the different
repositories.

```
┌──────────────────────────────────────┬───────────────────────────────────────┐
│                                      │                                       │
│         The NetBSD Foundation        │                 Joyent                │
│         =====================        │                 ======                │
│                                      │                                       │
│       Commit directly to pkgsrc      │  Commit directly to pkgsrc-joyent and │
│                                      │    local branches of pkgsrc and wip   │
│                                      │                                       │
│  Access to pkgsrc is limited to TNF  │  Access limited to Joyent employees   │
│   members (via sponsorship process)  │                                       │
│                                      │                                       │
│  ┌────────────────────────────────┐  │                                       │
│  │ cvs.netbsd.org:/cvsroot/pkgsrc │  │                                       │
│  └───────────────┬────────────────┘  │                                       │
│                 [1]                  │                                       │
│     ┌────────────v─────────────┐     │     ┌──────────────────────────┐      │
│     │ github.com/NetBSD/pkgsrc ├────[2]───>│ github.com/joyent/pkgsrc │      │
│     └──────────────────────────┘     │     └──────────────────────────┘      │
│                                      │                                       │
├──────────────────────────────────────┤                                       │
│                                      │                                       │
│       The pkgsrc-wip project         │                                       │
│       ======================         │  ┌─────────────────────────────────┐  │
│                                      │  │ github.com/joyent/pkgsrc-joyent │  │
│    Commit directly to pkgsrc-wip     │  └─────────────────────────────────┘  │
│                                      │                                       │
│    Access open to anyone who asks    │                                       │
│                                      │                                       │
│    ┌────────────────────────────┐    │    ┌──────────────────────────────┐   │
│    │ wip.pkgsrc.org:/pkgsrc-wip ├───[3]──>│ github.com/joyent/pkgsrc-wip │   │
│    └────────────────────────────┘    │    └──────────────────────────────┘   │
│                                      │                                       │
└──────────────────────────────────────┴───────────────────────────────────────┘
```

1. Regular fossil-based full conversion from CVS to Git exported to GitHub
2. Forked repository regularly updated from upstream
3. Loose fork, updates from wip are merged into joyent/pkgsrc-wip manually

<a name="branches"/>

## Branches

We have developed a number of patch sets that are not yet suitable for pushing
upstream to pkgsrc.  In order to keep track of them they are separated into
feature branches and then merged together to form our release branch.

As of our 2019Q4 release it looks something like this:

```
┌──────────────────────────────────────┬───────────────────────────────────────┐
│                                      │                                       │
│         The NetBSD Foundation        │                 Joyent                │
│         =====================        │                 ======                │
│                                      │                                       │
│     ┌──────────────────────────┐     │     ┌──────────────────────────┐      │
│     │ github.com/NetBSD/pkgsrc │     │     │ github.com/joyent/pkgsrc │      │
│     └────────────┬─────────────┘     │     └──────────────────────────┘      │
│                  v                   │                                       │
│     ┌──────────────────────────┐     │     ┌──────────────────────────┐      │
│     │       pkgsrc-2019Q4      ├──────────>│      pkgsrc-2019Q4       │      │
│     └──────────────────────────┘     │     └────────────┬─────────────┘      │
│                                      │                  v                    │
│                                      │ ┌──────────────────────────────────┐  │
│                                      │ │ joyent/feature/backports/2019Q4  │  │
│                                      │ │ joyent/feature/ctf/2019Q4        │  │
│                                      │ │ joyent/feature/miscfix/2019Q4    │  │
│                                      │ │ joyent/feature/openssl111/2019Q4 │  │
│                                      │ │ joyent/feature/pbulk/2019Q4      │  │
│                                      │ │ joyent/feature/pbulkmulti/2019Q4 │  │
│                                      │ └────────────────┬─────────────────┘  │
│                                      │                  v                    │
│                                      │     ┌──────────────────────────┐      │
│                                      │     │   joyent/release/2019Q4  │      │
│                                      │     └──────────────────────────┘      │
└──────────────────────────────────────┴───────────────────────────────────────┘
```

The branches are as follows:

<a name="pkgsrc-yyyyqq"/>

### pkgsrc-YYYYQQ

The pristine branch from upstream.  This is managed by the
<releng-pkgsrc@pkgsrc.org> team who backport changes from pkgsrc trunk as
requested by developers.  This process is documented at
<https://www.netbsd.org/developers/releng/pullups.html>

We pull this branch as-is into our own pkgsrc-YYYYQQ branch, and that is then
used as the basis for our feature branches documented below.

<a name="backports"/>

### backports

A branch where we perform our own pullups of changes from pkgsrc trunk that
might not be suitable for general pkgsrc use, or are done after releng-pkgsrc
have stopped maintaining their branch.  These branches are usually only created
for LTS branches.

<a name="ctf"/>

### ctf

Our CTF work that enables CTF debugging support in supported packages.

<a name="miscfix"/>

### miscfix

A general dumping ground for changes that aren't big enough for their own
branch.

<a name="openssl111"/>

### openssl111

A temporary development branch for upgrading to OpenSSL 1.1.1, as support had
not yet been merged into pkgsrc trunk in time for the 2019Q4 release.

<a name="pbulk"/>

### pbulk

A set of changes to enhance pbulk, the software that we use to bulk build our
package sets.

<a name="pbulkmulti"/>

### pbulkmulti

Changes to enable more multi-package builds, for example building p5-DBD-MySQL
against every version of MySQL, MariaDB, and Percona that are supported in
pkgsrc instead of just the default.

<a name="release"/>

### release

This is a combined merge of all of the feature branches, plus the addition of
our pkgsrc-joyent and pkgsrc-wip submodules.  This is the branch that is used
to build the release packages.

<a name="new-release-branch"/>

## Creating A New Release Branch

First, ensure your pkgsrc git clone has the following remotes configured:

```bash
$ cd pkgsrc; git remote -v
netbsd	git@github.com:NetBSD/pkgsrc.git (fetch)
netbsd	git@github.com:NetBSD/pkgsrc.git (push)
origin	git@github.com:joyent/pkgsrc.git (fetch)
origin	git@github.com:joyent/pkgsrc.git (push)
```

And that the `joyent` and `wip` sub-directories are available with the
following remotes configured:

```bash
$ cd pkgsrc/joyent; git remote -v
origin	git://github.com/joyent/pkgsrc-joyent.git (fetch)
origin	git@github.com:joyent/pkgsrc-joyent.git (push)
```

```bash
$ cd pkgsrc/wip; git remote -v
netbsd	git@github.com:NetBSD/pkgsrc-wip.git (fetch)
netbsd	git@github.com:NetBSD/pkgsrc-wip.git (push)
origin	git://github.com/joyent/pkgsrc-wip.git (fetch)
origin	git@github.com:joyent/pkgsrc-wip.git (push)
```

Create our copy of the upstream tracking branch:

```bash
$ BRANCH=2019Q4
$ cd pkgsrc
$ git fetch netbsd
$ git checkout -b pkgsrc-${BRANCH} netbsd/pkgsrc-${BRANCH}
$ git push -u origin pkgsrc-${BRANCH}
```

Calculate the common ancestor commit between the branch and trunk, this will be
our branch point:

```bash
$ sha1=$(git rev-list --boundary pkgsrc-${BRANCH}..netbsd/trunk | awk '/^-/ {sub(/^-/, ""); print}')
$ git show ${sha1}
```

Update trunk to the branch point.  This ensures that when we create the
quarterly branches from their trunk counterparts that we do not have any
conflicts to manage:

```bash
$ git checkout trunk
$ git pull -r netbsd $sha1
$ git push -v
```

For each of our current trunk feature trees, update them to the branch point,
and rebase to tidy up any fixup commits and ensure our changes are the most
recent.  As we're rebasing, a force commit is required, so you may want to be
careful to verify what you're about to push.

```bash
$ git branch -r | grep feature.*trunk

$ for branch in each trunk feature branch that is still active; do
  git checkout joyent/feature/${branch}/trunk
  git pull -r origin trunk
  git push -fv
done
```

Create the quarterly branches, based on the trunk branches.  There's probably
a simpler way to do this with git, but this is the method that's worked thus
far.

```bash
$ for branch in each feature branch; do

	# Extract current patches
	git format-patch -p --ignore-submodules --no-merges \
	    -o ~/commits-${branch} \
	    --all-match --author="@joyent.com" \
	    joyent/feature/${branch}/trunk ${sha1}

	# Create new branch
	git checkout -b joyent/feature/${branch}/${BRANCH} pkgsrc-${BRANCH}

	# Apply patch set
	git am --3way ~/commits-${branch}/*

	# Push new branch
	git push -u origin joyent/feature/${branch}/${BRANCH}

	# Clean up commits directory.
	rm -rf ~/commits-${branch}

done
```

If this is a quarterly release, create the backports branch:

```bash
$ git checkout -b joyent/feature/backports/${BRANCH} pkgsrc-${BRANCH}
$ git push -u origin joyent/feature/backports/${BRANCH}
```

Now we're ready to create the release branch:

```bash
$ git checkout -b joyent/release/${BRANCH} pkgsrc-${BRANCH}
```

Merge in the appropriate feature trees.  It's worth doing miscfix first as
it's the largest.  There may be release-specific branches, e.g. openssl111.

```bash
$ git merge joyent/feature/miscfix/${BRANCH}
$ git merge joyent/feature/ctf/${BRANCH}
$ git merge joyent/feature/pbulk/${BRANCH}
$ git merge joyent/feature/pbulkmulti/${BRANCH}
```

Update joyent submodule:

```bash
$ (cd joyent; git pull)
```

Update wip submodule and create branch:

```bash
$ (
    cd wip
    git fetch --all
    git checkout master
    git pull -r netbsd master
    git push -fv
    git checkout -b ${BRANCH} master
    git push -u origin ${BRANCH}
)
```

Add the submodules:

```bash
$ git submodule add git://github.com/joyent/pkgsrc-joyent.git joyent
$ git submodule add git://github.com/joyent/pkgsrc-wip.git wip
$ git config -f .gitmodules submodule.wip.branch ${BRANCH}
$ git add .gitmodules
$ git commit -m "Add 'joyent' and 'wip' submodules."
```

When you're ready to push (it's usually best to configure Jenkins etc first),
then do so:

```bash
$ git push -u origin joyent/release/${BRANCH}
```

<a name="handling-forced-updates"/>

## Handling Forced Updates

Due to imperfections in the CVS to Git conversion, occasionally the Git
repository is forcibly updated due to changes in the history which causes the
SHA checksums to no longer match.  This is usually due to $NetBSD$ tag
expansion or a manual edit to a commit message.

We try hard to avoid these but sometimes things still go wrong, and when they
do the trunk branch needs to be recreated.  We don't perform this procedure for
quarterly branches, instead it's simpler just to cherry-pick any updates that
are required.

The procedure is mostly identical to above, but when selecting the commits to
be applied the commands a slightly different.

```bash
for branch in ctf miscfix pbulk pbulkmulti; do

	# Extract current patches
	git format-patch -p --ignore-submodules --no-merges \
	    -o ~/commits-${branch} \
	    --all-match --author="@joyent.com" \
	    joyent/feature/${branch}/trunk netbsd/trunk

	# Reset current branch to new trunk
	git checkout joyent/feature/${branch}/trunk
	git reset --hard netbsd/trunk

	# Apply patch set
	git am --3way ~/commits-${branch}/*

	# Force push new branch
	git push -fu origin joyent/feature/${branch}/trunk

	# Clean up commits directory.
	rm -rf ~/commits-${branch}

done
```

Then recreate the release branch and force push.

<a name="faq"/>

## FAQ

<a name="faq-pkgpath"/>

### Find which repository a package came from

You can use `pkg_info` to show where a package came from, and thus which
repository to log any issues or pull requests against.  For example:

```console
$ pkg_info -Q PKGPATH runit rust zoneinit
wip/runit
lang/rust
joyent/zoneinit
```

If it starts with `joyent/` then <a href="#pkgsrc-joyent">pkgsrc-joyent</a>, if
`wip/` then <a href="#pkgsrc-wip">pkgsrc-wip</a>, otherwise <a
href="#pkgsrc">pkgsrc</a>

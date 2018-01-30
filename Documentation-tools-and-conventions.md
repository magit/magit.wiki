**draft**

# Introduction

The source file for the Magit manual is `magit.org` (located in
`Documentation/`).  In a first step that file is converted to
`magit.texi`, and in a second step that in turn is converted to
`magit.info`, `magit.pdf`, `magit.html` and `magit/*.html`.

Between those files you should only ever edit `magit.org` by hand.

Note that these instructions also apply to the manuals of some of
my other packages.

## Org export and `ox-texinfo+`

`magit.org` is exported to `magit.texi` using Org mode's export
feature (specifically the `texinfo` exporter) with the help of some
custom utilities implemented in the [`ox-texinfo+`] package.  To
generate `magit.texi` you will need the very latest Org release and
the latest `ox-texinfo+` snapshot.  Things might work with older
versions at times, but not always.

If you don't want to go through the trouble of learning about those
tools, then just don't use them.  Edit `magit.org` and leave the rest
to the maintainers, who will then run the commands described below
and amend the generated changes to your commit before merging them.

## Tracking `magit.texi`

Even though `magit.texi` is a generated file we have to track it in
the repository.  Neither Melpa nor `package.el` support using Org
export to convert `*.org` files to `*.texi`.  We also would not want
to force users who run/install Magit directory from its repository
to use the latest Org release as well as `ox-texinfo+`.

## Tracking version strings

In the age of Git we are not supposed to commit version identifiers.
I strongly agree with that in principle, but unfortunately in this
case reality forces us to do it anyway.  And while that is unfortunate
it also isn't as terrible as some purist might make you believe.

The main reason why need to track version identifiers is that we are
forced to check in `magit.texi`, as mentioned above.  There are some
other benefits, but if it weren't for this, then we would probably not
do it.

Users should know whether they are reading the version of the manual
that is appropriate for their installed version.  This is how the
manual tells them:

> This manual is for Magit version 2.11.0.

This means that this manual is exactly the version that was
distributed with the `2.11.0` release.

> This manual is for Magit version 2.11.0 (2.11.0-322-g936fb71c2+1).

This means that this manual is about a development snapshot.  It
should be up-to-date with the commit that comes `322+1` commits after
the `2.11.0` release on the `master` branch.  The commit `936fb71c2`
is a parent of that commit.

# Generating `magit.texi` and updating the version strings

Assuming that the necessary tools have been properly configured (see
below), you can generate `magit.texi` by pressing `C-c C-e i t` in a
buffer vising `magit.org`.  To also generate `magit.info`, use `C-c
C-e i i`.

On the command line you can update just `magit.texi` using:

```
make texi
```

Or `magit.texi` as well as `magit.info` using:

```
make texi info
```

Note that you have to specify *both* targets.  `texi` is *not* a
dependency of `info`, because if it were, then users would need the
latest Org release as well as `ox-texinfo+` to generate the manual.

That's not the only thing that is weird about the `texi` target.  In
a first step that target updates the version string in the *source*
file `magit.org`.  In the second step it generates `magit.texi` from
the `magit.org` that now contains the correct version strings.

## Amending and releasing

So you have made some changes to the manual, ran `make texi` and
committed the result.  And now you notice a typo.  After fixing that
you cannot just `make texi && git commit --no-edit --amend`, because
that `make texi` generates a version identifier that is based on the
`HEAD` commit, essentially `HEAD+1`.  But once you have ran `git
commit --amend` the commit that was previously the `HEAD` is no longer
part of the history leading to the new `HEAD`.  So the hash part would
now reference a replaced commit and the commit count would be off by
one.  When you are going to amend the generated changes, then you have
to use:

```
AMEND=t make texi
```

You have to do it from the command line, `C-c C-e i x` won't do the
right thing here.

Likewise if you are going to commit a release, then you have to use
e.g.:

```
RELEASE=2.12.0 make texi
```

# `ox-texinfo+` features

TODO

# Conventions

TODO

[`ox-texinfo+`]: https://github.com/tarsius/ox-texinfo-plus.git

2.1.0 will be released on the 1th of July
=========================================

Below you find instructions on how to install **`1.4.2`**, before the
release of `2.1.0`.

If you want to install the `2.0.50` pre-release now, then instead
follow [these](https://magit.vc/manual/magit/Installation.html)
instructions.

***

* [Installing from an Elpa archive](#installing-from-an-elpa-archive)
* [Updating to `1.4.2` for Melpa-Stable users](#updating-to-1.4.2-for-melpa-stable-users)
* [Installing from the `master` branch](#installing-from-the-master-branch)

Installing from an Elpa archive
===============================

Beginning with version 24.1 Emacs has a package manager known as
`package.el` which can install Emacs Lisp packages from one of several
available Elpa archives.

If you haven't used `package.el` before, then it would probably be a
good idea to read the
[documentation](https://www.gnu.org/software/emacs/manual/html_node/emacs/Packages.html).

Out of the box `package.el` is only configured to use the official GNU
Elpa archive.  Because Magit isn't a GNU project, it isn't available
from that archive.  But it is available from all three popular
third-party Elpa archives, Melpa, Melpa-Stable, and Marmalade.

To be able to install Magit you first have to tell `package.el` about
one of these archives, by adding the following to you init file.

**to use Melpa**

```lisp
(require 'package)
(add-to-list 'package-archives
             '("melpa" . "https://melpa.org/packages/") t)
```

**to use Melpa-stable**

```lisp
(require 'package)
(add-to-list 'package-archives
             '("melpa-stable" . "https://stable.melpa.org/packages/") t)
```

You can use multiple of these package archives at the same time, but
then you should learn about
[package pinning](https://www.gnu.org/software/emacs/manual/html_node/emacs/Package-Installation.html).

Once you have added your preferred archive, you need to fetch the
package list using:

<kbd>M-x package-refresh-contents RET</kbd>

Once you have done that, you can finally install Magit and its
dependencies using:

<kbd>M-x package-install RET magit RET</kbd>

If you are using Melpa-Stable or Marmalade this should install
something like `magit-1.4.0`, if you are using Melpa then a snapshot
such as `magit-20150401` is installed.

Updating to `1.4.2` for Melpa-Stable users
==========================================

For a while we have created snapshot tags such as `90150321`.  We did
this because otherwise Melpa-Stable would have considered `1.2.2` to
be the latest stable version, but really that's an obsolete release
and there just wasn't a current release.

Now that there is a somewhat current release you have to "downgrade"
to `1.4.2`.  To do so, first uninstall `magit-9015****`, quit Emacs,
start a new Emacs instance, and only then re-install Magit.  To be on
the safe side also uninstall `git-commit-mode` and `git-rebase-mode`
at the same time as `magit`.

If you are using Melpa *and* Melpa-Stable and would like to install
Magit from Melpa-Stable, then you have to pin it to that archive, by
adding this to your init file:

```lisp
(add-to-list 'package-pinned-packages '(magit . "melpa-stable"))
```

1. uninstall `magit`, `git-commit-mode`, and `git-rebase-mode`
2. maybe pin `magit` to Melpa-Stable
3. quit Emacs
4. start Emacs
5. install `magit`

Installing from the `master` branch
===================================

No development currently happens on `master`, so you probably don't
want to build the `master` version from the Git repository.  Instead
use `package.el` to install the current stable version, or install the
`next` version from the Git repository.

First install the dependencies, `git-commit-mode` and
`git-rebase-mode`.  You can do so by installing these packages using
`package.el` or by installing them from the [`magit/git-modes`]
repository.

VARIANT: To install `git-commit-mode` and `git-rebase-mode` from their
repository do this:

```sh
$ git clone --branch master git://github.com/magit/git-modes.git
$ cd git-modes
$ make lisp docs
```

To install `magit` from its repository, first clone it.  To make sure
you get the right branch, do it like this:

```sh
$ git clone --branch master git://github.com/magit/magit.git
```

Then you should byte compile the libraries and generate the
documentation, though that is not required:

```sh
$ make lisp docs
```

Unless `git-commit-mode` and `git-rebase-mode`were installed using
`package.el` or manually at `/path/to/magit/../git-modes`, then you
have to tell `make` where to find them, e.g.:

```sh
$ EFLAGS="-L /path/to/git-modes" make lisp docs
```

Then add this to your init file:

```lisp
(add-to-list 'load-path "/path/to/git-modes")
(add-to-list 'load-path "/path/to/magit")
(eval-after-load 'info
  '(progn (info-initialize)
          (add-to-list 'Info-directory-list "/path/to/magit/")))
(require 'magit)
```

If you are using an Emacs version before 24.3, then you also have to
install `cl-lib` and tell `make` as well as Emacs where to find it.

To view available make targets use:

```sh
$ make help
```

To update use:

```sh
$ git pull
$ make lisp docs
```

Before creating a pull request always run:

```sh
$ make lisp test
```

## FAQ

The list of frequently asked questions has been integrated into the
manual.  The manual is also available online - the page with FAQ
can be found [here](https://magit.vc/manual/magit/FAQ.html).

At times you will find a list of frequently *and recently* asked
questions below.  These questions are either only relevant for a short
period of time and therefore won't be added to the manual or they just
haven't been added to the manual yet.

----

### When committing from the command-line, then git-commit-mode isn't used

The reason for this is that `git-commit.el` has not been loaded yet and/or that the server has not been started yet. These things have always already been taken care of when you commit from Magit because in order to do so, Magit has to be loaded and doing that involves loading `git-commit` and starting the server.

If you want to commit from the command-line, then you have to take care of these things yourself. Your `init.el` file must contain:

```lisp
(require 'git-commit)
(server-mode)
```

Instead of `(require 'git-commit)` you may also use:

```lisp
(load "/path/to/magit-autoloads.el")
```

You might want to do that because loading `git-commit` causes large parts of Magit to be loaded.

There are also some variations of `(server-mode)` that you might want to try. Personally I use:

```lisp
(use-package server
  :config (or (server-running-p) (server-mode)))
```

Now you can use:

```
$ emacs&
$ EDITOR=emacsclient git commit
```

However you cannot use:

```
$ killall emacs
$ EDITOR="emacsclient --alternate-editor emacs" git commit
```

This will actually end up using `emacs`, not `emacsclient`. If you do this, then can still edit the commit message but `git-commit-mode` won't be used and you have to exit `emacs` to finish the process.

Paradox ahead. If you want to be able to use `emacsclient` to connect to a running `emacs` instance, even though no `emacs` instance is running, then you cannot use `emacsclient` directly. Instead you have to create a script which does something like this:

1. Try to use `emacsclient` (without using `--alternate-editor`). If that succeeds, do nothing else.
2. Start `emacs&` (`init.el` *must* call `server-start).
3. Try to use `emacsclient` again.

----

You might also be interested in the following pages here on the wiki.
They cover topics which many users need a little help with at first.

* [History Manipulation](https://github.com/magit/magit/wiki/History-Manipulation)
* [Pushing with Magit from Windows](https://github.com/magit/magit/wiki/Pushing-with-Magit-from-Windows)

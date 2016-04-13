## FAQ

The list of frequently asked questions has been integrated into the
manual.  The manual is also available online - the page with FAQ
can be found [here](https://magit.vc/manual/magit/FAQ.html).

At times you will find a list of frequently *and recently* asked
questions below.  These questions are either only relevant for a short
period of time and therefore won't be added to the manual or they just
haven't been added to the manual yet.

### `magit-status` sections sometimes/often/always collapse when staging (or unstaging, or refreshing, or...)

This typically happens on Windows and/or large repositories where producing and painting diffs takes longer than `magit-diff-expansion-threshold`.  The default is 1 second, try increasing it to a larger value.

### I'm on OSX and `<SOMETHING>` works from the command line, but not from Magit!

This usually occurs because Emacs doesn't have the same environment variables as your shell.  Try installing https://github.com/purcell/exec-path-from-shell.  By default it will synchronize `$PATH` which will help Magit find the same git as the one you are using on the shell.

If `<SOMETHING>` == passphrase caching with `gpg-agent` for commit signing, then you'll also need `$GPG_AGENT_INFO`.

----

You might also be interested in the following pages here on the wiki.
They cover topics which many users need a little help with at first.

* [History-Manipulation](https://github.com/magit/magit/wiki/History-Manipulation)
* [Pushing with Magit from Windows](https://github.com/magit/magit/wiki/Pushing-with-Magit-from-Windows)

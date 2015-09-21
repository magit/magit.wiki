## FAQ

The list of frequently asked questions has been integrated into the
manual.  The manual is also available online - the page with FAQ
can be found [here](http://magit.vc/manual/magit/FAQ.html).

At times you will find a list of frequently *and recently* asked
questions below.  These questions are either only relevant for a short
period of time and therefore won't be added to the manual or they just
haven't been added to the manual yet.

### Point is wrong in COMMIT_EDITMSG buffers!

Magit and `git-commit` don't fiddle with point in the buffer used to
write commit messages, so something else must be doing it.

You have probably globally enabled a mode which does restore point in
file-visiting buffers.  It might be a bit surprising, but when you
write a commit message, then you are actually editing a file.

So you have to figure out which package is doing.  `saveplace`,
`pointback`, and `session` are likely candidates.  These snippets
might help.

```elisp
(setq session-name-disable-regexp "\\(?:\\`'\\.git/[A-Z_]+\\'\\)")

(with-eval-after-load 'pointback
  (lambda ()
    (when (or git-commit-mode
              git-rebase-mode)
      (pointback-mode -1))))
```
### Where is the branch manager ?

Magit (prior to version 2.1.0) had a "branch manager" . This functionality is now found in `magit-show-refs-popup` bound to `y`. See also issue [#2017](https://github.com/magit/magit/issues/2017). The old binding `b v` has been temporarily restored for the sake of FAQ-resistant users. But that binding now also instructs the user to use `y` instead, and it will also go away again eventually.

### I changed several thousand files at once and now Magit is unusable

Magit is not expected to work under such conditions. It sure would be
nice if it did, and maybe some day it will. But for now I recommend
you use the command line to complete this one commit.

### Git is slow on Windows

http://www.lonecpluspluscoder.com/tag/git/ has some posts about improving performance by using the alternative "Git for Windows" installer, and Emacs integration thereof.

### I do not have and *cannot* install the pre-requisites for Magit 2.x

If there is no other option, you can still install the unsupported and obsolete version 1.x of Magit. See http://magit.vc/elpa/v1/

----

You might also be interested in the following pages here on the wiki.
They cover topics which many users need a little help with at first.

* [History-Manipulation](https://github.com/magit/magit/wiki/History-Manipulation)
* [Pushing with Magit from Windows](https://github.com/magit/magit/wiki/Pushing-with-Magit-from-Windows)

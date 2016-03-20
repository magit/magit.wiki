This page is dedicated to tips n' tricks. Feel free to add you own.

### A random selection of new features in v2.x

* commit
  * <kbd>c F</kbd> instant fixup
  * <kbd>c S</kbd> instant squash
  * Committing splits the window to show both the commit message and the relevant diff
 
* rebase
  * <kbd>r w</kbd> instantly reword old commit
  * <kbd>r s</kbd> instantly edit old commit
  * TRAMP support
  
* branches
  * The branch manager ("show refs") <kbd>y</kbd> shows how many commits each branch differs by

## Features you might have missed

### Ignoring whitespace changes in status diffs
<kbd>D -b g</kbd> 
Toggles the `--ignore-space-change` switch in the  `magit-diff-refresh-popup`.

### Compatibility table

This table shows the main changes to the default key bindings.

What                 | Before                | After
---------------------|-----------------------|----------------------
Branch manager       | <kbd>b v</kbd>        | <kbd>y</kbd>
Remote manager       | <kbd>M v</kbd>        | <kbd>M</kbd>
Complete log         | <kbd>l -al l</kbd>    | <kbd>l -a l</kbd>
Cycle section levels | (none)                | <kbd>C-Tab</kbd>
Interactive Rebase   | <kbd>E</kbd>          | <kbd>r e</kbd>

### History manipulation workflows

See [History Manipulation](https://github.com/magit/magit/wiki/History-Manipulation).
See [How to "Rewrite" in Magit 2.x](https://github.com/magit/magit/wiki/How-to-%22Rewrite%22-in-Magit-2.x)

## Useful code snippets

### Jump to status buffer while using ido to open a file

Similar to how it's possible to instead open a directory in dired while
completing a file name (using `C-d`) you can also instead bring up the
appropriate Magit status buffer.  This does require some setup, see
`ido-enter-magit-status`'s doc-string.

### Show staged and unstaged changes, but nothing else

```lisp
(define-derived-mode magit-staging-mode magit-status-mode "Magit staging"
  "Mode for showing staged and unstaged changes."
  :group 'magit-status)

(defun magit-staging-refresh-buffer ()
  (magit-insert-section (status)
    (magit-insert-unstaged-changes)
    (magit-insert-staged-changes)))

(defun magit-staging ()
  (interactive)
  (magit-mode-setup #'magit-staging-mode))
```

Also see https://github.com/magit/magit/issues/2219.

### Ask for confirmation before pushing to origin/master

The convenient keybindings for magit actions can make it awfully easy to unintentionally do something bad that you would never do if you had to type out the git commands, and pushing to upstream -- typically `origin/master` -- isn't always easy to recover from.

The following advice adds a `yes-or-no-p` query to the `magit-push-current-to-upstream` command (i.e. the `P u` binding). If you generally want to push to your push remote, and only occasionally want to push to upstream, you may find this a convenient safety net.


```
;; Protect against accident pushes to upstream
(defadvice magit-push-current-to-upstream
    (around my-protect-accidental-magit-push-current-to-upstream)
  "Protect against accidental push to upstream.

Causes `magit-git-push' to ask the user for confirmation first."
  (let ((my-magit-ask-before-push t))
    ad-do-it))

(defadvice magit-git-push (around my-protect-accidental-magit-git-push)
  "Maybe ask the user for confirmation before pushing.

Advice to `magit-push-current-to-upstream' triggers this query."
  (if (bound-and-true-p my-magit-ask-before-push)
      ;; Arglist is (BRANCH TARGET ARGS)
      (if (yes-or-no-p (format "Push %s branch upstream to %s? "
                               (ad-get-arg 0) (ad-get-arg 1)))
          ad-do-it
        (error "Push to upstream aborted by user"))
    ad-do-it))

(ad-activate 'magit-push-current-to-upstream)
(ad-activate 'magit-git-push)
```

### Prevent accidental checkouts from the branch/ref manager

I kept on typing `RET` in the ref manager buffer, expecting to view the HEAD commit of the branch in question, and finding that I'd checked it out instead, which is quite time-consuming to do (and then revert) when you have a large repository + old refs + many tracked buffers visited.

One option is to make `RET` actually show the commit for that reference:

```
(define-key magit-branch-section-map "\r" 'magit-show-commit)
(define-key magit-tag-section-map "\r" 'magit-show-commit)
```

Another option is to make magit ask for confirmation before performing a checkout:

```
(defadvice magit-visit-ref (around my-protect-accidental-checkout)
  "Protect against expensive accidental checkout of a reference."
  (if (derived-mode-p 'magit-refs-mode)
      (if (y-or-n-p "Checkout reference? ")
          ad-do-it
        (message "Aborted."))
    ad-do-it))

(ad-activate 'magit-visit-ref)
```

## Performance hints

Also see the performance hints [in the manual](http://magit.vc/manual/magit/Performance.html).

### Performance with virtualbox-mounted directories is bad

According to [#2108](https://github.com/magit/magit/issues/2108) Git has the same issue and using ext2 helps.
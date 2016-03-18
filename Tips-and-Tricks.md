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

## Performance hints

Also see the performance hints [in the manual](http://magit.vc/manual/magit/Performance.html).

### Performance with virtualbox-mounted directories is bad

According to [#2108](https://github.com/magit/magit/issues/2108) Git has the same issue and using ext2 helps.
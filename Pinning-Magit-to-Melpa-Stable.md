# Magit no longer supports Emacs 24

Magit `2.13` is the last feature release that support Emacs `24.4` and
`24.5`.  Magit `2.13.n` bugfix releases will continue to support these
versions, but the next feature release, Magit `2.90`, will not.

Magit's `master` branch, which is used for development, also no longer
supports Emacs `24`.  This is the branch from which the snapshot
packages on Melpa are build.  If you cannot update to Emacs `25.3` (or
better yet the recently released `26.1`) then you have to **pin**
Magit to **Melpa-Stable**.

Melpa-Stable is similar to Melpa, but instead of snapshot packages
that use a timestamp as the version string, it is build from tagged
releases.

For version `2.13.0` we will use the tag `v2.13.0`.  For previous
releases we used tags like `2.12.0` (without the `v` prefix).  And for
some time `:regexp "^[0-9][.0-9]*$"` will be set in Magit's Melpa
recipe in order to ignore version tags beginning with `v`.

But this is a temporary kludge.  In about three months Melpa-Stable
will also feature `v2.9n.n` releases and eventually `v3.0.0`.

# Pinning Magit to Melpa-Stable

To pin Magit and some related packages to Melpa-Stable, you have to do
the following.

1. If you haven't added Melpa-Stable to `package-archives` yet, then
   you have to do so now.  Add Melpa-Stable the same way you have
   added Melpa.  The simplest form to do so is:
   
   ```lisp
   (add-to-list 'package-archives
                '("melpa-stable" . "https://stable.melpa.org/packages/")
                t)
   ```
   
2. Add Magit and the other packages to `package-pinned-packages`.
   
   ```lisp
   (add-to-list 'package-pinned-packages '(magit . "melpa-stable"))

   (add-to-list 'package-pinned-packages '(ghub . "melpa-stable"))
   (add-to-list 'package-pinned-packages '(git-commit . "melpa-stable"))
   (add-to-list 'package-pinned-packages '(magit-popup . "melpa-stable"))
   (add-to-list 'package-pinned-packages '(with-editor . "melpa-stable"))
   ```
   
   Right now these other packages still support Emacs `24.4` and `24.5`,
   but that might change, so it is better to pin them now too.
   
3. Uninstall and then reinstall the pinned packages.

   ```
   M-x package-delete RET magit RET

   M-x package-delete RET ghub RET
   M-x package-delete RET git-commit RET
   M-x package-delete RET magit-popup RET
   M-x package-delete RET with-editor RET

   M-x package-install RET magit RET
   ```
   
   This is necessary because otherwise you would get stuck on snapshot
   versions such as `20180601.1234`, instead of "downgrading" to
   `2.13.0`.  Eventually a `2.13.1` bugfix release will be created and
   if you haven't installed `2.13.0` by then, then you will be stock
   on a snapshot version (because Melpa-style snapshot version strings
   are always higher versions according to `version<` et al. than any
   released version).

# Notes

* I plan to create more bugfix releases in the `2.13.n` series, than
  for older release series.  I won't create a release after every
  minor bugfix though.  I probably won't create release notes and
  tarballs for each and every of these bugfix releases (because in the
  past I would not even have created a release).
  
* I am not a `package.el` expert - if you have anything to add, then
  feal free to edit this page.
  
* You might want to come back to this page for updates.

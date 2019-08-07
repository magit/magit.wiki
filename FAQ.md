## FAQ

The list of frequently asked questions has been integrated into the
manual.  The manual is also available online - the page with FAQ
can be found [here](https://magit.vc/manual/magit/FAQ.html).

At times you will find a list of frequently *and recently* asked
questions below.  These questions are either only relevant for a short
period of time and therefore won't be added to the manual or they just
haven't been added to the manual yet.

----

### Unable to stage/apply individual hunks when connected from Windows to a remote machine using Tramp

There appears a problem with `process-send-eof` in this scenario, as mentioned at the end of `tramp-tests.el`. I have contacted the Tramp maintainer about this. For now this unfortunately means that it just doesn't work and we cannot do anything about it. If you have more information, then please comment on https://github.com/magit/magit/issues/3624.

----

### Saving user settings in the new `transient` mode.

In the older magit-popup mode, it was possible to save user settings (e.g. setting the gpg signing key for commits) by using `C-c C-c` in the magit-popup.  This would dismiss the popup, but save the settings as the defaults for future popups.

When switching to `transient` mode, this functionality is now available via `C-x C-s` instead; the `C-x` prefix has other options as well in `transient` mode, which will be displayed when it is typed.  See https://magit.vc/manual/transient/Saving-Values.html#Saving-Values for more details.


----

You might also be interested in the following pages here on the wiki.
They cover topics which many users need a little help with at first.

* [History Manipulation](https://github.com/magit/magit/wiki/History-Manipulation)
* [Pushing with Magit from Windows](https://github.com/magit/magit/wiki/Pushing-with-Magit-from-Windows)

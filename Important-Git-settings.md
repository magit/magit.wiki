This is basically a very rough draft for a blog post I need to write eventually.

## `branch.autoSetupMerge = always`

>            Tells git branch and git checkout to set up
>            new branches so that git-pull(1) will appropriately merge
>            from the starting point branch. Note that even if this
>            option is not set, this behavior can be chosen per-branch
>            using the --track and --no-track options. The valid
>            settings are: false — no automatic setup is done; true —
>            automatic setup is done when the starting point is a
>            remote-tracking branch; always — automatic setup is done
>            when the starting point is either a local branch or
>            remote-tracking branch.  This option defaults to true.

Also see https://github.com/magit/forge/issues/63.

## `diff.<type>.xfuncname`

See https://github.com/magit/magit/issues/3706.

**This is completely unfinished.** [Here](https://github.com/magit/magit/issues/1743#issuecomment-76592075) you can find an earlier attempts to explain this using just words.

----

Here I try to provide a demo of how a Ediff session with only only to
buffers is insufficient to stage, unstage, or discard changes.  For a
vcs that doesn't have a concept of an index, two buffers are
sufficient, but this is Git.

To keep things simple we will do all setup, including "editing files"
in a shell. E.g.

```
echo edit > file
```

Because the insufficient commands that you are requesting do not
exist, we always use `magit-ediff-stage`.

The simplest way to do this is to move to the appropriate file in the
"Staged changes" or "Unstaged changes" section in the status buffer
and then pressing <kbd>e</kbd>.  All we do in Magit is moving around
in the status buffer, possibly refreshing with <kbd>g</kbd>, and then
invoking an ediff session using <kbd>g</kbd>.

From here on all mentioned <kbd>k e y</kbd> bindings are run in the
control buffer of the Ediff session.

The buffers that are visible in the session are presented like this
(I tried using markdown tables but github did not cooperate):

```
| V | T | type  | content |
|---+---+-------+---------|
| . | A | HEAD  | HEAD    |
| + | B | index | HEAD    |
| + | C | file  | edit    |
```

* V: whether the buffer is "visible" (`+`), or not (`.`).  We are
  using a three-buffer session to emulate what would be possible in a
  two-buffer session.  Just pretend the invisible buffer is not there.
  We cannot copy any information from it into another buffer, and we
  cannot even look at it to derive information.
* T: the one letter Ediff name of the buffer.
* type: what information this buffer shows
* content: the content of the buffer.

---

* initial setup

  ```
  git init .
  echo HEAD > file
  git add file
  git commit -m HEAD
  ```

* staging session

  * setup `echo edit > file`
  * start session

  ```
  | V | T | type  | content |
  |---+---+-------+---------|
  | . | A | HEAD  | HEAD    |
  | + | B | index | HEAD    |
  | + | C | file  | edit    |
  ```
  
  * goto change: <kbd>n</kbd> *(I will omit this below.)*
  * stage: <kbd>cb</kbd> (copy `C(file)=edit` to `B(index)`)

  We have successfully staged.

  Now lets unstage that again in the same session.

  ```
  | V | T | type  | content |
  |---+---+-------+---------|
  | . | A | HEAD  | HEAD    |
  | + | B | index | edit    |
  | + | C | file  | edit    |
  ```

  * unstage: <kbd>rb</kbd>

  ```
  | V | T | type  | content |
  |---+---+-------+---------|
  | . | A | HEAD  | HEAD    |
  | + | B | index | HEAD    |
  | + | C | file  | edit    |
  ```

  We restored `B(index)` from some **invisible** state. (NOT GOOD)

  > If we had access to `A(HEAD)` we could have used <kbd>ab</kbd>
  > (copy `A(HEAD)=HEAD` to `B(index)`).  That way we would have known
  > beforehand what would happen without having to rely on memory.

* unstaging session

  Now lets unstage in a separate session.

  * setup: `git add file`
  * start session

  ```
  | V | T | type  | content |
  |---+---+-------+---------|
  | . | A | HEAD  | HEAD    |
  | + | B | index | edit    |
  | + | C | file  | edit    |
  ```

  We cannot use <kbd>rb</kbd> as before to unstage because there is no
  previous state in this session that we could revert to.  Therefore
  there is no way to unstage arbitrary changes with this setup.  Only
  changes that were previously staged **in the same session** can be
  unstaged again. (BAD)

  > If we had access to `A(HEAD)` we could have used <kbd>ab</kbd>
  > (copy `A(HEAD)=HEAD` to `B(index)`).

  So lets use different buffers.  We obviously need buffer `B(index)`
  because unstaging is "removing a change from the index" and we need
  access to the place we remove a change from.
  
  For the other buffer we already tried `A(HEAD)` so now we use
  `C(file)`.

  * setup: (none)
  * start session

  ```
  | V | T | type  | content |
  |---+---+-------+---------|
  | + | A | HEAD  | HEAD    |
  | + | B | index | edit    |
  | . | C | file  | edit    |
  ```

  * unstage: <kbd>ab</kbd>

  ```
  | V | T | type  | content |
  |---+---+-------+---------|
  | + | A | HEAD  | HEAD    |
  | + | B | index | HEAD    |
  | . | C | file  | edit    |
  ```

  We have successfully unstaged.

  Now lets stage that again.

It currently doesn't work.  The following advice might make it work, but possibly not.  You're pretty much on your own here.

```elisp
(defun let-bind-emacsclient-executable (fun &rest args)
  (let ((with-editor-emacsclient-executable
         (shell-command-to-string
          (format "cygpath -w %s" ; Convert to w32 path for git.
                  (shell-quote-argument
                   with-editor-emacsclient-executable))))
        (shell-file-name "cmdproxy")) ; Make sure we use w32 style shell-quoting.
    (apply fun args)))
(advice-add 'magit-run-git-with-editor :around #'let-bind-emacsclient-executable)
```
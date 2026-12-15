# 2.0.0



* **BREAKING** ``mulle_spawn_run`` is gone: ``mulle_spawn_open`` is now the only spawn, and reading a child's output is the caller's job
* **BREAKING** `struct `mulle_spawn_result`` no longer captures output and holds nothing to free; `wait` and `close` report only the child's fate, and ``mulle_spawn_result_init`` drops its allocator argument
* document terminal support: POSIX ``options.new_session`` gives the child a controlling terminal, Windows `options.conpty` runs it on a pseudoconsole with a configurable size
* add examples for a pty shell on POSIX and a console program on Windows


feature: add ``mulle_spawn_run`` for capturing a program's output under a deadline

* new ``mulle_spawn_run(` argv, timeout, result)` runs a program and returns with its output already captured; ``mulle_spawn_open`` remains the call for starting a program you want to keep talking to
* ``mulle_spawn_result`` carries the captured `output` buffer, its `length`, the `status` and ``exit_code`;` ``mulle_spawn_result_init`/`mulle_spawn_result_done`` manage its allocator-backed lifetime
* the captured output is NUL terminated for convenience, with `length` as the truth
* the deadline is now enforced unconditionally: a child that outlives it is killed (`TerminateProcess` on Windows, `SIGKILL` on POSIX) and whatever it printed beforehand is still returned
* on Windows the `\r` of a `\r\n` pair is stripped -- the inverse of the CRT's translation and nothing else -- so a child that printed `a\nb\n` reads as `a\nb\n` on every platform, while a lone `\r` and a deliberate `\r\n` are preserved


feature: unify child spawning on handles and add pseudoterminal support

* **BREAKING** ``mulle_spawn_run`` is removed; start every child with ``mulle_spawn_open`` and read its output from the returned descriptors
* **BREAKING** `struct `mulle_spawn_result`` no longer carries `output`/`length`, ``mulle_spawn_result_done`` is gone, and ``mulle_spawn_result_init`` takes no allocator
* add ``MULLE_SPAWN_DISCARD`` to send a stream to the null device instead of a descriptor
* add ``new_session`` option on POSIX to make the child a session leader with its stdin descriptor as controlling terminal
* add ConPTY support on Windows via `conpty`, ``conpty_columns`` and ``conpty_rows`,` returning the terminal's master side
* ``mulle_spawn_wait`` now reports only the child's fate; a caller enforces a deadline by calling `terminate` then `wait`
* Windows output is passed through byte-for-byte, dropping the old `\r\n` rewriting


# 1.0.0

Various small improvements

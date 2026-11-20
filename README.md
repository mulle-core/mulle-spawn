# mulle-spawn

#### 🛸 Run a program, talk to it, outlive it if need be

One cross-platform call for getting a second process, without `fork()`, without
`system()` and without a shell: it **starts a program and keeps it**, hands you
its standard streams as descriptors, and tells you how it ended. mulle-spawn
does not collect the child's output for you -- you read what you asked for.

mulle-spawn exists because `fork()` is the one thing you cannot abstract over a
Windows and a POSIX build, and because the interesting cases are not "run a
program" but "run a program that may never come back". `CreateProcess` on
Windows and `fork`/`execvp` on POSIX are the two implementations; the API above
them is the same on both, down to which byte reaches you.

There is one shape -- a handle -- and two directions to use it: read the
descriptors the way you like (a shell, a filter, a protocol), or ask for
`MULLE_SPAWN_DISCARD` and let the output go to the null device. `wait`/`close`
report the fate either way.

| | `mulle_spawn_open` |
|---|---|
| comes back | as soon as the child runs |
| `stdout` | a descriptor, for you to read (or discard) |
| what you hold | a handle: descriptors and a pid |
| ends with | `terminate`/`close`, which reap |

It is not a shell. There is no globbing, no redirection and no `PATH` search
beyond what the platform does for you: `argv` is passed through as the words you
gave, which is all a program needs and all it should assume.


| Release Version                                       | Release Notes  | AI Documentation
|-------------------------------------------------------|----------------|---------------
| ![Mulle kybernetiK tag](https://img.shields.io/github/tag/mulle-core/mulle-spawn.svg) ![standard: C11](pix/c11.svg) ![apis: xopen/windows](pix/apis-xopen-windows.svg) ![memory: allocator](pix/memory-allocator.svg) ![threads: threadsafe](pix/thread-threadsafe.svg) [![Build Status](https://github.com/mulle-core/mulle-spawn/workflows/CI/badge.svg)](//github.com/mulle-core/mulle-spawn/actions) | [RELEASENOTES](RELEASENOTES.md) | [DeepWiki for mulle-spawn](https://deepwiki.com/mulle-core/mulle-spawn)


## API Guide

### Run a program and read what it said

```c
#include <mulle-spawn/mulle-spawn.h>

struct mulle_spawn_handle   h;
struct mulle_spawn_result   r;
char                        buf[ 256];
char                        *argv[ 3];
ssize_t                     n;

argv[ 0] = "/usr/bin/uname";
argv[ 1] = "-s";
argv[ 2] = NULL;

// a stdout pipe for me to read; stdin and stderr stay the parent's
if( mulle_spawn_open( &h, argv, MULLE_SPAWN_INHERIT, MULLE_SPAWN_PIPE,
                      MULLE_SPAWN_INHERIT) == -1)
{
   // nothing ran at all: no such program, or no process to be had
   // errno says why (POSIX)
   return;
}

// the output is yours to read: this is the "capture" the caller does itself
n = read( h.out, buf, sizeof( buf) - 1);
if( n < 0)
   n = 0;
buf[ n] = 0;
close( h.out);
h.out = -1;                                  // so close does not close it twice

// wait enforces no deadline on its own; pass one if the child may hang
if( mulle_spawn_wait( &h, 5.0, &r) != 1)
{
   mulle_spawn_terminate( &h);               // it did not stop, end it
   mulle_spawn_wait( &h, 5.0, &r);
}

printf( "status %d, exit %d, said <%s>\n", r.status, r.exit_code, buf);

mulle_spawn_close( &h, NULL);                // reaps; leaves nothing behind
```

Reading to EOF before waiting is what keeps a chatty child from blocking on a
full pipe; whether you loop, buffer, or stream is your decision, not the
library's.

### Run yourself again

The pattern this library was extracted for: a program that wants a *fresh
process* of itself, one that shares nothing, so a crash or a hang cannot take
the caller with it.

```c
char   self[ 1024];
char   *argv[ 3];

if( mulle_spawn_get_executable_path( self, sizeof( self)) > 0)
{
   argv[ 0] = self;
   argv[ 1] = "--child";
   argv[ 2] = NULL;

   mulle_spawn_open( &h, argv, MULLE_SPAWN_INHERIT, MULLE_SPAWN_DISCARD,
                     MULLE_SPAWN_INHERIT);
   mulle_spawn_wait( &h, MULLE_SPAWN_NO_TIMEOUT, &r);
   mulle_spawn_close( &h, NULL);
}
```

### A child that may not come back

```c
// one second, or not at all -- but the deadline is the caller's to enforce:
// wait for it, and if the child is still there, end it.
mulle_spawn_open( &h, argv, MULLE_SPAWN_INHERIT, MULLE_SPAWN_PIPE,
                  MULLE_SPAWN_INHERIT);

if( mulle_spawn_wait( &h, 1.0, &r) == 0)
{
   mulle_spawn_terminate( &h);                // TerminateProcess / SIGTERM
   mulle_spawn_wait( &h, 5.0, &r);
}
// whatever it printed before that is still in the pipe for you to read, and
// that is usually the answer you were waiting for.
```

### Start a program and keep talking to it

A server, a filter, a REPL: anything you intend to converse with wants the
spawn, not the result. `open` gives back its standard streams as descriptors and
the child stays alive; `wait` is how you find out that it stopped.

```c
struct mulle_spawn_handle   h;
char                        buf[ 256];

// argv, then the fate of the child's stdin, stdout and stderr, in that order
if( mulle_spawn_open( &h, argv, MULLE_SPAWN_PIPE, MULLE_SPAWN_PIPE,
                      MULLE_SPAWN_INHERIT) == 0)
{
   write( h.out, "PING\r\n", 6);            // h.out is binary; _write on Windows
   n = read( h.in, buf, sizeof( buf));

   mulle_spawn_terminate( &h);               // SIGTERM / TerminateProcess
   mulle_spawn_wait( &h, 5.0, &r);           // reap it; 0 if it is still running
   mulle_spawn_close( &h, NULL);             // always leaves nothing behind
}
```

`MULLE_SPAWN_PIPE` puts a descriptor in the handle, `MULLE_SPAWN_INHERIT`
leaves the parent's own stream alone, `MULLE_SPAWN_DISCARD` sends it to the
null device, and `MULLE_SPAWN_DESCRIPTOR` gives the child one of yours. Note
which way round the names read: `in` is what the child *reads*, `out` is what
it *writes*, which is the child's point of view.

A handle deliberately does not capture. There is one reader for a pipe and here
you are it; `wait` and `close` report the child's fate and nothing else -- the
stream was yours.

`open` returns 0 only once the program is actually running, so you never have to
tell "cannot start it" from "it started and died at once" by reading a pipe that
closed. `-1` means no process was created, nothing is left open, and on POSIX
`errno` says why. (The one thing this cannot cover is a Windows process that
dies a moment later for want of a DLL -- a failure `CreateProcessW` does not
report.) A program that cannot be *executed* is refused on both platforms.

`close` is safe on a handle that was never opened, and `terminate` does not
wait, so a child that tidies up first gets its chance: terminate, wait, close.
If you close a descriptor yourself, set the field to `-1` so `close` does not
close it twice -- descriptor numbers get reused.

### Giving the child an environment

`mulle_spawn_open` starts a child that inherits your environment, because that
is what every caller has wanted so far. When one does not, the same call takes
a description of the launch instead of the three modes:

```c
struct mulle_spawn_options   options;
char                         *env[ 2];

env[ 0] = "PATH=/usr/bin:/bin";
env[ 1] = NULL;

mulle_spawn_options_init( &options);
options.env      = env;
options.out_mode = MULLE_SPAWN_PIPE;

mulle_spawn_open_with_options( &h, argv, &options);
```

`env` is `execve`'s `envp`, NULL terminated, and it *replaces* your environment
rather than being merged into it: `NULL` means "mine", `{ NULL }` means "none at
all". A replaced `PATH` is also the one `argv[ 0]` is looked up in, so a child
meant to run under a different environment is found the way that environment
would find it. The array is not copied -- it has to stay valid until `open`
returns, which is when the child receives it.

### The directory the child runs in

The same struct names where the child starts:

```c
options.directory = "/tmp";
```

`NULL` is the directory it would have inherited. A named one is entered before
the program is looked up, so a relative `argv[ 0]` is resolved against it, and
the rest of this call's arguments are unaffected -- `mulle_spawn_open_with_options`
never changes *your* working directory, only the child's.

A directory that is not there fails the launch, rather than starting the
program in the wrong place: two children that ran in different directories look
exactly alike afterwards, which is the failure this field exists to prevent.
The complaint is the parent's, before anything is created, on POSIX with
`errno` saying why (`ENOENT`, `ENOTDIR`, `EACCES`) -- a child that choked on the
directory and exited would report the same thing as a child that ran and
returned 1. On Windows `CreateProcessW` refuses it itself through
`lpCurrentDirectory`.

### Giving the child a descriptor of your own

A pipe you did not make is the fourth mode, and it is the one `NSPipe` and file
redirection need: `MULLE_SPAWN_PIPE` can only ever create a *new* pipe and hand
you an end of it, while a file, a socket, or a pipe somebody else made is
`MULLE_SPAWN_DESCRIPTOR`, which gives the child the descriptor named in the same
struct.

```c
int   fds[ 2];

pipe( fds);                            /* or _pipe( fds, 4096, _O_BINARY) */

mulle_spawn_options_init( &options);
options.out_mode       = MULLE_SPAWN_DESCRIPTOR;
options.out_descriptor = fds[ 1];

mulle_spawn_open_with_options( &h, argv, &options);
mulle_spawn_wait( &h, 5.0, NULL);
mulle_spawn_close( &h, NULL);          /* does not close fds[ 1] */

n = read( fds[ 0], buf, sizeof( buf));
```

The descriptor stays yours. The child is given a copy of it, the handle does not
take it over, and neither `close` nor `detach` closes it -- so a caller that
goes on reading and writing the same file afterwards is not surprised. It is
also why the handle's own `in`, `out` and `err` stay -1 in that mode: nothing was
made for you, so there is nothing for the handle to own.

Waiting before closing is not a formality here. `close` terminates a child that
is still running, and a child that has been killed never flushes what it
printed -- so the reader above would find an empty pipe and blame the launch.

A descriptor that is not open fails the launch rather than starting a child that
dies on its first write: on POSIX it is checked in the parent and `errno` is
`EBADF`, and on Windows there is no inheritable handle to pass on and
`CreateProcessW` is refused.

### A child that outlives the handle

`close` is the right verb for a helper you started and are done with, and the
wrong one for a child that is meant to outlive you -- a daemon, or a relauncher
that starts something and exits. `detach` does neither of the two things close
does: it does not terminate the child and it does not wait for it.

```c
unsigned long   pid;

pid = h.pid;                 /* read it first: detach empties the handle */
mulle_spawn_detach( &h);     /* descriptors closed, child neither killed nor reaped */
```

The descriptors this handle held are closed, so nothing of yours is left in the
child's streams, and the child goes on running. What is given up is its fate:
nothing here will ever wait for it again, so on POSIX it becomes an orphan for
init to reap, and on Windows its exit code is never collected by anybody.
Afterwards `wait`, `terminate` and `close` on that handle have nothing to act on
and report it as an error rather than pretending otherwise.

### Stopping a child, and moving again

Three calls, one signal each where there are signals:

```c
mulle_spawn_interrupt( &h);    /* SIGINT / CTRL_BREAK: "please stop" */
mulle_spawn_suspend( &h);      /* SIGSTOP / NtSuspendProcess */
mulle_spawn_resume( &h);       /* SIGCONT / NtResumeProcess */
```

`interrupt` is the cooperative one, and it is deliberately not `terminate`: it
asks, and a child that handles the signal is expected to survive it. On Windows
that question needs a target -- Ctrl+Break is addressed to a console process
*group* -- so a child gets one only if the launch asked for it
(`options.new_process_group`), and without it `interrupt` returns -1 with
`errno` as `ENOTSUP` rather than signalling the console this process is sitting
on, which would include this process. The flag is opt-in because it also turns
off the child's own Ctrl+C handling.

`suspend` and `resume` are a stop and a go. `SIGSTOP` cannot be caught or
ignored, so a suspended child is really suspended; the Windows call is
`NtSuspendProcess`, resolved out of `ntdll` the lazy way, and a system that does
not export it gets -1 with `ENOTSUP` instead of a comfortable lie.

A stopped child is still a running child: `wait` reports it as running, and
`close` still ends it. What `terminate` does to a stopped child is the one thing
the platforms disagree about -- Linux holds the signal until the process is
continued, Darwin ends it there and then -- so a caller who suspends and then
terminates should not expect the same answer everywhere.

Where a child *was* terminated, the wait that follows says so: the status is
`mulle_spawn_terminated` on both platforms. On POSIX you also get the signal
that did it, because there is one to report; Windows has none, and used to
answer with an exit code of 1 -- indistinguishable from a child that exited 1 by
itself, which is exactly what an `NSTask` port was already tripping over.

`struct mulle_spawn_options` is the shape this grows in: `env`, `directory`,
a descriptor per stream and the process group today, and the rest of what a
launch can be set to as it arrives. A zeroed struct *is* the default, which is
why `mulle_spawn_open( h, argv, in_mode, out_mode, err_mode)` is
exactly this call with a zeroed struct and those three modes.

Output and termination are independent on purpose. A child that printed
something and *then* hung leaves that output in the pipe for you to read, and
`mulle_spawn_terminated` in `status`; a caller that asked a question usually
wants the bytes, a caller measuring liveness usually wants the status.


## What you get, and what you do not

| | |
|---|---|
| `stdout` | **yours to read**, through a descriptor you asked for (`MULLE_SPAWN_PIPE`), or sent to the null device (`MULLE_SPAWN_DISCARD`). The bytes are exactly what the child wrote -- mulle-spawn does not buffer or reinterpret them. |
| `stdin`, `stderr` | **inherited unchanged** by default. `stderr` is left alone deliberately: that is where the child's complaints belong, and where your own diagnostics must survive it. |
| deadline | **the caller's to enforce.** `wait` waits up to a timeout; if the child is still there, `terminate` and `wait` again. There is no cooperative shutdown, because the cases worth covering are the ones that cannot cooperate. |
| `argv` | passed through as written. On Windows it is quoted for `CreateProcessW`, so paths with spaces work. |

Two platform differences are reconciled rather than exposed:

* **The exit of a program that cannot be run.** POSIX reports it as the child
  exiting 127, the convention a shell uses, and says so on `stderr`. Windows
  has no such exit code to give, so the same situation arrives as
  `mulle_spawn_open` returning -1. Check the return value, not the exit code,
  if you care.
* **Newlines.** A Windows CRT writes `\r\n` for every `\n` the program wrote,
  and that is what arrives down the pipe. mulle-spawn passes those bytes through
  untouched: a caller that needs `\n` on both platforms (a text reader) makes its
  own child use binary mode, as a portable protocol would. A lone `\r` stays a
  lone `\r`, and a deliberate `\r\n` stays `\r\n`.

`signal_number` is POSIX by definition and stays 0 wherever there are no
signals. On Windows a crashing child is a non-zero `exit_code`, which is what
the platform actually knows.


## Documentation & Guides

* [API Summary](asset/dox/api/toc)




### You are here

![Overview](overview.dot.svg)





## Add

mulle-spawn is a component of the [mulle-core](//github.com/mulle-core/mulle-core) library. So in your code include the mulle-core umbrella header:

``` c
#include <mulle-core/mulle-core.h>
```

### Add mulle-core to a cmake project

Add mulle-core to your `CMakeLists.txt` with
[FetchContent](https://cmake.org/cmake/help/latest/module/FetchContent.html):

``` cmake
include( FetchContent)

set( MULLE__CORE_TAG "master" CACHE STRING "branch or tag to fetch mulle-core from")

FetchContent_Declare( MULLE__CORE
   GIT_REPOSITORY https://github.com/mulle-core/mulle-core.git
   GIT_TAG        "${MULLE__CORE_TAG}")
FetchContent_MakeAvailable( MULLE__CORE)

target_link_libraries( ${PROJECT_NAME} PRIVATE mulle-core)
```


### Add mulle-core to a mulle-sde project

``` sh
mulle-sde add github:mulle-core/mulle-core
```

### Embed mulle-spawn with clib

``` sh
clib install --out src mulle-core/mulle-spawn
```

Append `src` to your include path (e.g. add `-isystem src`  to your `CFLAGS`)
and compile all the sources that were downloaded.

## Install

Use [mulle-sde](//github.com/mulle-sde) to build and install mulle-spawn and all dependencies:

``` sh
mulle-sde install --prefix /usr/local \
   https://github.com/mulle-core/mulle-spawn/archive/latest.tar.gz
```

### Manual Installation

Install the requirements:

| Requirements                                 | Description
|----------------------------------------------|-----------------------
| [mulle-c11](https://github.com/mulle-c/mulle-c11)             | 🔀 Cross-platform C compiler glue (and some cpp conveniences)
| [mulle-allocator](https://github.com/mulle-c/mulle-allocator)             | 🔄 Flexible C memory allocation scheme
| [mulle-time](https://github.com/mulle-core/mulle-time)             | 🕕 Simple time types with arithmetic on timespec and timeval

Download the latest [tar](https://github.com/mulle-core/mulle-spawn/archive/refs/tags/latest.tar.gz) or [zip](https://github.com/mulle-core/mulle-spawn/archive/refs/tags/latest.zip) archive and unpack it.

Install **mulle-spawn** into `/usr/local` with [cmake](https://cmake.org):

``` sh
PREFIX_DIR="/usr/local"
cmake -B build                               \
      -DMULLE_SDK_PATH="${PREFIX_DIR}"       \
      -DCMAKE_INSTALL_PREFIX="${PREFIX_DIR}" \
      -DCMAKE_PREFIX_PATH="${PREFIX_DIR}"    \
      -DCMAKE_BUILD_TYPE=Release &&
cmake --build build --config Release &&
cmake --install build --config Release
```


## Author

[Nat!](https://mulle-kybernetik.com/weblog) for Mulle kybernetiK  




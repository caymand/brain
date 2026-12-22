# 9P and Plan 9: from file servers to CPU servers

A reading guide to 9P, file servers and CPU servers, and how Plan 9 ties
them together, so you can implement 9P yourself and build servers that
just look like files.

Follow the steps in order. Each step says what to read, which code
goes with it, and something to try. Steps 1-4 are enough to write your
own 9P server; steps 5-9 show how Plan 9 builds a whole distributed
system out of it.

Everything below is clickable in acme:

    right-click a path          opens the file (at the line, if it ends in :123)
    right-click walk(5)         opens the manual page in acme
    right-click a .pdf          opens it in the system PDF viewer

To open everything in a step at once, select the step and middle-click

    >Refs

(type it in a tag or in the text). From a shell: `cat README.md | Refs`

The papers are read the Plan 9 way: troff formats the original source
into an acme window. Middle-click

    docs/papers/Paper names.ms

It works from any window; files are relative to docs/plan9/sys/doc.
The window, docs/papers/+names, has no file behind it, so acme's Dump
saves its text and where your cursor is, and Load takes you back
there: click where you stopped reading before you Dump. Its tag holds
the Edit command that formats it again. The .txt files in docs/papers
are the same output, made with `mk`.

For a typeset PDF of the same source, with figures, middle-click

    docs/papers/Pdf 9.ms

or select a .ms name anywhere and 2-1 chord on docs/papers/Pdf. It runs
mk (pdfs/<name>.pdf in docs/papers, remade only when the source is newer)
and plumbs the result to the PDF viewer.


## The big idea, briefly

1. Every resource is a file: screen, mouse, network, processes, acme
   windows. A "server" is just a program that answers 9P messages about
   a file tree.
2. Every process has its own name space: a file tree assembled with
   `mount` (attach a 9P server somewhere) and `bind` (rearrange what is
   already there).
3. The kernel turns every file system call into 9P. A program cannot
   tell whether a file comes from a disk, another machine, or a program
   computing the answer.
4. So "file server", "CPU server" and "terminal" are just roles:
   - file server: a 9P server with a disk behind it.
   - CPU server: you run `cpu`, your terminal's name space is exported
     with exportfs and mounted on /mnt/term over there. Programs run
     there but read your files and draw on your screen, because
     /dev/draw, /dev/cons and /dev/mouse are files served over 9P too.


## Step 1. The idea

Read, in this order:

    docs/papers/Paper 9.ms     "Plan 9 from Bell Labs": the overview
    docs/papers/Paper names.ms "The Use of Name Spaces in Plan 9": the key idea
    docs/papers/styx.txt       "The Styx Architecture": one protocol for a whole system (Styx = 9P)

9.ms is the newest version (Fourth Edition), but the paper dates from
1995 and was never updated: its window system, 8½, was replaced by rio
in the Third Edition (2000). rio works the same way, as a file server
of windows, so the paper still holds; for rio itself read
docs/plan9/sys/man/1/rio and docs/plan9/sys/man/4/rio, and for the
design docs/plan9/sys/doc/8½/8½.ms (docs/papers/Paper 8½/8½.ms).

Figures are only in the PDFs:

    docs/papers/9.pdf
    docs/papers/names.pdf

No code yet. Try: you already run two 9P servers, acme and the plumber.

    9p ls acme
    9p read acme/index
    9p ls plumb


## Step 2. The protocol

Read intro(5) carefully: fid, qid, tag, msize and the message format.
Then the messages a server must answer:

    intro(5)  version(5)  attach(5)  walk(5)  open(5)
    read(5)   stat(5)     clunk(5)   error(5) flush(5)  remove(5)

Code: how a message looks in memory and on the wire.

    /Users/kris/plan9/include/fcall.h:15            struct Fcall: one 9P message in memory
    /Users/kris/plan9/include/fcall.h:82            message type numbers (Tversion=100 …)
    /Users/kris/plan9/src/lib9/convM2S.c:51         bytes -> Fcall (decode)
    /Users/kris/plan9/src/lib9/convS2M.c:201        Fcall -> bytes (encode)
    fcall(3)

Try: watch every message go by.

    ramfs -D -S demo                    (in one window; leave it running)
    echo hello | 9p write demo/x        (in another: fails, the file does not exist)
    9p create demo/x
    echo hello | 9p write demo/x
    9p read demo/x

Optional history: why 9P became 9P2000.

    docs/papers/prog4.txt


## Step 3. A server by hand

The best code to read if you want to implement 9P yourself: a complete
server with no library, just a loop over messages.

    /Users/kris/plan9/src/cmd/ramfs.c:138           main
    /Users/kris/plan9/src/cmd/ramfs.c:90            fcalls[]: one function per message type
    /Users/kris/plan9/src/cmd/ramfs.c:182           post9pservice: make it visible to 9p, 9pfuse, …
    /Users/kris/plan9/src/cmd/ramfs.c:778           io(): the main loop
    /Users/kris/plan9/src/cmd/ramfs.c:805           read9pmsg: read one message
    /Users/kris/plan9/src/cmd/ramfs.c:810           convM2S: decode
    /Users/kris/plan9/src/cmd/ramfs.c:830           convS2M: encode the reply
    /Users/kris/plan9/src/lib9/post9p.c:7           post9pservice: put a server in /tmp/ns.$USER.:0/

Read the r-functions that fcalls[] points to (rwalk, ropen, rread …)
next to walk(5), open(5) and read(5).

Try: write your own read-only server with one or two files. It needs
version, attach, walk, open, read, stat and clunk. Directories are read
as a sequence of stat entries; see read(5) and stat(5).


## Step 4. The same server with lib9p

lib9p does the protocol for you; you only fill in callbacks. Compare it
with step 3.

    9p(3)  9p-fid(3)  9p-file(3)

    /Users/kris/plan9/src/lib9p/ramfs.c:114         Srv fs = { .read=…, .write=… }: all you write (~170 lines)
    /Users/kris/plan9/include/9p.h:37               struct Srv: all the callbacks
    /Users/kris/plan9/src/lib9p/srv.c:699           srv(): receives and dispatches messages
    /Users/kris/plan9/src/lib9p/srv.c:133           walkandclone: walk semantics
    /Users/kris/plan9/src/lib9p/srv.c:212           sattach
    /Users/kris/plan9/src/lib9p/srv.c:305           swalk
    /Users/kris/plan9/src/lib9p/srv.c:467           sread
    /Users/kris/plan9/src/lib9p/tpost.c:14          threadpostmountsrv: start and post the server


## Step 5. The client side

How programs talk to a server: the 9p command, the client library, and
9pserve, which lets many clients share one connection.

    9p(1)  9pclient(3)  9pserve(4)  9pfuse(4)

    /Users/kris/plan9/src/cmd/9p.c:150              9p read: a complete client
    /Users/kris/plan9/src/lib9pclient/fs.c:25       fsinit/fsmount: connect
    /Users/kris/plan9/src/lib9pclient/walk.c:11     walk from the client side
    /Users/kris/plan9/src/cmd/9pserve.c:149         9pserve: multiplex many clients onto one server

Try: watch a client's side of the conversation.

    9p -D ls acme

On Linux, mount acme as an ordinary directory (9pfuse needs FUSE; on a
Mac that means installing macFUSE, and support there is shaky):

    mkdir /tmp/acme && 9pfuse unix!`namespace`/acme /tmp/acme && ls /tmp/acme


## Step 6. Real servers that don't look like servers

acme and the plumber are 9P servers. Their file trees use the patterns
to copy when you design your own:

    a file computed when read          acme/index
    a ctl file for text commands       acme/<id>/ctl
    a clone file that makes a session  acme/new/ctl
    a blocking event file              acme/<id>/event

Read:

    acme(4)  plumber(4)
    docs/papers/acme.txt       "Acme: A User Interface for Programmers"
    docs/papers/plumb.txt      "Plumbing and Other Utilities"

Code:

    /Users/kris/plan9/src/cmd/acme/fsys.c:73        acme's file tree (index, new, <id>/body, …)
    /Users/kris/plan9/src/cmd/acme/fsys.c:118       fsysinit: acme starts its 9P server
    /Users/kris/plan9/src/cmd/acme/xfid.c:289       xfidread: what happens on a read
    /Users/kris/plan9/src/cmd/acme/xfid.c:306       index: a file computed when it is read
    /Users/kris/plan9/src/cmd/plumb/fsys.c:94       the plumber's "rules" file
    /Users/kris/plan9/src/cmd/plumb/fsys.c:209      fsysproc: the plumber's 9P loop


## Step 7. Name spaces in the kernel

From here it is real Plan 9 (plan9port has no kernel and no per-process
name spaces). The code links in steps 7-9 open on GitHub (right-click
them); docs/plan9 holds only Plan 9's documentation, not its source. How mount and bind build each process's tree, and how a
read() in a program becomes a Tread to some server.

Read:

    docs/plan9man/bind.1.txt         bind/mount from the shell
    docs/plan9man/bind.2.txt         the bind/mount system calls
    docs/plan9man/ns.1.txt           show a process's name space
    docs/plan9man/namespace.4.txt    how a name space is built at login
    docs/plan9man/mnt.3.txt          #M: the kernel's 9P client
    docs/plan9man/srv.3.txt          #s: a bulletin board for open 9P connections
    docs/plan9man/fversion.2.txt     how a connection is negotiated
    docs/plan9man/pipe.3.txt         the simplest transport
    docs/plan9man/proc.3.txt         processes as files
    docs/papers/lexnames.txt         "Getting Dot-Dot Right": what .. means in a bound tree

Code: follow a path name into a mount point and out as 9P.

    bindmount: the bind and mount system calls
        https://github.com/plan9foundation/plan9/blob/ed1a9c2/sys/src/9/port/sysfile.c#L987
    cmount: insert something into the name space
        https://github.com/plan9foundation/plan9/blob/ed1a9c2/sys/src/9/port/chan.c#L646
    namec: a path name becomes a channel
        https://github.com/plan9foundation/plan9/blob/ed1a9c2/sys/src/9/port/chan.c#L1317
    walk through the name space and across mount points
        https://github.com/plan9foundation/plan9/blob/ed1a9c2/sys/src/9/port/chan.c#L965
    mntattach: connect to a 9P server
        https://github.com/plan9foundation/plan9/blob/ed1a9c2/sys/src/9/port/devmnt.c#L301
    mntwalk: Twalk
        https://github.com/plan9foundation/plan9/blob/ed1a9c2/sys/src/9/port/devmnt.c#L382
    mntread: read() -> Tread
        https://github.com/plan9foundation/plan9/blob/ed1a9c2/sys/src/9/port/devmnt.c#L637
    mountrpc: send a T-message, wait for the R
        https://github.com/plan9foundation/plan9/blob/ed1a9c2/sys/src/9/port/devmnt.c#L738
    mountio: the actual I/O
        https://github.com/plan9foundation/plan9/blob/ed1a9c2/sys/src/9/port/devmnt.c#L772


## Step 8. Networks and CPU servers

The network is a file server too (/net), and a CPU server is just
exportfs in one direction and a mount in the other.

Read:

    docs/papers/net.txt              "The Organization of Networks in Plan 9"
    docs/plan9man/cpu.1.txt          cpu: run on another machine with your name space
    docs/plan9man/exportfs.4.txt     export a name space over 9P
    docs/plan9man/srv.4.txt          connect to a server and post it in /srv

Code:

    cpu: main
        https://github.com/plan9foundation/plan9/blob/ed1a9c2/sys/src/cmd/cpu.c#L137
    waits for the remote side to serve /mnt/term
        https://github.com/plan9foundation/plan9/blob/ed1a9c2/sys/src/cmd/cpu.c#L230
    remoteside: the server side of cpu
        https://github.com/plan9foundation/plan9/blob/ed1a9c2/sys/src/cmd/cpu.c#L330
    exportfs: main
        https://github.com/plan9foundation/plan9/blob/ed1a9c2/sys/src/cmd/exportfs/exportfs.c#L86
    fcalls[]: same pattern as ramfs in step 3
        https://github.com/plan9foundation/plan9/blob/ed1a9c2/sys/src/cmd/exportfs/exportfs.c#L21
    the loop: read a message, call fcalls[type]
        https://github.com/plan9foundation/plan9/blob/ed1a9c2/sys/src/cmd/exportfs/exportfs.c#L392
    Xattach
        https://github.com/plan9foundation/plan9/blob/ed1a9c2/sys/src/cmd/exportfs/exportsrv.c#L79
    Xwalk
        https://github.com/plan9foundation/plan9/blob/ed1a9c2/sys/src/cmd/exportfs/exportsrv.c#L155
    import: the opposite of exportfs
        https://github.com/plan9foundation/plan9/blob/ed1a9c2/sys/src/cmd/import.c#L92


## Step 9. Security and storage

Once everything is connected, who may connect, and where the bytes end up.

Read:

    docs/papers/auth.txt             "Security in Plan 9": factotum and auth servers
    docs/plan9man/factotum.4.txt
    docs/plan9man/fauth.2.txt
    docs/papers/fs.txt               "The 64-bit Standalone Plan 9 File Server"
    docs/papers/venti.txt            "Venti: a new approach to archival storage"

Code:

    https://github.com/plan9foundation/plan9/tree/ed1a9c2/sys/src/libauth


## Your own server: claudefs

claudefs (~/src/fileseverywhere/claudefs) is a small 9P server in Go
written the way steps 3-6 show:
a message loop like ramfs, a file tree like acme's (index, one
directory per session). It serves Claude Code's sessions as
/n/claude/index and /n/claude/<id>/transcript. See
~/src/fileseverywhere/claudefs/README.md.

    9p ls claude
    9p read claude/index
    ls /n/claude        (mounted: claudefs -m /n/claude)


## Further reading

  - Francisco J. Ballesteros: "Introduction to Operating Systems
    Abstractions Using Plan 9 from User Space". It uses plan9port, so
    every example runs here. Search for the title; it is a free PDF.
  - The 9front FQA, the chapter on setting up CPU, auth and file servers:
    https://fqa.9front.org
  - Run 9front in qemu to try real name spaces, cpu and exportfs (steps 7-9).


## About these files

    docs/papers/          the Bell Labs papers, as .pdf and as .txt for acme,
                          and Paper, msfmt and mkfile that format them
    docs/plan9man/        Plan 9 manual pages that plan9port lacks, as text
    docs/plan9/sys/       Plan 9's documentation in its original layout:
                          sys/doc (paper sources) and sys/man (manual pages)
                          (sparse clone of github.com/plan9foundation/plan9)

docs/plan9 is not in git (see .gitignore). Fetch it (about 42 MB) with:

    git clone --filter=blob:none --sparse https://github.com/plan9foundation/plan9 docs/plan9
    cd docs/plan9
    git sparse-checkout set sys/doc sys/man
    git checkout ed1a9c2

The .txt papers are formatted from their original troff -ms sources in
docs/plan9/sys/doc, the way Plan 9 did it: pic | tbl | eqn | troff -ms.
Run `mk` in docs/papers to rebuild them (see docs/papers/mkfile and
docs/papers/msfmt). venti.txt and styx.txt have no troff source in the
repository and are made from HTML with htmlfmt(1).

Plan 9's section 5 (the 9P protocol) is linked into plan9port's `man`,
so walk(5), read(5) and so on work everywhere.

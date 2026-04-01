

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training
$ mkdir task-7-cli

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training
$ cd task-7-cli/

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ ls

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ touch text.md

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ ls
text.md

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ code text.md


harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ cat text.md
Hello this is my file i make this file using git bash command line.

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ cat text.md
Hello this is my file i make this file using git bash command line.
i get this file content from command line using cat and the file name which content i want to see.
harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ cd ..

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training
$ cd task-7-cli/

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ ls
text.md

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ ls -l
total 1
-rw-r--r-- 1 harsh 197609 167 Apr  1 14:49 text.md

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ man ls
bash: man: command not found

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ help ls
bash: help: no help topics match `ls'.  Try `help help' or `man -k ls' or `info ls'.

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ ls --help
Usage: ls [OPTION]... [FILE]...
List information about the FILEs (the current directory by default).
Sort entries alphabetically if none of -cftuvSUX nor --sort is specified.

Mandatory arguments to long options are mandatory for short options too.
  -a, --all                  do not ignore entries starting with .
  -A, --almost-all           do not list implied . and ..
      --author               with -l, print the author of each file
  -b, --escape               print C-style escapes for nongraphic characters
      --block-size=SIZE      with -l, scale sizes by SIZE when printing them;
                               e.g., '--block-size=M'; see SIZE format below
  -B, --ignore-backups       do not list implied entries ending with ~
  -c                         with -lt: sort by, and show, ctime (time of last
                               modification of file status information);
                               with -l: show ctime and sort by name;
                               otherwise: sort by ctime, newest first
  -C                         list entries by columns
      --color[=WHEN]         colorize the output; WHEN can be 'always' (default
                               if omitted), 'auto', or 'never'; more info below
  -d, --directory            list directories themselves, not their contents
  -D, --dired                generate output designed for Emacs' dired mode
  -f                         do not sort, enable -aU, disable -ls --color
  -F, --classify             append indicator (one of */=>@|) to entries
      --file-type            likewise, except do not append '*'
      --format=WORD          across -x, commas -m, horizontal -x, long -l,
                               single-column -1, verbose -l, vertical -C
      --full-time            like -l --time-style=full-iso
  -g                         like -l, but do not list owner
      --group-directories-first
                             group directories before files;
                               can be augmented with a --sort option, but any
                               use of --sort=none (-U) disables grouping
  -G, --no-group             in a long listing, don't print group names
  -h, --human-readable       with -l and -s, print sizes like 1K 234M 2G etc.
      --si                   likewise, but use powers of 1000 not 1024
  -H, --dereference-command-line
                             follow symbolic links listed on the command line
      --dereference-command-line-symlink-to-dir
                             follow each command line symbolic link
                               that points to a directory
      --hide=PATTERN         do not list implied entries matching shell PATTERN
                               (overridden by -a or -A)
      --hyperlink[=WHEN]     hyperlink file names; WHEN can be 'always'
                               (default if omitted), 'auto', or 'never'
      --indicator-style=WORD  append indicator with style WORD to entry names:
                               none (default), slash (-p),
                               file-type (--file-type), classify (-F)
  -i, --inode                print the index number of each file
  -I, --ignore=PATTERN       do not list implied entries matching shell PATTERN
  -k, --kibibytes            default to 1024-byte blocks for disk usage;
                               used only with -s and per directory totals
  -l                         use a long listing format
  -L, --dereference          when showing file information for a symbolic
                               link, show information for the file the link
                               references rather than for the link itself
  -m                         fill width with a comma separated list of entries
  -n, --numeric-uid-gid      like -l, but list numeric user and group IDs
  -N, --literal              print entry names without quoting
  -o                         like -l, but do not list group information
  -p, --indicator-style=slash
                             append / indicator to directories
  -q, --hide-control-chars   print ? instead of nongraphic characters
      --show-control-chars   show nongraphic characters as-is (the default,
                               unless program is 'ls' and output is a terminal)
  -Q, --quote-name           enclose entry names in double quotes
      --quoting-style=WORD   use quoting style WORD for entry names:
                               literal, locale, shell, shell-always,
                               shell-escape, shell-escape-always, c, escape
                               (overrides QUOTING_STYLE environment variable)
  -r, --reverse              reverse order while sorting
  -R, --recursive            list subdirectories recursively
  -s, --size                 print the allocated size of each file, in blocks
  -S                         sort by file size, largest first
      --sort=WORD            sort by WORD instead of name: none (-U), size (-S),
                               time (-t), version (-v), extension (-X)
      --time=WORD            change the default of using modification times;
                               access time (-u): atime, access, use;
                               change time (-c): ctime, status;
                               birth time: birth, creation;
                             with -l, WORD determines which time to show;
                             with --sort=time, sort by WORD (newest first)
      --time-style=TIME_STYLE  time/date format with -l; see TIME_STYLE below
  -t                         sort by time, newest first; see --time
  -T, --tabsize=COLS         assume tab stops at each COLS instead of 8
  -u                         with -lt: sort by, and show, access time;
                               with -l: show access time and sort by name;
                               otherwise: sort by access time, newest first
  -U                         do not sort; list entries in directory order
  -v                         natural sort of (version) numbers within text
  -w, --width=COLS           set output width to COLS.  0 means no limit
  -x                         list entries by lines instead of by columns
  -X                         sort alphabetically by entry extension
  -Z, --context              print any security context of each file
  -1                         list one file per line.  Avoid '\n' with -q or -b
      --append-exe           append .exe if cygwin magic was needed
      --help     display this help and exit
      --version  output version information and exit

The SIZE argument is an integer and optional unit (example: 10K is 10*1024).
Units are K,M,G,T,P,E,Z,Y (powers of 1024) or KB,MB,... (powers of 1000).
Binary prefixes can be used, too: KiB=K, MiB=M, and so on.

The TIME_STYLE argument can be full-iso, long-iso, iso, locale, or +FORMAT.
FORMAT is interpreted like in date(1).  If FORMAT is FORMAT1<newline>FORMAT2,
then FORMAT1 applies to non-recent files and FORMAT2 to recent files.
TIME_STYLE prefixed with 'posix-' takes effect only outside the POSIX locale.
Also the TIME_STYLE environment variable sets the default style to use.

Using color to distinguish file types is disabled both by default and
with --color=never.  With --color=auto, ls emits color codes only when
standard output is connected to a terminal.  The LS_COLORS environment
variable can change the settings.  Use the dircolors command to set it.

Exit status:
 0  if OK,
 1  if minor problems (e.g., cannot access subdirectory),
 2  if serious trouble (e.g., cannot access command-line argument).

GNU coreutils online help: <https://www.gnu.org/software/coreutils/>
Full documentation <https://www.gnu.org/software/coreutils/ls>
or available locally via: info '(coreutils) ls invocation'

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ cat text.md
Hello this is my file i make this file using git bash command line.
i get this file content from command line using cat and the file name which content i want to see.
ls --help is used to get all the command which is available for ls.
harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ mkdir my-awesome-website

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ rmdir my-awesome-website/

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ ls
text.md

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ mkdir my-wesite

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ ls
my-wesite/  text.md

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ ls -l
total 1
drwxr-xr-x 1 harsh 197609   0 Apr  1 15:12 my-wesite/
-rw-r--r-- 1 harsh 197609 236 Apr  1 15:10 text.md

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ rmdir my-wesite/

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ ls
text.md

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ touch mdn-example.md

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ ls
mdn-example.md  text.md

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ ls -l
total 1
-rw-r--r-- 1 harsh 197609   0 Apr  1 15:13 mdn-example.md
-rw-r--r-- 1 harsh 197609 236 Apr  1 15:10 text.md

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ mkdir move-file

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ mv mdn-example.md move-file/

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ ls
move-file/  text.md

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ cd 
move-file/ text.md    

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ cd move-file/

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli/move-file
$ ls
mdn-example.md

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli/move-file
$ mv mdn-example.md mdn-renamed.md

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli/move-file
$ ls
mdn-renamed.md

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli/move-file
$ cd ..

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ mkdir new-file

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ mv new-file/ move-file/

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ cd move-file/

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli/move-file
$ ls
mdn-renamed.md  new-file/

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli/move-file
$ ls -l
total 0
-rw-r--r-- 1 harsh 197609 0 Apr  1 15:13 mdn-renamed.md
drwxr-xr-x 1 harsh 197609 0 Apr  1 15:19 new-file/

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli/move-file
$ cd ..

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ cp text.md copied-text.md

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ cat copied-text.md 
Hello this is my file i make this file using git bash command line.
i get this file content from command line using cat and the file name which content i want to see.
ls --help is used to get all the command which is available for ls.
harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ cd move-file/

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli/move-file
$ ls
mdn-renamed.md  new-file/

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli/move-file
$ rm new-file/
rm: cannot remove 'new-file/': Is a directory

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli/move-file
$ rmdir new-file/

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli/move-file
$ ls
mdn-renamed.md

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli/move-file
$ rm mdn-renamed.md 

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli/move-file
$ ls

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli/move-file
$ cd ..

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ ls -l
total 6
-rw-r--r-- 1 harsh 197609 236 Apr  1 15:21 copied-text.md
drwxr-xr-x 1 harsh 197609   0 Apr  1 15:27 move-file/
-rw-r--r-- 1 harsh 197609 236 Apr  1 15:10 text.md

total 6
-rw-r--r-- 1 harsh 197609 236 Apr  1 15:21 copied-text.md
drwxr-xr-x 1 harsh 197609   0 Apr  1 15:27 move-file/
-rw-r--r-- 1 harsh 197609 236 Apr  1 15:10 text.md

-rw-r--r-- 1 harsh 197609 236 Apr  1 15:21 copied-text.md
drwxr-xr-x 1 harsh 197609   0 Apr  1 15:27 move-file/
-rw-r--r-- 1 harsh 197609 236 Apr  1 15:10 text.md


harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ rmdir move-file/

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ ls -l
total 2
-rw-r--r-- 1 harsh 197609 236 Apr  1 15:21 copied-text.md
-rw-r--r-- 1 harsh 197609 236 Apr  1 15:10 text.md

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ rm copied-text.md

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ ls -l
total 1
-rw-r--r-- 1 harsh 197609 236 Apr  1 15:10 text.md

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ wc -l text.md
2 text.md

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ ls | wc -l
1

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ curl https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/fetch
Moved Permanently. Redirecting to /en-US/docs/Web/API/Window/fetch
harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ curl https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/fetch -L -I | grep location
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0    66    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
  0  170k    0     0    0     0      0      0 --:--:--  0:00:01 --:--:--     0
location: /en-US/docs/Web/API/Window/fetch

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ cat text.md 
Hello this is my file i make this file using git bash command line.
i get this file content from command line using cat and the file name which content i want to see.
ls --help is used to get all the command which is available for ls.
-L follows redirect
-I show headers only
grep location filter redirect url

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ curl https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/fetch -L -I | grep location | awk '{print "https://developer.mozilla.org"$2}'
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0    66    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
  0  170k    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
https://developer.mozilla.org/en-US/docs/Web/API/Window/fetch

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ cat text.md 
Hello this is my file i make this file using git bash command line.
i get this file content from command line using cat and the file name which content i want to see.
ls --help is used to get all the command which is available for ls.
-L follows redirect
-I show headers only
grep location filter redirect url

curl https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/fetch -L -I | grep location | awk '{print "https://developer.mozilla.org"$2}'     

grep location filter redirect url and awk is use to concatnate $1 is wriiten and $2 is extracted url from grep and by combining we get https://developer.mozilla.org/en-US/docs/Web/API/Window/fetch.
harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ history
    1  mkdir task-7-cli
    2  cd task-7-cli/
    3  ls
    4  touch text.md
    5  ls
    6  code text.md
    7  cat text.md
    8  cat text.md
    9  cd ..
   10  cd task-7-cli/
   11  ls
   12  ls -l
   13  man ls
   14  help ls
   15  ls --help
   16  cat text.md
   17  mkdir my-awesome-website
   18  rmdir my-awesome-website/
   19  ls
   20  mkdir my-wesite
   21  ls
   22  ls -l
   23  rmdir my-wesite/
   24  ls
   25  touch mdn-example.md
   26  ls
   27  ls -l
   28  mkdir move-file
   29  mv mdn-example.md move-file/
   30  ls
   31  cd move-file/
   32  ls
   33  mv mdn-example.md mdn-renamed.md
   34  ls
   35  cd ..
   36  mkdir new-file
   37  mv new-file/ move-file/
   38  cd move-file/
   39  ls
   40  ls -l
   41  cd ..
   42  cp text.md copied-text.md
   43  cat copied-text.md
   44  cd move-file/
   45  ls
   46  rm new-file/
   47  rmdir new-file/
   48  ls
   49  rm mdn-renamed.md
   50  ls
   51  cd ..
   52  ls -l
   53  rmdir move-file/
   54  ls -l
   55  rm copied-text.md
   56  ls -l
   57  wc -l text.md
   58  ls | wc -l
   59  curl https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/fetch
   56  ls -l
   57  wc -l text.md
   58  ls | wc -l
   59  curl https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/fetch
   58  ls | wc -l
   59  curl https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/fetch
   59  curl https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/fetch
   60  curl https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/fetch -L -I | grep location
   61  cat text.md
   61  cat text.md
   62  curl https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/fetch -L -I | grep location | awk '{print "https://developer.mozilla.org"$2}'
   63  cat text.md
   63  cat text.md
   64  history

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ history > my-All-GitBash-History.txt

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ touch copy-paste-from-bash-terminal-history.md

harsh@Harshit-Singh MINGW64 ~/OneDrive/Desktop/appfoster-ase-training/task-7-cli
$ 
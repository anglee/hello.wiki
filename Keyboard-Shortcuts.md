### What is this?
The keyboard shortcut cheatsheet. Note, many of these are my customized settings that may not apply to you.
--
⌘ ⌥ ⇧ ⌫ ↩ ⇥ ↑ ↓ ← →
# Webstorm
|Key|Action|
|---|---|
|⌘B|go to declaration|
|⌥⌘F7|go back to usage|
|⌥⌫ (also ⌥ fn ⌫)|delete a word|
|⌘⌫| delete a line|
|⌘→| move cursor to end of line|
|⌘ fn →(ie. ⌘End)| move cursor to end of file|
|⌘ fn ←(ie. ⌘Home| move cursor to top of file|
|⌘⇧⌫| last edit location|
|⌘[ and ]| move cursor to prev/next position|
|⌘⌥V| create a variable|
|⌥↩| show possible actions (useful for example to create a new js file, in index.html, script:src, app.js, then do this to create app.js)|
|⌘ E| recent files|
|⌘⇧E| Window|
|⌃⇥| switcher|
|⌥↑| select the word at cursor (hit ↑ multiple times to select more)|
|⌃Space| autocomplete can be hit multiple times to show different things  for complete (this is helpful when autocomplete script:src filenames)|
|⌥/| autocomplete by word searching|
|⌃T| refactor|
|⌘⌥T| surround text with... |
|⌘J| live templates|
|⌘⌥J| surround text with live templates|
|⌘⇧O| navigate to file|
|⌘⌥O| navigate to symbol|
|^⌥O| optimize imports |
|⌘↑| go to navigation bar|
|⌘Y| preview definition|
|⌘N| create new file (in Project(⌘1) panel) |
|^⌥N| create new file (in a edit panel) |
|⌘⌥↓| go to next result (in Find(⌘3) panel)|
|⌘⌥↓| go to prev result (in Find(⌘3) panel)|
| | |
|⌘⇧A| run action|
|⎋(Esc)| go back from a panel|
|⇧⎋(Esc)| close a panel(tools window)|
| | |
|⌥⌘L| Format code|
|⌘G|  search next|
|⌘L| go to line|
|⌘;| init AceJump plugin|
|⌘⌥[| move cursor to open/end brace/bracket|
| | |
|⌃=| increase font size (zoom in) |
|⌃-| decrease font size (zoom out) |
|⌃0| reset font size (reset zoom) |
| | |
|⌘⌥W, S| split horizontally (top-bottom split)|
|⌘⌥W, ⇧S| move down, doesn't duplicates the tab |
|⌘⌥W, V| split vertically (left-right split), duplicates the tab|
|⌘⌥W, ⇧V| move right, doesn't duplicates the tab |
|⌘⌥W, R| change split orientation|
|⌘⌥W, C| unsplit|
|⌘⌥W, Q| unsplit all|
|⌘⌥→ or ⌘⌥W, L| go(move focus) to next splitter pane|
|⌘⌥← or ⌘⌥W, H| go(move focus) to prev splitter pane|
|⌘⌥W, ⇧L| move to opposite group|
|⌘⌥W, ⇧H| move to opposite group|
|⌥⇧↑| move current line up|
|⌥⇧↓| move current line down|
|⌘⇧↑| move statement line up|
|⌘⇧↓| move statement line up|
|⌘/| comment line, use `//` |
|⌥⌘/| comment (selected) block, use `/* ... */`|
- `⌘9` go to the changes panel, and the `⌘D` to open diff viewer, and `F7` for next diff
- `⌘7` go to the structure panel (`⌘F12` to see it as floating window)
- `⌘T` go to terminal
- `Esc` go to editor (from any tools window)
- `⌘⇧F12` close all panels except the edit panels (equivalent to double clicking on the tab)
- `⌘⇧A`, then 'Edit HTML fragment', Edit embedded html strings in javascript code
- when auto complete, hit tab (instead of enter) to replace the current word instead of just insert the new word
- from command line, open a dir by `wstorm .` (for this to work, you need http://shellrunner.com/open-files-from-the-command-line-in-phpstorm/)
- postfix completion: type “aaa”.log and then tab, will generate console.log(“aaa”)
- `⌘⇧P` search everywhere
- `^~` switch scheme (e.g. color theme)
- select a file (in Project panel, or Version Control panel, or quick switch, file find list) and `⌘⇧↩` to open it in a popped up window.

 
### multiple cursors:
|Key|Action|
|---|---|
|Alt + Alt(again, and hold)| clone mouse cursor|
|Alt + click| clone mouse cursor|
|⌃⌘G| Select All Occurrences|
|⌃G| Select Next Occurrence|

# LaunchBar
|Key|Action|
|---|---|
|⌘Space + ⌘B| recent items|
|⌘Space + ⌘K(or ⌥⌘\)| clipboard history|
|⌘Space + ⌘L| open location|
| | |
|⌘Space + .| open www location|
|⌘Space + ⌘=| calculator|
|⌘Space + ⌘T| open terminal|
|⌘Space + ⌘⌥T| run terminal command|
|⌘Space + ⌘⇧T| run terminal command|

- Select an item, `⇥` on an item let you select how to open it
    + and then start typing will show actions about what you can do for this, e.g. select a folder, tab, start typing 'New' for creating a new file.
- Select an item, `^⌘→` to show action menu
- Select an item, `⌥→` to show file/folder stats and info
- Select a file, `⌘F` to search within the file
- Search in a particular website, activate launch bar find the site item, press space, e.g., `⌘Space` + WIKI then ‘space’
- In any search box, `⇧Space` paste the most recent query string (maybe from different search)
- Select a file or directory and `⌘C` will copy the path to the clipboard
- when navigating files hold `⌥` (then right) to show hidden files
- Type `SHOWIP` to show ip address
- Press `⌘→` to see a folder’s contents sorted by modification date.
- Press `⌥⌘Y` to run Quick Look full screen.

http://www.obdev.at/resources/launchbar/help/Actions.html

There are several ways to transfer the current Finder selection to LaunchBar:
* Get Finder Selection (Command-G): Transfers the current Finder selection to LaunchBar.
* Drop Finder Selection (Command-D): Simulates a “drag and drop” of the current Finder selection onto LaunchBar.
* Instant Send: Select one or more items in Finder, then press and hold Command-Space.
* Finder > Services > Send to LaunchBar (Command-Shift-F1)
* Copy/Paste: Copy the file in Finder (Command-C) and paste it in LaunchBar (Command-V).

https://www.obdev.at/resources/launchbar/help/DragAndDrop.html
To drag from Launchbar to applications, hold Option or drag from the icon.


# vim
|Key|Action|
|---|---|
|cw| change a word|
|^| first non-whitespace|
|.| repeat last action|
|\` \`  (2 backticks)| return to original position|
|' '  (2 single quotes)| return to original position, move cursor to beginning of line|
|ZZ| = :wq|
|:sh| create a shell (Ctrl + D to exit)|
|C| = c$|
|S| = cc replace the whole line|
|f<character>| move cursor to the character in line |
|b| move backward one word|
|10G| move to line 10|
|~| toggle upper and lower case|
|Ctrl + R| redo|
|J| join lines (10J join 10 lines)|
|+| begin of next line|
|-| begin of previous line|
|e| end of word, E end of word (ignore punctuation)|
|^F| scroll forward 1 page|
|^B| scroll backward 1 page|
|^D| scroll down 0.5 page|
|^U| scroll up 0.5 page|
|^E| scroll down 1 line|
|^Y| scroll up 1 line|
|H| home, move cursor to the top of screen|
|M| middle, move cursor to the middle of screen|
|L| last, move cursor to the last line of screen|
|z↩| move current line to the top|
|z.| move current line to the center|
|z-| move current line to the bottom|
|`10 |`| move to the 10th column of a line|
|(| beginning of the sentence|
|)| beginning of next sentence|
|{| beginning of the paragraph|
|}| beginning of next paragraph|
|[[| beginning of the current section|
|]]| beginning of the next section|
|Ctrl + G| show total line count and current line|
|n| repeat last search (N in opposite direction)|
|:%s/old/new/g| replace globally (add c for confirm)|
|^Wq ^W^Q| quit current window|
|^Wc| close current window|
|^Wo only| close all other windows|
|ddkP| move line up|
|ddp| move line down|
|:m +5| move up 5 lines|
|yyp| duplicate line|
# iTerm
|Key|Action|
|---|---|
|⌘;| autocomplete|
|⌘⇧[| prev tab|
|⌘⇧]| next tab|
|⌘D| split pane left-right|
|⌘⇧D| split pane top-bottom|
|⌘⇧↩| maximize the active pane|
|⌘]| next pane|
|⌘[| prev pane|
|⌘⇧E| Show timestamps|
|⌘⇧O| Search for session, profile or arrangements|
|⌘F| open search box|
|⌘G| find next|
|⌘⌥B step back in time (instant replay)|
|⌘⌥F| step forward in time|
|⌘⇧H| History|
|⌥ Click| move cursor position to where clicked|
|⌘/ (twice)| highlight where cursor is|
- to change tab title: ⌘I type in Name textbox, then hit ESC
- to select text without mouse, ⌘f to find the text and use `⇥` and `⇧⇥` to expand/shrink selection
- to navigate to panes: hold ⌘⌥ and use ↑ ↓ ← →
I have added the key settings to my profile:

|Key|Action|What|
|---|---|---|
|⌘←|Send Hex Codes: 0x01| Move to the beginning of line |
|⌘→|Send Hex Codes: 0x05| Move to the end of line |
|⌘⌫|Send Hex Codes: 0x15| Delete current line |
|⌥←|Send Escape Sequence: f| Move forward a word  |
|⌥→|Send Escape Sequence: b| Move backward a word |
|⌥⌫|Send Hex Codes: 0x1B 0x08| Delete a word |

## CLI
|command| what|
|---|---|
|!!| last command|
|$_ or !$| last argument of previous command|
|!423| run command 423 (as listed in history)|
|⌃f| move forward|
|⌃b| move forward|
|⌃w| delete a word backward|
|⌃y| paste what got deleted by ⌃u ⌃k|
|⌃a| move cursor to the beginning|
|⌃e| move cursor to the end|
|⌃d| delete a char|
|Esc (and release) + b| back one word|
|Esc (and release) + f| forward one word|
|Esc (and release) + d| delete a word forward|
|⌃w| cut from cursor to previous whitespace|
|⌃k| delete to end|
|⌃u| delete to begin|
|⌃-| undo|

http://www.gnu.org/software/bash/manual/bashref.html
https://github.com/jlevy/the-art-of-command-line
http://www.catonmat.net/download/bash-vi-editing-mode-cheat-sheet.pdf

`| pbcopy` to pipe to clipboard

# Mac OSX
|Key|Action|
|---|---|
|⌘⌥8| Zoom at cursor|
|⌘⇧L| show LaunchPad|
|⌘⇧D| show dock|
|⌘⇧j| show Notification Center|
|⌘⇧3| take screenshot save file to desktop|
|⌘⇧4| take screenshot save file to desktop|
|⌘⌃⇧3| take screenshot to clipboard|
|⌘⌃⇧4| take screenshot to clipboard|
|⌃↑| Mission Control|
|⌃↓| Application windows|
|⌃2| Go to desktop 2|
|⌃1| Go to desktop 1|
⌘ + Brightness Up is the keyboard shortcut for Detect Displays in Lion.

# Chrome
|Key|Action|
|---|---|
|⌘⇧C| directly enter inspect element (and toggle inspecting on/off)|
|⌘⇧T| reopen recent closed tab|
|⌘⇧M| switch user|

### Chrome console (not keyboard shortcut)
- $_ last evaluated result
- console.group 

# Finder
|Key|Action|
|---|---|
|⌘⇧G| go to path|
|⌥⌘1| clean up by name (temporarily)|
|⌃⌘1| arrange by name (permanently)|
|⌥⌘2| clean up by kind (temporarily)|
|⌃⌘2| arrange by kind (permanently)|

http://support.apple.com/kb/ht1343

# Backblaze
hold Option key and click Restore Options to force a rescan.

# git
my [.gitconfig](https://gist.github.com/anglee/5d4a14d208e297f2997d)
- `git ls`
- `git ls --all` # git lol
- `git ls --graph` # git lg
- `git ls --name-status`
- `git ls --name-only`
- `git ls --stat`
- `git ls --numstat`

Drop last committed change
- `git reset --hard HEAD~` (NOTE!!! will change working dir)
- `git reset --soft HEAD~` (will not change working dir)

Show commit in details and diff
- `git show <commit-id>` #if commit-id is not provided, show HEAD

```
$ git log -p -2
```
- `-p` show details including diff
- `-2` limit to last 2

Working with submodule
* clone including all submodules
    ```
    git clone --recursive git://github.com/foo/bar.git
    ```

* For already cloned repos, or older Git versions, just use:

    ```
    git clone git://github.com/foo/bar.git
    cd bar
    git submodule update --init --recursive
    ```

## revert a faulty merge
revert a pushed merge:

```
git revert -m 1 commit_hash
```
https://github.com/git/git/blob/master/Documentation/howto/revert-a-faulty-merge.txt
http://stackoverflow.com/questions/2389361/undo-a-git-merge

## remove untracked files
```
$ git clean -f -d
```
http://stackoverflow.com/questions/4327708/git-reset-hard-head-leaves-untracked-files-behind

## git stash
list stash stack

`git stash list`


show stash content (files included)

`git stash show stash@{1}`


show stash content

`git stash show -p stash@{1}` or `git show stash@{1}`


git stash pop

`git stash pop` == `git stash apply` + `git stash drop`


include message when git stash

`git stash save "change foo bar"`


```
y - stage this hunk
n - do not stage this hunk
q - quit; do not stage this hunk nor any of the remaining ones
a - stage this hunk and all later hunks in the file
d - do not stage this hunk nor any of the later hunks in the file
g - select a hunk to go to
/ - search for a hunk matching the given regex
j - leave this hunk undecided, see next undecided hunk
J - leave this hunk undecided, see next hunk
k - leave this hunk undecided, see previous undecided hunk
K - leave this hunk undecided, see previous hunk
s - split the current hunk into smaller hunks
e - manually edit the current hunk
? - print help
```
---
The first time pushing a local branch to remote, add `-u` to set the upstream

# Things
|Key|Action|
|---|---|
|Cmd + N | new todo |
|Cmd + T | move to today |
|Cmd + Y | move to someday |
|Cmd + R | schedule |
|Cmd + . | log as completed |
|Cmd + Shift + Up | move item up |
|Cmd + Shift + Down | move item down |
|Cmd + 0 | go to inbox |
|Cmd + 1 | go to today |
|Cmd + 2 | go to next |
|Cmd + 3 | go to scheduled |
|Cmd + 4 | go to someday |
|Cmd + 5 | go to projects |
|Cmd + 6 | go to logbook |

# The Hit List
|Key|Action|
|---|---|
|@| add the context to a tag (contexts are just tags that starts with @)|
|/| add a tag to a task|
|⇥| to start editing a task|
|⌘’| edit note of task|
|T| set to start today|
|1~9| set priority|
|space| mark complete|
|X| cancel|
|⌫| delete|
|W,A,S,D| move tasks (⌥W to top, ⌥S to bottom)|
|⌘2| focus|
|`| hide completed tasks|
|⌘⇧H| toggle hide completed tasks|
|⌘⇧I| task Info|
|B| begin timing a task|
|G| goto|
|R| filter|
|-| start date -1|
|=| start date +1|
|[| due date -1|
|]| due date +1|
|⌃⌘→| expand|
|⌃⌘←| collapse|
|⌃⌘ ↑| collapse all|
|⌃⌘ ↓| expand all|

- you can past text from clipboard, each line becomes a new task
- drag-n-drop task to list/tab
- create new tab by double clicking the empty area


# VirtualBox
- `right ⌘` + `F`, enter Fullscreen
- hit the `right ⌘` (and release it, don’t hold), then you can use the Mac short cuts (e.g. ⌃1 Go to desktop 1)

# Dictionary
|Key|Action|
|---|---|
|⌘1 ~ 5| switch between dictionaries|
|⌘ { }| go back and forth in searching history|

# Outlook
|Key|Action|
|---|---|
|⌘T| mark as Read|
|⌘⇧T| mark as Unread|

----
# Unix
### grep
```
grep 'word' filename
grep 'word' file1 file2 file3
grep 'string1 string2' filename

#Search for a string inside all files in the current directory
grep -RnsI --color=auto <pattern> *
```

### find
```
find . -name -type f foo\*bar
find . -name "*.txt" -print | less
```   
When using less, use <space> and `w` to move up/down

### dig
```
dig ang.dev
dig -x 72.51.34.34 # reverse
```
other useful tools: `nslookup`, `host`, 
```
netstat -l
```
List programs with open ports and connections
```
lsof -i
```
Get IP
```
hostname -i
```
Get public IP address
```
curl ifconfig.me
```

### curl
```
curl http://echo.httpkit.com #GET
curl -X POST echo.httpkit.com #POST
curl http://echo.httpkit.com -d "foo=bar" #POST
curl http://echo.httpkit.com -o save_to_file.txt
curl -L google.com # auto redirect
```
http://httpkit.com/resources/HTTP-from-the-Command-Line/

### create a symlink
```
$ ln -s {/path/to/file-name} {link-name}
$ ln -s /shared/sales/data/file.txt sales.data.txt
$ vi sales.data.txt
$ ls -l sales.data.txt
```

### df (disk free)
```
df -h .
```

### du (disk usage) [man](http://unixhelp.ed.ac.uk/CGI/man-cgi?du), [examples](http://www.computerhope.com/unix/udu.htm), [wikipedia](http://en.wikipedia.org/wiki/Du_(Unix))
```
du -skh *
```

### Misc
Run a command immune to hangups
```
nohup command & 
```

Escape any command aliases
```
$ alias ls="ls -a"
$ \ls
```
Execute a command without saving it in the history
```
$ <space>command 
```
Create a directory and change into it
```
$ mkdir dir && cd $_
```
Jump to a directory. Execute a command. Jump back to current directory
```
$ (cd /tmp && ls)
```
Show PATH in a human-readable way
```
$ echo $PATH | tr ':' '\n'
$ tr ':' '\n' <<< $PATH 
```
Quickly rename a file
```
$ mv filename.{old,new}
$ mv filename.{png,jpg} 
```
Run a command from the history
```
$ history
 ...
 1225  ls -l
 1226  git status
 1227  history
$ !-3
$ !1225
```
Displays a calendar
``` 
cal 1 1980 
```
http://arturoherrero.com/2013/11/29/command-line-one-liners/

See logs update
```
tail -f foo.log
```
### Directory stack
pushd/popd [wikipedia](http://en.wikipedia.org/wiki/Pushd_and_popd)

### npm
list npm packages
```
npm ls [--depth=0]
```

list registries (and current registry)
```
slc registry
```

change registry
```
$ slc registry use xxxx
or
$ slc registry use default
```
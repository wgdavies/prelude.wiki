# Useful Keyboard Shortcuts in Emacs Prelude
I love Emacs and I love Emacs Prelude, but trying to learn a new environment 
can be tricky. Here is a list of the some of the most common Emacs / Prelude 
keybindings (shortcuts) that I use. Hope they are of use to you or feel 
free to contribute suggestions! 


### Legend
* `C` == Control key; thus, `C-c` means Control-C, `C-x` means Control-X, &c
* `M` == Meta key, e.g Option button
* `S` == Super key, e.g Command or Diamond button

Keys that are connected by `-`s are chorded; e.g `C-M-\` means "Press and 
hold the Control and Meta keys whilst typing the `\` key", as opposed to a 
modal command string. 

Modal commands are strings preceded by a control sequence. Thus, `C-c p 4 g` 
means "Type Control-C, release, then type the `p`, `4`, and `g` keys in 
order. Text surrounded by `<angle brackets>` indicates text entered by the 
user, e.g `C-s <search string>` to run the search mode and find "search 
string" in the current buffer.

> **NOTE** 
> 
> Spaces in the examples are for clarity of display & reading; they are 
> _not_ entered for mode strings (though can certainly be included in
> search strings, &c). Note also that mode strings may include the spacebar 
> which will be delineated as `Spc`, e.g: `C-Spc` (to set a marker). 


## Help
* `C-h b`  : Find keybinding (shortcut) for Emacs command
             (e.g "beginning-of-line")
* `C-x C-f`: HELP! I've fallen into a `helm-help` buffer and I can't get out!
             This is the standard file-open command, of course, which breaks
             the chain of madness and lets us get back to a previously-opened
             or new file.


## Navigating
### Lines
* `C-a`           : Beginning of (indent) line
* `C-e`           : End of line
* `C-p`           : Move point up to previous line
* `C-n`           : Move point down to next line
* `M-p`           : Move previous line up to point
* `M-p`           : Move next line down to point

### Regions
* `M-a`             : Beginning of statement
* `M-e`             : End of statement
* `C-M-a`           : Beginning of (containing) function
* `C-M-e`           : End of (containing) function
* `C-M-n`           : Jump to next list (like statement)
* `C-M-p`           : Jump to previous list (like statement)
* `M-Shift-UpArrow` : Move line up to previous line
* `M-Shift-DnArrow` : Move line down to next line

### Bookmarks
* `C-x r m <name>`: Set bookmark point (with optional `<name>`)
* `C-x r b <name>`: Return to (optionally `<name>`d) bookmark

### Prelude
* `C-c p f` : Ido project file navigator
* `C-c k`   : Kill all buffers except current

## Editing
### Lines
* `M-Shift-UpArrow` : Move line up to previous line
* `M-Shift-DnArrow` : Move line down to next line
* `S-j`             : Join next line to end of this line

### Regions
* `M-;`             : Un/Comment region
* `C-M-\`           : Indent region to correct contextual scope
* `C-c C-\`         : Backslash-escape (line ends of) region
* `C-M-h`           : Highlight (mark) function as region
* `C-M-Tab`         : Run CLang-format on region

### Minibuffer
* `C-r` : Edit search/replace minibuffer line(s)


## Searching
* `C-s`     : Classic search 
* `M-%`     : Classic search and replace
* `S-p 4 g` : `grep` all project files for string at point/cursor


## Windows
* `C-x 2` : Create a new window below this one
* `C-x 3` : Create a new window next to this one
* `C-x +` : Balance all windows
* `C-c k` : Kill all buffers except current


## Open Terminal
* `C-c t`   : Runs the ANSI Terminal emulator (generally the best option)
* `C-x m`   : Runs the Emacs Shell (for LISP interpretation, &c)
* `C-x M-m` : Runs a dumb terminal session 


# References
https://wikemacs.org/wiki/C-ide

https://github.com/bbatsov/prelude

http://tuhdo.github.io/index.html

https://projectile.readthedocs.io/en/latest/

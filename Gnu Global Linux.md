# How to use GNU Global on Linux
----

## Introduction
* You can use **_GNU Global_** to create a project in **_EDE_** (part of **_CEDET_**)

## Settings
* You must have install **_Gnu Global_** with your package manager
* You can create a `gtags.file` in the root of your project.
* put each file in relative path of your project, like [.emacs.d/gtags.file for this project](https://github.com/claudetete/.emacs.d/blob/master/.emacs.d/gtags.file) (one by line)
* you can run in the root of your project
```Shell
  $ gtags -f gtags.file
```
* it will create three files (`GTAGS`, `GRTAGS` and `GPATH`)
* this file are used by `global` to find the root of your project and find tags (`global` executable is used directly by _Emacs_ or _CEDET_ with _gtags mode_ when it want find a tags or a file)
* create a file at the root of your project like [.emacs.d/myproject.ede.el](https://github.com/claudetete/.emacs.d/blob/master/.emacs.d/myproject.ede.el) (this is for CEDET)
* edit the file to match with the need of your project
* add a line in `.emacs.d/profile/profile-yourname.el` to load this file in list `profile-ede-project` (this will be used by `.emacs.d/dotemacs/project.el`)
* it will load each EDE project file at emacs starting
* start Emacs and if everything is OK you can see your project in the top left frame (ECB directory window) else a message starting with `**` has been added in `*Messages*` buffer
* after an modification in source code, you can run to update anywhere in you project (it take few seconds):
```Shell
 $ global -uv
```
* **_Gnu Global_** can be used outside Emacs (see README in `/usr/local/share/gtags/`)

## Use
in Emacs:
* find a file in your project by the shortcut `C-c f`, it prompts you about a pattern (regex) to search the file (by gtags)
* search in each file of your project with `C-M-.` (by gtags)
* search a symbol definition `C->`, return with `C-<` (custom shortcuts) (by CEDET)
* after a small idle time your file is parsed by semantic and you can see function/variable in the third left frame (ECB methods window)
* you can force the parsing with `C-c , ,`  (by CEDET)
* you can go to the include file with `C-c , u` (by CEDET)
* you can show all calls of the current function with `C-c , G` (by CEDET)

----

## About
* a lot of stuff are load in CEDET, which can be slow with a low processor.
* see CEDET, ECB and Gtags slides in https://github.com/claudetete/.emacs.d/blob/master/.emacs.d/features.pdf (63 to 68)
* see http://alexott.net/en/writings/emacs-devenv/EmacsCedet.html to more explanation about CEDET/semantic
* see http://www.gnu.org/software/global/global.html to more explanation about GNU Global

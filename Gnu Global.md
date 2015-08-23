# How to use GNU Global on MS Windows
----

## Introduction
* If you are here you already know **_GNU Global_** (and gtags) otherwise it is a tags system like ctags
* You can use **_GNU Global_** to create a project in **_EDE_** (part of **_CEDET_**)

## Without my configuration
### Gtags
##### Install
* You must have unzipped [.emacs.d/plugins/gnu_global_628wb.zip](https://github.com/claudetete/.emacs.d/blob/master/.emacs.d/plugins/gnu_global_628wb.zip) or upper version, or try last version from http://www.gnu.org/software/global/download.html Win32 binaries

##### Create Tags
* Create a file `gtags.file` in the root of your project.
* put each project file in relative path, like [.emacs.d/gtags.file for this project](https://github.com/claudetete/.emacs.d/blob/master/.emacs.d/gtags.file) (one by line)
* Run in the root of your project, in a console
```
  c:\path\to\gnu_global_628wb\bin\gtags.exe -f gtags.file
```
* it will create three files (`GTAGS`, `GRTAGS` and `GPATH`)
* these files are used by `global.exe` to find the root of your project and find tags (`global.exe` is used directly by _Emacs_ with _gtags mode_ when you want find a tags or a file)

##### Update Tags
* Run this to update after a modification in source code (can be done anywhere in you project), it take few seconds:
```
  c:\path\to\gnu_global_622wb\bin\global.exe -uv
```
* GNU Global can be used outside Emacs, see README file in `gnu/global/path/share/gtags/`

### Emacs
##### Settings
* the most simple is to add this in your .emacs file (it loads _gtags_ only with C mode)
```Emacs_Lisp
(add-to-list 'load-path "c:/path/to/gnu_global_628wb/share/gtags/")
(autoload 'gtags-mode "gtags-mode" "Loading GNU Global")
(add-hook 'c-mode-hook '(lambda ()
          (gtags-mode t)
          (setq gtags-global-command "c:/path/to/gnu_global_622wb/bin/global.exe")
          (setq gtags-suggested-key-mapping t)))
```
##### Use
* Default shortcuts `C-c P` _gtags-find-file_, `C-c t` _gtags-find-tag_, `C-c g` _gtags-find-with-grep_, etc

----

## With my configuration
I consider that you have already done the [Installation](https://github.com/claudetete/.emacs.d/wiki/Installation)

### Gtags
##### Install
* You must have unzipped [.emacs.d/plugins/gnu_global_628wb.zip](https://github.com/claudetete/.emacs.d/blob/master/.emacs.d/plugins/gnu_global_628wb.zip) in `.emacs.d/plugins/` folder.

##### Create Tags
* Create a file `gtags.file` in the root of your project.
* Put each project file in relative path, like [.emacs.d/gtags.file for this project](https://github.com/claudetete/.emacs.d/blob/master/.emacs.d/gtags.file) (one by line)
* Run in the root of your project (in a console)
```
  c:\path\to\.emacs.d\plugins\gnu_global_628wb\bin\gtags.exe -f gtags.file
```
* it will create three files (`GTAGS`, `GRTAGS` and `GPATH`)
* this file are used by `global.exe` to find the root of your project and find tags (`global.exe` is used directly by _Emacs_ or _CEDET_ with _gtags_ when you want find a tags or a file)
* redo this section for each project

##### Update Tags
* Run this to update after a modification in source code, (can be done anywhere in you project), it take few seconds:
```
  c:\path\to\.emacs.d\plugins\gnu_global_622wb\bin\global.exe -uv
```
* Gnu Global can be used outside Emacs, see README in `c:\path\to\.emacs.d\plugins\gnu_global_628wb\share\gtags\`

### Emacs
##### EDE settings (with CEDET)
* Create a file at the root of your project like [.emacs.d/myproject.ede.el](https://github.com/claudetete/.emacs.d/blob/master/.emacs.d/myproject.ede.el) (this is for CEDET)
* Edit the file to match with the need of your project
* Add a line in your `.emacs.d\profile\profile-yourname.el` to load this file in list `profile-ede-project`
* It will load each EDE project file at Emacs starting
* Start Emacs and if everything is OK you can see your project in the top left frame (ECB directory window) else a message starting with `"**"` has been added in `*Messages*` buffer (`C-h e`).

##### Use
CEDET (EDE for project management, Semantic) will use GNU Global to search in project file/tags
* Find a file in your project by the shortcut `C-c f`, function _gtags-find-file_ it prompts you about a pattern (regex) to search the file (by gtags)
* Search in each file of your project with `C-M-.`, function  (by CEDET)
* Search a symbol definition `C->`, return with `C-<` (custom shortcuts) (by CEDET)
* After a small idle time your file is parsed by semantic and you can see function/variable in the third left frame (ECB methods window)
* Force the parsing with `C-c , ,` (by CEDET)
* Go to the include file with `C-c , u` (by CEDET)
* Show all calls of the current function with `C-c , g` (by CEDET)

----

## About
* a lot of stuff are load in CEDET, which can be slow with a low processor.
* see CEDET, ECB and Gtags slides in https://github.com/claudetete/.emacs.d/blob/master/.emacs.d/features.pdf (63 to 68)
* see http://alexott.net/en/writings/emacs-devenv/EmacsCedet.html to more explanation about CEDET/semantic
* see http://www.gnu.org/software/global/global.html to more explanation about GNU Global

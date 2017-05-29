# How to use GNU Global on Linux
----

## Introduction
* If you are here you already know **_GNU Global_** (and gtags) otherwise it is a tags system like ctags
* ~~You can use **_GNU Global_** to create a project in **_EDE_** (part of **_CEDET_**)~~ I do not use anymore ECB/CEDET/EDE with GNU Gobal, I move to Helm/Projectile which work well with Emacs 24 or 25

## Settings
### Install
* You must have install **_Gnu Global_** with your package manager
* the most simple is to add this in your .emacs file (it loads _gtags_ only with C mode)
```Emacs_Lisp
(add-to-list 'load-path "c:/path/to/gnu_global_628wb/share/gtags/")
(autoload 'gtags-mode "gtags-mode" "Loading GNU Global")
(add-hook 'c-mode-hook '(lambda ()
          (gtags-mode t)
          (setq gtags-global-command "c:/path/to/gnu_global_622wb/bin/global.exe")
          (setq gtags-suggested-key-mapping t)))
```
* or use the new interface ggtags.el (in .emacs.d/plugins)

### Create Tags
* You can create a `gtags.file` in the root of your project.
* put each file in relative path of your project, like [.emacs.d/gtags.file for this project](https://github.com/claudetete/taquouner/blob/master/.emacs.d/gtags.file) (one by line)
* you can run in the root of your project
```Shell
  $ gtags -f gtags.file
```
* it will create three files (`GTAGS`, `GRTAGS` and `GPATH`)
* this file are used by `global` to find the root of your project and find tags (`global` executable is used directly by _Emacs_ with _gtags mode_ when it want find a tags or a file)

### Update Tags
* Run this to update after a modification in source code (can be done anywhere in you project), it take few seconds:
```Shell
 $ global -uv
```
* **_Gnu Global_** can be used outside Emacs (see README in `/usr/local/share/gtags/`)

## Usage
* Default shortcuts `C-c P` _gtags-find-file_, `C-c t` _gtags-find-tag_, `C-c g` _gtags-find-with-grep_, etc

## Integration
* GNU Global is integrated to Projectile (project manager), it ask root of project and run GNU Global on all files.
* It is also nicely, integrated with Helm to display results of search

----

## About
* see http://www.gnu.org/software/global/global.html to more explanation about GNU Global

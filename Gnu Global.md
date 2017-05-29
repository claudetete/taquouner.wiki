# How to use GNU Global on MS Windows
----

## Introduction
* If you are here you already know **_GNU Global_** (and gtags) otherwise it is a tags system like ctags
* You can use **_GNU Global_** to create a project in:
** **_EDE_** (part of **_CEDET_**) (I do not use anymore ECB/CEDET/EDE)
** Helm/Projectile (which work well with Emacs 24 or 25 unlike ECB)

## Settings
### Without my configuration
#### Install
* You must have unzipped [.emacs.d/plugins/gnu_global_656wb.zip](https://github.com/claudetete/taquouner/blob/master/.emacs.d/plugins/gnu_global_656wb.zip) or upper version, or try last version from http://www.gnu.org/software/global/download.html Win32 binaries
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

### With my configuration
I consider that you have already done the [Installation](https://github.com/claudetete/taquouner/wiki/Installation)

#### Install
* You must have unzipped [.emacs.d/plugins/gnu_global_656wb.zip](https://github.com/claudetete/taquouner/blob/master/.emacs.d/plugins/gnu_global_656wb.zip) in `.emacs.d/plugins/` folder.
* and enable it with section-mode-gnu-global variable in profile file

### Create Tags
* Create a file `gtags.file` in the root of your project.
* put each project file in relative path, like [.emacs.d/gtags.file for this project](https://github.com/claudetete/taquouner/blob/master/.emacs.d/gtags.file) (one by line)
* Run in the root of your project, in a console
```
  c:\path\to\gnu_global_656wb\bin\gtags.exe -f gtags.file
```
* it will create three files (`GTAGS`, `GRTAGS` and `GPATH`)
* these files are used by `global.exe` to find the root of your project and find tags (`global.exe` is used directly by _Emacs_ with _gtags mode_ when you want find a tags or a file)

* Projectile manage GNU Global files creation, first time you try using tag (ask root then run command gtags on all found file from root)

### Update Tags
* Run this to update after a modification in source code (can be done anywhere in you project), it take few seconds:
```
  c:\path\to\gnu_global_628wb\bin\global.exe -uv
```
* GNU Global can be used outside Emacs, see README file in `gnu/global/path/share/gtags/`


### Usage
* Default shortcuts `C-c P` _gtags-find-file_, `C-c t` _gtags-find-tag_, `C-c g` _gtags-find-with-grep_, etc

## Integration
* GNU Global is integrated to Projectile (project manager), it ask root of project and run GNU Global on all files.
* It is also nicely, integrated with Helm to display results of search

----

## About
* see http://www.gnu.org/software/global/global.html to more explanation about GNU Global

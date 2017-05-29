# How to use GNU Emacs as portable application
----

## Presentation
* I will not guarantee, it is fully portable (without leaving trace). But this will work from an usb key and on a MS Windows without admin rights.


I highly recommend installing [Cygwin](http://www.cygwin.com), [MSYS](http://www.mingw.org/wiki/msys) and [GnuWin32](https://sourceforge.net/projects/getgnuwin32/files/latest/download?source=files).

You can create a directory at root of you usb stick like `emacs_portable` and put everything in it, this will be your HOME.

## Cygwin
* Install directly on usb stick, then remove files:
   * cygwin/etc/fstab
   * cygwin/etc/group
   * cygwin/etc/passwd

## MSYS and GnuWin32
* Install directly on usb stick

## Font
* see [Installation#Font](https://github.com/claudetete/taquouner/wiki/Installation#font) to choose a font

* If you do not have admin rights, you can use [RegisterFont](https://sites.google.com/site/anoopengineer2/RegisterFont.zip)
* example of .bat file to register a font like Proggy Tiny SZ font
```bat
RegisterFont.exe add ProggyTinySZ.fon
```
##### OR
* If you do not have admin rights and .net [regfont](https://docs.google.com/open?id=0B1NmJ1DK99fpaUZGUjdFRWhGVzA)
* example of .bat file to register a font like Proggy Tiny SZ font
```Batchfile
regfont.exe --add ProggyTinySZ.fon
```
This is needed at each boot.


## Configuration
* Download the last [stable](https://github.com/claudetete/taquouner/releases) or [snapshot](https://github.com/claudetete/taquouner/archive/master.zip) OR Clone/Fork the repository `git clone https://github.com/claudetete/taquouner.git`

## Set HOME
* Put the _.emacs.d/_ folder and all its content in your HOME directory (you cannot rename a file/folder which start with a dot with MS Windows)
* copy _.emacs.d/site-start.el_ in the folder _emacs-24.2/site-lisp/_
* copy the _.emacs.d/.emacs_ file in your HOME
* edit the file and change the path to yours, and environment variable to set portable
```elisp
  (defvar dotemacs-path "./.emacs.d"))
  (setenv "PORTABLE_VERSION" "TRUE")
  (load-file (concat dotemacs-path "/emacs.el"))
```

### Settings
* Start Installation from [Installation#Mode](https://github.com/claudetete/taquouner/wiki/Installation#mode)
* In [Installation#Profile](https://github.com/claudetete/taquouner/wiki/Installation#profile) _profile-emacs-portable_ is used as profile with `"PORTABLE_VERSION"` environment variable set to `"TRUE"`, you can be inspired by this profile to create you own (and edit `.emacs.d/dotemacs/profile.el` to replace `profile-emacs-portable`).
* Each path have to be relative to `HOME` (see in `.emacs.d/profile/profile-emacs-portable.el`)

----

### Shortcut

* copy `GNU Emacs 24.2 Portable.bat` file at your `HOME`, and adapt the path for emacs, and you can run GNU Emacs from usb stick also when the path of the usb stick has changed

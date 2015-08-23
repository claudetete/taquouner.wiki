# How to install GNU Emacs and this configuration on MS Windows.
----

## Presentation
* If you are not familiar with Emacs, read these [Slides](https://github.com/claudetete/.emacs.d/blob/master/.emacs.d/features.pdf) of some of its features (created with Emacs)

## GNU Emacs
* Download [Emacs 24.5](http://ftp.igh.cnrs.fr/pub/gnu/emacs/windows/emacs-24.5-bin-i686-mingw32.zip) or [Emacs 24.5 64bits](http://sourceforge.net/projects/emacsbinw64/files/release/emacs-bin-w64-24.5-1.7z/download)
* Just unzip where you want install it.
* Done :)

I highly recommend installing [Cygwin](http://www.cygwin.com) (with aspell or hunspell package), [MSYS](http://www.mingw.org/wiki/msys) and [GnuWin32](https://sourceforge.net/projects/getgnuwin32/files/latest/download?source=files)
You can give a try to [EZWinPorts](https://sourceforge.net/projects/ezwinports/) (not tested)

## Font
* [Anonymous Pro](http://www.ms-studio.com/FontSales/AnonymousPro-1.002.zip) http://www.ms-studio.com/FontSales/anonymouspro.html
* [Deja Vu Sans Mono](http://sourceforge.net/projects/dejavu/files/dejavu/2.33/dejavu-sans-ttf-2.33.zip) http://dejavu-fonts.org/wiki/Main_Page
* [Inconsolata](http://levien.com/type/myfonts/Inconsolata.otf) http://levien.com/type/myfonts/inconsolata.html
* [Monaco](http://www.gringod.com/wp-upload/MONACO.TTF) (I use this one) http://www.gringod.com/wp-upload/MONACO.TTF
* [Pro Font](http://www.tobiasjung.net/download.php?file=ProFontWinTweaked.zip) http://www.tobias-jung.de/seekingprofont/
* [Proggy Tiny Slashed Zero](http://www.proggyfonts.com/download/download_bridge.php?get=ProggyTinySZ.zip) (and also this one) http://www.proggyfonts.com/

Install the font you want to use [Install font under MS Windows](http://support.microsoft.com/kb/314960) (if you do not know, install all).

## Configuration
* Download the last zip configuration [stable](https://github.com/claudetete/.emacs.d/tags) or [snapshot](https://github.com/claudetete/.emacs.d/archive/master.zip) or Clone/Fork the repository `git clone https://github.com/claudetete/.emacs.d.git`

----

## To have default configuration
#### Set HOME
* Set Environment Variable `%HOME%` to a directory of your choice [Modify environment variable under MS Windows XP](http://support.microsoft.com/kb/310519)
* Put the _`.emacs.d/`_ folder and all its content in your `HOME` directory (you cannot rename a folder which start with a dot with MS Windows)
* copy the _`.emacs.d/.emacs`_ file in your `HOME`
* edit the file and change the path to yours
```Emacs_Lisp
  (defvar dotemacs-path "c:/path/to/.emacs.d"))
```
* With MS Windows you must logout then login to set `HOME`

#### Mode
* unzip
  * .emacs.d/plugins/cedet-1.1.tar.gz
  * .emacs.d/plugins/ecb_patched_to_work_with_cedet_1_1.tar.gz
  * .emacs.d/plugins/yasnippet-0.6.1c.tar.gz
  * .emacs.d/plugins/gnu_global_628wb.zip
* directly in the _`.emacs.d/plugins`_ directory (you can use 7-Zip to unzip http://www.7-zip.org/)

#### Byte Compile CEDET mode
* remove/zip folders/files :
  * c:/path/to/youremacs/emacs/lisp/cedet/
  * c:/path/to/youremacs/emacs/lisp/speedbar.el
  * c:/path/to/youremacs/emacs/lisp/emacs-lisp/eieio-base.el
  * c:/path/to/youremacs/emacs/lisp/emacs-lisp/eieio-comp.el
  * c:/path/to/youremacs/emacs/lisp/emacs-lisp/eieio-custom.el
  * c:/path/to/youremacs/emacs/lisp/emacs-lisp/eieio-datadebug.el
  * c:/path/to/youremacs/emacs/lisp/emacs-lisp/eieio-opt.el
  * c:/path/to/youremacs/emacs/lisp/emacs-lisp/eieio-speedbar.el
  * c:/path/to/youremacs/emacs/lisp/emacs-lisp/eieio.el
  * and same name but with .elc (if present)
* edit _`.emacs.d/plugins/cedet-1.1/cedet-build.bat`_
* replace the path of:
```Batch_file
"C:\path\to\emacs\bin\runemacs.exe" -Q -l cedet-build.el -f cedet-build
```
* run _.emacs.d/plugins/cedet-1.1/cedet-build.bat_ to byte compiled the CEDET mode, type `y` if it asks something
* you can close Emacs when you see:
```


Done.
```

#### Generate autoload files
* edit _`.emacs.d/plugins/autoloads.bat`_
* replace the path of Emacs:
```Batch_file
"C:\path\to\emacs\bin\runemacs.exe" -Q -l autoloads.el -f autoloads
```
* run it, it will create some `autoload-xxxx.el` files.

#### Install AUCTex mode (optional)
* Step only for Emacs from GNU Emacs website (not necessary for Emacs 64bits):
  * libpng/zlib http://www.gtk.org/download/win32.php
  * libtiff http://gnuwin32.sourceforge.net/packages/tiff.htm
  * giflib http://gnuwin32.sourceforge.net/packages/giflib.htm
  * libjpeg http://gnuwin32.sourceforge.net/packages/jpeg.htm
  * xpmlib http://gnuwin32.sourceforge.net/packages/xpm.htm
  * unzip all dll files in `emacs-2x.x/bin/`
  * LaTeX engine (like MiKTex or TeXLive) (/bin folder must be in PATH environment variable)
  * GhostScript (/bin folder must be in PATH environment variable)
* unzip .emacs.d/plugins/auctex-11.87-e24.2-msw.zip or latest in emacs root installation folder (not bin)

----

#### Profile
* copy the _`.emacs.d/profile/profile-default.el`_ file and rename it (example: _`profile-a-name-you-want.el`_)
* do the same for the _`.emacs.d/profile/profile-default-private.el`_ file
* edit them to replace all occurrences of _`profile-default`_ by _`profile-a-name-you-want`_

#### Profile name
* edit _`.emacs`_ file in your `HOME`
* replace `my-profile` by your profile name
```Emacs_Lisp
  (defvar profile-name "my-profile")
```

### All settings
* all settings are in _`.emacs.d/profile/profile-a-name-you-want.el`_ file so edit it
* section-xxx enable/disable a section of settings, by example `(setq section-languages-c-indent-preprocessor t)` enable the indentation like C code of C preprocessor (`#define`, `#ifdef`, etc)

#### Set Cygwin/MSYS/GnuWin32 Path
* search `profile-path`
* replace all the path in
```Emacs_Lisp
  (setq profile-path
    (concat
      "c:/path/to/msys/bin"             ";"
      "c:/path/to/cywin/bin"            ";"
      "c:/path/to/cygwin/usr/bin"       ";"
      "c:/path/to/cygwin/usr/local/bin" ";"
      "c:/path/to/version/control/bin"  ";"
      "c:/path/to/gnuwin32/bin"         ";"
      "c:/WINDOWS"                      ";"
      "c:/WINDOWS/System32"             ";"
      )
    )

  ;; executables path
  (setq profile-exec-path
    '(
       "c:/path/to/msys/bin"
       "c:/path/to/cygwin/bin"
       "c:/path/to/cygwin/usr/bin"
       "c:/path/to/cygwin/usr/local/bin"
       "c:/WINDOWS"
       "c:/WINDOWS/System32"
       )
    )
```

#### Set Path of shell
* search `profile-shell-file-name`
* replace the path of
```Emacs_Lisp
  ;; shell
  (setq profile-shell-file-name "c:/path/to/cygwin/bin/bash.exe")
```

#### Set Path of ECB Directory Frame
* search `profile-ede-project`
* add each file of each project like the example _`.emacs.d/dotemacs.ede.el`_
```Emacs_Lisp
  (setq profile-ede-project
    '(
       ;; project
       "c:/path/to/project/project.ede.el"
       "c:/path/to/project/second/project.ede.el"
       )
    )
```
* you can put more with the same format.

* search `profile-ecb-source-path`
* replace `c:/path/i/want/to/have/in/ecb/directory/` with a path you would have access to. (in the top left frame in [Screenshot](https://github.com/claudetete/.emacs.d/wiki/Screenshot))
* only path with '/' are accepted (with '\' you will get an error: `Non-hex digit used for Unicode escape`).
```Emacs_Lisp
  (setq profile-ecb-source-path
    '(
       ;; before is put the ede projects (see project.el)
       ("c:/path/i/want/to/have/in/ecb/directory/"        "display name")
       ("c:/second/path/i/want/to/have/in/ecb/directory/" "display name2")
       )
    )
```
* you can put more with the same format.

#### Set filter of ECB Directory/Source Frame
* you can do this step only if you have any knowledge of regex
* search `ecb-excluded-directories-regexps` and add regex to exclude some directory
* search `ecb-source-file-regexps` and complete the regex to exclude some file
* search `ecb-sources-exclude-cvsignore` and add all file from your version control system
* search `ecb-history-make-buckets` and add regex to group the file in history
* I highly recommend to read the manual of ECB to fill this variable

#### Languages
* search `profile-c-indent-offset`
* replace 2 with the number of space you want for indentation in you C code (can be set in ede project)
```Emacs_Lisp
  ;; indentation offset in C
  (setq profile-c-indent-offset 2)
```

* search `profile-c-extra-types`
* replace "ubyte", "ushort", etc by the custom type you have in you C code (can be useful to have syntax color)
```Emacs_Lisp
  ;; new type
  (setq profile-c-extra-types
    '(
       "ubyte"
       "ushort"
       "ulong"
       "ulonglong"
       "sbyte"
       "sshort"
       "slong"
       "slonglong"
       )
    )
```
* you can put more with the same format.

#### Set Font
* search `profile-font`
* remove the `;;` in front of the line to the font you want to use and must be installed (see previous [Installation#Font](https://github.com/claudetete/.emacs.d/wiki/Installation#font)). (`;` mean comments)
```Emacs_Lisp
  (setq profile-font "Anonymous Pro-10")
```

#### Transparency
* search `profile-transparency`
* replace with the wanted value (0=full transparent, 100=opaque)
```Emacs_Lisp
  ;; transparency
  (setq profile-transparency 96)
```

#### Private
* edit `.emacs.d/profile/profile-a-name-you-want-private.el`
* replace **Your beautiful name** with your name or whatever
```Emacs_Lisp
  (setq profile-username "Your beautiful name")
```
* other settings are useful only if you want calendar and google calendar

----

#### Set Shortcut in Context Menu for each file in Explorer
* edit `.emacs.d/dotemacs/add_shortcut_in_context_menu.reg` file
* replace `Edit with &GNU Emacs` by whatever you want display in the context menu (right click) in the explorer
```
@="Edit with &GNU Emacs"
```
* replace the correct path for the line:
```
@="C:\\path\\to\\emacs\\bin\\emacsclientw.exe -n --alternate-editor=\"C:\\path\\to\\emacs\\bin\\runemacs.exe\" \"%1\""
```
* save and run the .reg

#### Create Shortcut to Run Emacs
* Create a shortcut of `C:\your\path\install\emacs\bin\emacsclientw.exe`
* edit its properties
* add in the target area:
```
--alternate-editor="C:\path\to\emacs\bin\runemacs.exe" ""
```

#### Run Emacs with the created shortcut
* Now you can work with your Emacs.

----

## Useful reading
* There is a lot of tutorials on the web:
* to start you can read the glossary in the [.emacs.d/emacs.el](https://github.com/claudetete/.emacs.d/blob/master/.emacs.d/emacs.el) or in [Glossary](https://github.com/claudetete/.emacs.d/wiki/Glossary):
* Then read (here in french you can easily find in english):
  * http://doc.ubuntu-fr.org/emacs#utilisation
  * https://help.ubuntu.com/community/EmacsHowto#A_Quick_Introduction
  * http://www.emacswiki.org/emacs-fr/NouvelUtilisateurEmacsR�f�renceS�quencesDeTouches

----

## Add-On/Plug-in
Named **Mode** in GNU Emacs, If you want to add one see [EmacsWiki](http://www.emacswiki.org/), and put configuration in `function-to-call-after-loading-conf` function in your `profile-a-name-you-want.el`.

### ECB (Emacs Code Browser)
It transforms Emacs into a nice modern IDE.
* `.emacs.d/dotemacs/project.el` load some project file for EDE mode (project manager, part of CEDET (which contains semantic...))
* I always use the project file for EDE mode with GNU Global (see [Gnu Global](https://github.com/claudetete/.emacs.d/wiki/Gnu%20Global) for more)

### CEDET
* CEDET/semantic can analyze each file for tags, etc only if it is a part of a EDE project file and it is loaded.
* It uses by ECB mode to have completion and information about each tags.

----

## For more Help
* http://www.emacswiki.org/ (a lot of useful things but also some deprecated or in a mess)
* http://xahlee.org/emacs/ (nice help for an emacs novice to understand vocabulary)
* Any blog, github repository of configuration, mailing list can bring help

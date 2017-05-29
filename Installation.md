# How to install GNU Emacs and this configuration on MS Windows.
----

## Presentation
* ~~If you are not familiar with Emacs, read these [Slides](https://github.com/claudetete/taquouner/blob/master/.emacs.d/features.pdf) of some of its features (created with Emacs) maybe a little deprecated it was written for Emacs 23~~

## GNU Emacs
* Download [Emacs 25.2 vanilla](https://ftp.gnu.org/gnu/emacs/windows/emacs-25.2-x86_64.zip) or [Emacs 25.2 + optional dll](https://github.com/zklhp/emacs-w64/releases/download/784602b/emacs-w64-25.2-O2-with-modules.7z)
* Just unzip where you want install it.
* Done :)

I highly recommend installing [MSYS2](http://msys2.github.io/) to have any linux executable, maybe needed for some functionality (grep, find, ls, etc).
MSYS2 is very easy to use, with included packages manager (pacman from archlinux) but other can provide linux environnement on MS Windows, see below.
[Cygwin](http://www.cygwin.com), [MSYS](http://www.mingw.org/wiki/msys), [GnuWin32](https://sourceforge.net/projects/getgnuwin32/files/latest/download?source=files) or [EZWinPorts](https://sourceforge.net/projects/ezwinports/) can be tried but not tested.

## Font
* [Anonymous Pro](http://www.ms-studio.com/FontSales/AnonymousPro-1.002.zip) http://www.ms-studio.com/FontSales/anonymouspro.html
* [Deja Vu Sans Mono](http://sourceforge.net/projects/dejavu/files/dejavu/2.33/dejavu-sans-ttf-2.33.zip) http://dejavu-fonts.org/wiki/Main_Page
* [Inconsolata](http://levien.com/type/myfonts/Inconsolata.otf) http://levien.com/type/myfonts/inconsolata.html
* [Monaco](http://www.gringod.com/wp-upload/MONACO.TTF) (I use this one) http://www.gringod.com/wp-upload/MONACO.TTF
* [Pro Font](http://www.tobiasjung.net/download.php?file=ProFontWinTweaked.zip) http://www.tobias-jung.de/seekingprofont/
* [Proggy Tiny Slashed Zero](http://www.proggyfonts.com/download/download_bridge.php?get=ProggyTinySZ.zip) (and also this one) http://www.proggyfonts.com/

I recommand to not use a too tiny size for fonts because GNU Emacs on MS Windows can be slow when navigated in a file.

Install the font you want to use [Install font under MS Windows](http://support.microsoft.com/kb/314960) (if you do not know, install all).

## Configuration
* Download the last zip configuration [stable](https://github.com/claudetete/taquouner/releases) or [snapshot](https://github.com/claudetete/taqouner/archive/master.zip) or Clone/Fork the repository `git clone https://github.com/claudetete/taquouner.git`

----

## To have default configuration
#### Set HOME
* Set Environment Variable `%HOME%` to a directory of your choice [Modify environment variable under MS Windows XP](http://support.microsoft.com/kb/310519) (web search for upper version of MS Windows)
* Put the _`.emacs.d/`_ folder and all its content in your `HOME` directory (you cannot rename a folder which start with a dot with MS Windows)
* copy the _`.emacs.d/.emacs`_ file in your `HOME`
* edit the file and change the path to yours
```Emacs_Lisp
  (defvar dotemacs-path "c:/path/to/.emacs.d"))
```
* With MS Windows you must logout then login to set `HOME`

#### Mode
* unzip following mode if you want use it
  * .emacs.d/plugins/helm-master.zip
  * .emacs.d/plugins/company-mode-0.8.12.zip and rename folder to company-mode
  * .emacs.d/plugins/dash.el-master.zip
  * .emacs.d/plugins/expand-region-master.zip
  * .emacs.d/plugins/gnu_global_656wb.zip
  * .emacs.d/plugins/magit-1.2.0.tar.gz
  * .emacs.d/plugins/projectile-master.zip
  * .emacs.d/plugins/pt_windows_amd64.zip or pt_windows_386.zip
  * .emacs.d/plugins/smartparens-master.zip
  * .emacs.d/plugins/irony-mode.zip
  * .emacs.d/plugins/haskell-mode-master.zip
* directly in the _`.emacs.d/plugins`_ directory (you can use 7-Zip to unzip http://www.7-zip.org/)

#### Generate autoload files
* edit _`.emacs.d/plugins/autoloads.bat`_
* replace the path of Emacs:
```Batch_file
"C:\path\to\emacs\bin\runemacs.exe" -Q -l autoloads.el -f autoloads
```
* run it, it will create some `autoload-xxxx.el` files.

#### Install AUCTex mode (optional)
* Step only for Emacs vanilla (not necessary for Emacs + optional dll):
  * libpng/zlib http://www.gtk.org/download/win32.php
  * libtiff http://gnuwin32.sourceforge.net/packages/tiff.htm
  * giflib http://gnuwin32.sourceforge.net/packages/giflib.htm
  * libjpeg http://gnuwin32.sourceforge.net/packages/jpeg.htm
  * xpmlib http://gnuwin32.sourceforge.net/packages/xpm.htm
  * unzip or extracted from MSYS2 all dll files in `emacs-2x.x/bin/`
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
* replace `my-profile` by your profile name (a-name-you-want)
```Emacs_Lisp
  (defvar profile-name "my-profile")
```

### All settings
* all settings are in _`.emacs.d/profile/profile-a-name-you-want.el`_ file so edit it
* section-xxx enable/disable a section of settings, by example `(setq section-languages-c-indent-preprocessor t)` enable the indentation like C code of C preprocessor (`#define`, `#ifdef`, etc)

#### Set Linux environment on MS Windows (MSYS2) Path
* search `profile-path`
* replace all the path in by following example
```Emacs_Lisp
  ;; PATH environment variable, concat with your PATH
  (setq profile-path
    (concat
      "c:/path/to/msys2/usr/bin"        ";"
      "c:/path/to/msys2/mingw/bin"      ";"
      "c:/path/to/msys2/mingw64/bin"    ";"
      "c:/path/to/cywin/bin"            ";"
      "c:/path/to/cygwin/usr/bin"       ";"
      "c:/path/to/cygwin/usr/local/bin" ";"
      "c:/path/to/version/control/bin"  ";"
      "c:/path/to/gnuwin32/bin"         ";"
      "c:/WINDOWS"                      ";"
      "c:/WINDOWS/System32"             ";"
      )
    )

  ;; executables path, fully overwritten
  (setq profile-exec-path
    '(
       "c:/path/to/msys2/usr/bin"
       "c:/path/to/msys2/mingw/bin"
       "c:/path/to/msys2/mingw64/bin"
       "c:/path/to/cygwin/bin"
       "c:/path/to/cygwin/usr/bin"
       "c:/path/to/cygwin/usr/local/bin"
       "c:/path/to/gnuwin32/bin"
       "c:/WINDOWS"
       "c:/WINDOWS/System32"
       )
    )
```

#### Project Manger (Projectile)
* add a `.projectile` file at root of each of your project, it will also recognize .git or .svn
* project will be automagically added to list of project when you edit one file in arborescence for the first time
* it also recognized a GNU GLOBAL file (GTAGS) at root
* set local variable for a project (like indentation, etc) [Projectile documentation](http://projectile.readthedocs.io/en/latest/configuration/#storing-project-settings)

#### Helm (replacement of dialog boxes or list or anything asking to choose)
* [Introduction of Helm](http://tuhdo.github.io/helm-intro.html) is full of example with animated gif to have explicit explanation
* It need a time to apprehend, workflow with Helm. Basic things are done differently (a fast hard drive like a ssd is recommanded)
  * TAB key is not the completion shortcut (give list of possible action on an element)
  * Left/Right Arrow do not move into the text (but when trying to open a file, it goes to parent folder or next matched folder)
  * real-time modification list when typing pattern to match
  * can replace any list for any mode in emacs
  * etc

#### Languages
* search `profile-c-indent-offset`
* replace 2 with the number of space you want for indentation in you C code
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
* remove the `;;` in front of the line to the font you want to use and must be installed (see previous [Installation#Font](https://github.com/claudetete/taquouner/wiki/Installation#font)). (`;` mean comments)
```Emacs_Lisp
  ;; example of font and size
  (setq profile-font "Anonymous Pro-10")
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
* each file will be opened in current emacs session (if section-environment-server is different of nil)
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
* to start you can read the glossary in the [.emacs.d/emacs.el](https://github.com/claudetete/taquouner/blob/master/.emacs.d/emacs.el) or in [Glossary](https://github.com/claudetete/taquouner/wiki/Glossary):
* Then read (here in french you can easily find in english):
  * http://doc.ubuntu-fr.org/emacs#utilisation
  * https://help.ubuntu.com/community/EmacsHowto#A_Quick_Introduction
  * https://www.emacswiki.org/emacs/NouvelUtilisateurEmacs

----

## Add-On/Plug-in
Named **Mode** in GNU Emacs, If you want to add one see [EmacsWiki](http://www.emacswiki.org/), and put configuration in `function-to-call-after-loading-conf` function in your `profile-a-name-you-want.el`.

----

## For more Help
* http://www.emacswiki.org/ (a lot of useful things but sometimes also some deprecated or in a mess, but my first source)
* http://xahlee.org/emacs/ (nice help for an emacs novice to understand vocabulary)
* Any blog, github repository of configuration, mailing list can bring help

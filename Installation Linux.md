# How to install GNU Emacs and this configuration on Linux.
----

## Presentation
* If you are not familiar with Emacs, read these [Slides](https://github.com/claudetete/.emacs.d/blob/master/.emacs.d/features.pdf) of some of its features (created with Emacs)

## GNU Emacs
 * Install from your packages manager or from source Emacs 24.5
 * Done :)

## Font
You can install the following fonts with your package manager:
 * Anonymous Pro "ttf-anonymous-pro" http://www.ms-studio.com/FontSales/anonymouspro.html
 * Deja Vu Sans Mono "ttf-dejavu" http://dejavu-fonts.org/wiki/Main_Page
 * Inconsolata "ttf-inconsolata" http://levien.com/type/myfonts/inconsolata.html
 * Monaco (I currently use this one) http://www.gringod.com/wp-upload/MONACO.TTF
 * Pro Font http://www.tobias-jung.de/seekingprofont/
 * Proggy Tiny Slashed Zero (an also this one) http://www.proggyfonts.com/
 * Droid Sans Mono "ttf-droid" http://www.droidfonts.com/
 * Terminus "xfonts-terminus" http://terminus-font.sourceforge.net/
 * Ubuntu Mono "ttf-ubuntu-font-family" http://font.ubuntu.com/

## Configuration
* Download the last zip configuration [stable](https://github.com/claudetete/.emacs.d/tags) or [snapshot](https://github.com/claudetete/.emacs.d/archive/master.zip) or Clone/Fork the repository `git clone https://github.com/claudetete/.emacs.d.git`

----

## To have default configuration
#### Set HOME
* Put the `.emacs.d/` folder and all its content in your `HOME` directory
* copy the `.emacs.d/.emacs` file in your `HOME`
* edit the file and change the path to yours
```Emacs_Lisp
  (defvar dotemacs-path "c:/path/to/.emacs.d"))
```

#### Get Mode
* unzip
  * .emacs.d/plugins/cedet-1.1.tar.gz
  * .emacs.d/plugins/ecb_patched_to_work_with_cedet_1_1.tar.gz
  * .emacs.d/plugins/yasnippet-0.6.1c.tar.gz
  * .emacs.d/plugins/gnu_global_628wb.zip
* directly in the _`.emacs.d/plugins`_ directory and check rights
* install **Gnu Global** with your package manager

#### Byte Compile CEDET mode
* remove/zip folders/files :
  * /usr/local/share/emacs/xx.x/lisp/cedet/
  * /usr/local/share/emacs/xx.x/lisp/speedbar.el
  * /usr/local/share/emacs/xx.x/lisp/emacs-lisp/eieio-base.el
  * /usr/local/share/emacs/xx.x/lisp/emacs-lisp/eieio-comp.el
  * /usr/local/share/emacs/xx.x/lisp/emacs-lisp/eieio-custom.el
  * /usr/local/share/emacs/xx.x/lisp/emacs-lisp/eieio-datadebug.el
  * /usr/local/share/emacs/xx.x/lisp/emacs-lisp/eieio-opt.el
  * /usr/local/share/emacs/xx.x/lisp/emacs-lisp/eieio-speedbar.el
  * /usr/local/share/emacs/xx.x/lisp/emacs-lisp/eieio.el
  * and same name but with .elc (if present)
* run in cedet unzipped folder
```Shell
  make
```

#### Generate autoload files
* run in a terminal in `.emacs.d/plugins/` folder:
```Shell
emacs -Q -l autoloads.el -f autoloads
```

----

#### Profile
* copy the `.emacs.d/profile/profile-default.el` file and rename it (example: `profile-a-name-you-want.el`)
* do the same for the `.emacs.d/profile/profile-default-private.el` file
* edit them to replace all occurrences of `profile-default` by `profile-a-name-you-want`
* edit `.emacs.d/.emacs` file in your `HOME`
* replace `my-profile` by your profile name
```Emacs_Lisp
  (defvar profile-name "my-profile")
```
## Settings
* all settings are in `.emacs.d/profile/profile-a-name-you-want.el` file so edit it
* section-xxx enable/disable a section of settings, by example `(setq section-languages-c-indent-preprocessor t)` enable the indentation like C code of C preprocessor (`#define`, `#ifdef`, etc)

#### Set PATH
* search `profile-path`
* replace all the path in:
```Emacs_Lisp
  (setq profile-path
    (concat
      "/bin" ";"
      "/usr/bin" ";"
      )
    )

  ;; executables path
  (setq profile-exec-path
    '(
       "/bin"
       "/usr/bin"
       )
    )
```

#### Set Path of shell
* search `profile-shell-file-name`
* replace the path of
```Emacs_Lisp
  ;; shell
  (setq profile-shell-file-name "bash")
```

#### Set Font
* search `profile-font`
* search `profile-font`
* remove the `;;` in front of the line to the font you want to use and must be installed (see previous [Installation#Font](https://github.com/claudetete/.emacs.d/wiki/Installation%20Linux#font)). (`;` mean comments)
```Emacs_Lisp
 (setq profile-font "Ubuntu Mono-8")
```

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

#### Set Path of ECB Directory Frame
* search `profile-ede-project`
* add each file of each project like the example `.emacs.d/dotemacs.ede.el`
```Emacs_Lisp
  (setq profile-ede-project
    '(
       ;; project
       "/path/to/project/project.ede.el"
       "/path/to/project/second/project.ede.el"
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
       ("/path/i/want/to/have/in/ecb/directory/"        "display name")
       ("/second/path/i/want/to/have/in/ecb/directory/" "display name2")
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

#### Run Emacs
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

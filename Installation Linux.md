# How to install GNU Emacs and this configuration on Linux.
----

## Presentation
* If you are not familiar with Emacs, read these [Slides](https://github.com/claudetete/taquouner/blob/master/.emacs.d/features.pdf) of some of its features (created with Emacs)

## GNU Emacs
 * Install from your packages manager or from source Emacs 25.1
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
* Download the last zip configuration [stable](https://github.com/claudetete/taquouner/releases) or [snapshot](https://github.com/claudetete/taquouner/archive/master.zip) or Clone/Fork the repository `git clone https://github.com/claudetete/taquouner.git`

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
  * .emacs.d/plugins/helm-master.zip
  * .emacs.d/plugins/company-mode-0.8.12.zip and rename folder to company-mode
  * .emacs.d/plugins/dash.el-master.zip
  * .emacs.d/plugins/expand-region-master.zip
  * .emacs.d/plugins/magit-1.2.0.tar.gz
  * .emacs.d/plugins/projectile-master.zip
* directly in the _`.emacs.d/plugins`_ directory and check rights
* install **Gnu Global** and **Platinium Search** with your package manager

#### Generate autoload files
* run in a terminal in `.emacs.d/plugins/` folder:
```Shell
emacs -Q -l autoloads.el -f autoloads
```

#### Install AUCTex mode (optional)
* Install LaTeX engine
* Install GhostScript (/bin folder must be in PATH environment variable)
* unzip .emacs.d/plugins/auctex-11.87-e24.2-msw.zip or latest in emacs root installation folder (not bin)

----

#### Profile
* copy the `.emacs.d/profile/profile-default.el` file and rename it (example: `profile-a-name-you-want.el`)
* do the same for the `.emacs.d/profile/profile-default-private.el` file
* edit them to replace all occurrences of `profile-default` by `profile-a-name-you-want`

#### Profile name
* edit `.emacs.d/.emacs` file in your `HOME`
* replace `my-profile` by your profile name
```Emacs_Lisp
  (defvar profile-name "my-profile")
```

### Settings
* all settings are in `.emacs.d/profile/profile-a-name-you-want.el` file so edit it
* section-xxx enable/disable a section of settings, by example `(setq section-languages-c-indent-preprocessor t)` enable the indentation like C code of C preprocessor (`#define`, `#ifdef`, etc)

#### Set PATH
* search `profile-path`
* replace all the path in:
```Emacs_Lisp
  ;; PATH environment variable, concat with your PATH
  (setq profile-path
    (concat
      "/bin" ";"
      "/usr/bin" ";"
      )
    )

  ;; executables path, fully overwritten
  (setq profile-exec-path
    '(
       "/bin"
       "/usr/bin"
       )
    )
```

#### Project Manger (Projectile)
* add a `.projectile` file at root of each of your project
* project will be automagically added to list of project when you edit one file in arborescence for the first time

#### Helm (replacement of dialog boxes or list or anything asking to choose)
* [Introduction of Helm](http://tuhdo.github.io/helm-intro.html) is full of example with animated gif to have explicit explanation
* It need a time to apprehend, workflow with Helm. Basic things it does differently
  * TAB key is not the completion shortcut (give list of possible action on an element)
  * Left/Right Arrow do not move into the text (but when trying to open a file, it goes to parent folder or next matched folder)
  * real-time modification list when typing pattern to match
  * etc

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
* remove the `;;` in front of the line to the font you want to use and must be installed (see previous [Installation#Font](https://github.com/claudetete/taquouner/wiki/Installation%20Linux#font)). (`;` mean comments)
```Emacs_Lisp
  (setq profile-font "Ubuntu Mono-8")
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
* to start you can read the glossary in the [.emacs.d/emacs.el](https://github.com/claudetete/taquouner/blob/master/.emacs.d/emacs.el) or in [Glossary](https://github.com/claudetete/taquouner/wiki/Glossary):
* Then read (here in french you can easily find in english):
  * http://doc.ubuntu-fr.org/emacs#utilisation
  * https://help.ubuntu.com/community/EmacsHowto#A_Quick_Introduction
  * http://www.emacswiki.org/emacs-fr/NouvelUtilisateurEmacsR�f�renceS�quencesDeTouches

----

## Add-On/Plug-in
Named **Mode** in GNU Emacs, If you want to add one see [EmacsWiki](http://www.emacswiki.org/), and put configuration in `function-to-call-after-loading-conf` function in your `profile-a-name-you-want.el`.

----

## For more Help
* http://www.emacswiki.org/ (a lot of useful things but sometimes also some deprecated or in a mess, but my first source)
* http://xahlee.org/emacs/ (nice help for an emacs novice to understand vocabulary)
* Any blog, github repository of configuration, mailing list can bring help

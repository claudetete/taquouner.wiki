# Introduction
----

## Presentation
I deliberately try to take point of view of people not used to Emacs.
* ~~You can read [.emacs.d/features.pdf Slides](https://github.com/claudetete/taquouner/blob/master/.emacs.d/features.pdf) created with Emacs which present some features of Emacs, to catch a brief glimpse of Emacs potential~~ Deprecated, must be updated to match Emacs 25.

### You can find here some help to start with Emacs principle.
* All adding shortcuts are thought for a QWERTY keyboard (some shortcut can be hurtful with an AZERTY keyboard)
* You must have read http://doc.ubuntu-fr.org/emacs#utilisation and [Glossary]
* *C-x* means key 'Control' + key 'x'
* *S-x* means key 'Shift' + key 'x'
* *M-x* means key 'Meta' + key 'x' (Meta = Alt with Emacs)
* *C-x c* means key 'Control' + key 'x' and after key 'c'
* *H-x* means key 'Hyper' + key 'x' (Hyper = Context Menu which is the key just at left of right Control)
* *s-x* means key 'Super' + key 'x' (Super = Windows which is the key Windows between Ctrl and Alt or Command for Apple)

## Details
### Default settings from this configuration
* See Tutorial for [Installation MS Windows] or [InstallationLinux Linux]
* Now you can work with your Emacs.

#### Essential shortcuts
| Shortcut | Description |
| :------: | :---------- |
| C-x C-c | quit Emacs |
| C-x C-s | save a buffer |
| C-x C-f | open a file (when use directory name it switch to Dired mode) |
| C-w | Cut |
| M-w | Copy |
| C-y | Paste |
| C-_ | Undo |
| C-g | Cancel every command |
| C-Space | put a mark (enable selection) |
| M-x myfunction | call myfunction |
| C-s | incremental search |
| F2 | Show/Hide Compile/Occur/Grep/Customize window  (every buffer named *`buffer`*) |
| C-Up/Down | navigate from empty line to empty line |
| C-h f | help about a function |
| C-h k | help about a shortcut |
| C-h a | regex search in help about function |


* The mouse scroll has acceleration by default be careful (I rarely use it)

You can find more in [.emacs.d/cheatsheet_en.pdf](https://github.com/claudetete/taquouner/blob/master/.emacs.d/cheatsheet_en.pdf)

## Issues/Update
If you want update some mode, fix or modify this configuration, fork it and ask for a pull request.

## Taquouner ethymology
Taquouner is a very old french dialiect verb which is no more used and means "lots of work but with few or none results".
I believe it really fits to the ideas that other people have on my activities of an "simple" editor configuration.

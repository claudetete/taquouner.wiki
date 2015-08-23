# Glossary

**Bold text** means it has a definition in this Glossary.

* **Backup file**: by default Emacs create a backup file of each saved file (ex: `emacs.el` (the file) and `emacs.el~` (the backup file))

* **Buffer**: each opened files (ex: `emacs.el`), Emacs window (ex: `*scratch*`, `*Messages*`), some `*buffer*` mode (`*Completions*`, `*ECB Analyze*`), ...

* **Completion**: tool to complete the word you are typing (`M-/`)

* **Customize**: Emacs settings saved by the interface

* **Cygwin**: Unix environment in a MS Windows world

* **Dired**: explorer **mode**, to explore file and folder

* **Elisp**: language for **mode** and settings of Emacs

* **Frame**: It is not a part of a Emacs window but the whole window of Emacs, manage by the OS Window Manager which can multiple contains **Window**

* **Helm**: **Anything** mode fork, each list can be put in a **Helm** list with some filters and coloring features

* **Grep**: tool to match some string/**regex** in text

* **Kill**: Cut/Copy some text and put in a clipboard with ring memory (ex: you can **kill** (M-w copy) any text, after that **yank** it)

* **Minibuffer**: last line in Emacs **Frame** (kind of status bar) and can be editable to call a function, put parameter, for search, etc

* **Mode**: plug-in, extension, add-on, of Emacs to add functionalities (ex: new language, make coffee, etc)

* **nil**: empty, null, 0, nothing, false, etc (see **t**)

* **Rectangle**: column mode or rectangle

* **Regex**: regular expressions (http://en.wikipedia.org/wiki/Regular_expression)

* **Semantic**: source files parser to give more informations, browse easily in project, etc

* **Server**: service/daemon whatever the name of a kind of process run in background which can intercept each call of Emacs to have only one instance of Emacs

* **Snippet**: kind of shortcut to put formated block of code (ex: type "if(" and it is replaced by the following text:
```C
  if () {
    // and put the cursor here
  }
```

* **Speedbar**: another window outside of Emacs which can be used by a **mode**

* **t** : true, active, 1, something, etc (see **nil**)

* **Tag**: some word in a language which has mean (ex: a variable, a function, etc) (see etags, gnu/global, semantic)

* **Window**: It is not the whole window (point of view of windows manager) but each frame in Emacs (`C-x 2` or `C-x 3` to split, `C-x 0` to remove, etc) where each **buffer** can be displayed

* **Yank**: Paste some **killed** text in the ring memory (C-y last **kill**, M-y roll in the ring memory)

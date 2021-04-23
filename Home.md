## Getting Started

...

<br />

### Input Commands
###### Script and Menu Control
Commands for tweaking functionality of the script itself and its graphical display.
* `/config` toggles display of the configuration menu (enable/disable signposts, paragraph spacing etc).
* `/debug` toggles debugging mode which outputs modified context to a menu above the input field.
* `/enable` allows script to modify context (default).
* `/disable` disables context modification and hides the menus.
* `/show` makes the menus visible (default).
* `/hide` hides the menus.
* `/min` minimizes the menus.
* `/max` maximizes the menus.

###### Menu Navigation
Commands for moving through the graphical display menus.
* `!` exits any menu. If changes were made, a `y/n` prompt will appear to confirm saving of changes made.
* `>` and `<` moves the current selection forward (down) or back (up) the list of menu options.
* `>>` and `<<` moves the current selection to the next or previous menu page.
* `#0` will move the current selection to the label option, or first (top) of the list of menu options.
<br />Entering any number except 0 will move the current selection to the nth option in the list counting from the top.

###### Context Definition
Commands for creating and tweaking of context-related content, with examples. Each has a graphical menu to guide you through the process.
* `/e` or `/entry John` creates or loads the world info [entry](#entries) with the label "John".
* `/r` or `/rel John` opens the [relationship](#relationships) menu for "John".
* `/t` or `/title ex wife` creates or loads the [title](#titles) with the label "ex wife".
* `/f` or `/find Mary` searches and displays all [scenes](#scenes), [entries](#entries) and [titles](#titles) with the label "Mary".
* `/b` or `/ban John, Mary` prevents the entries "John" and "Mary" from being injected into context.
* `/b` or `/ban` with no entries specified will clear all previous bans.
* `/k` or `/kill John` updates [entry](#entries) "John" and sets their status to dead.
* `/revive Mary` updates [entry](#entries) "Mary" and sets their status to alive.

###### Scene and Perspective
Commands for loading different scenes and switching control over the player character, with examples.
* `/y` or `/you John` switches the user POV and control to the character "John" (only use with 2nd person perspective).
* `/s` or `/scene Chapter 1` opens the [scene](#scenes) creation/editing menu for the scene with the label "Chapter 1".
* `/l` or `/load Chapter 1` loads the [scene](#scenes) and executes any text to prompt as per configuration in the scene menu.
* `/n` or `/notes` will display all currently active [custom notes](#custom-notes) (see next).
* `+💭#500: You think this will be an easy victory` creates/updates a [custom note](#custom-notes) labeled `💭` and injected before 500 characters into the context.

###### Advanced Usage
Commands tailored towards power users, with examples.
* `/flush` will clear state.displayStats in the rare case that it bugs out.
* `@`, `#`, `$`, `%`, or `^` are [quick entry creation](#quick-entry-access) symbols that correspond with each entry type. Left to right, they are `Character`, `Location`, `Thing`, `Faction`, and `Other`.
  * `#Hogwarts: is a school for wizards: is a large castle: is a place of great mystery` creates the location entry with the label "Hogwarts" and fills in each of the entry's fields with the corresponding information, separated by `:`s.
  * `#Hogwarts+2:  with tall gothic spires` appends the included information to the second field of the entry labeled "Hogwarts" such that it now reads `is a large castle with tall gothic spires`.
  * `@convert!: John Smith, Jane Smith, Mary` will add all vanilla WIs with the keys "John Smith", "Jane Smith", and "Mary" as SC2 character entries.

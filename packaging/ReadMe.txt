Jumpstart @VERSION@ (@TARGET@)

A keyboard launcher for AROS. Press the hotkey, type a few letters of a
program's name, press Return.

Home page: https://tomaszstaniak.github.io/aros-launcher/


Starting it

Double-click Jumpstart. Nothing appears: it waits in the background for its
hotkey. The first time it is started from its icon it also sets itself up
to start with the system (a start icon in SYS:WBStartup); this can be
switched off in its settings.

Starting Jumpstart again while it runs shows its panel.


Using it

  Ctrl+Alt+Space   show or hide the panel
  type             find programs; letters may be scattered ("wc" finds
                   WordCraft), case and accents do not matter
  Up, Down         choose a result (Page Up, Page Down move by eight)
  Return           start the chosen program
  Tab              other actions for the chosen result (show in drawer,
                   copy path, open a Shell there, ...); Esc goes back
  Esc              clear what was typed; Esc again closes the panel
  click            choose a result; double-click starts it; a click
                   outside the panel closes it

In the typed text: Left, Right, Home, End move; with Shift they select;
with Ctrl or Alt they move by words. Backspace and Delete remove a
character, with Ctrl or Alt a word. Amiga or Ctrl with A, C, X, V select
all, copy, cut and paste; with Z undo, with Y redo.

Programs you start often move up the list.


Calculator

Type a calculation and the answer is the first result; Return copies it
to the clipboard.

  2+2    (3+4)^2    10/4    7%3    2,5*2    0x1f+1
  sqrt(2)   sin(pi/2)   ln(e)   log(100)   abs(-3)   round(2.5)

It also answers questions in words:

  10 km to mi     72 f in c     5 ft     2.5 kg lb     100 mb to gb
  15% of 200      200 + 15%     20% off 80
  12pm in london  15:30 warsaw to new york   now in tokyo   tokyo time

Times use the time zone set in the system's locale settings.

Currencies:   100 usd to pln     50 eur     20 gbp in chf

The same widget comes with Dockbar 0.7.0, where it shows the rates as a
tile and a card.

Rates are the European Central Bank's daily reference rates. The Currency
widget in the Widgets drawer fetches them over HTTPS at most twice a day
(the network has to be running) and keeps the last ones for when there is
no network; the date of the rates is shown under the answer. Nothing about
you or your query is sent: only that public file is asked for.


Open windows

Windows that are open are found by their title, beside programs; Return
brings the window to the front.


Shell commands

Start the line with ">" to run it as a Shell command in a console of its
own:   > list sys:


Packages

If apkg is installed (C:apkg or the arospkg package), packages of its
catalogue that are not installed yet are found by name or by a word of
their description. Return asks once,
a second Return installs the package in a console window.


System

"Restart Computer" and "Shut Down Computer" ask for a second Return.


Weather

  weather warsaw      pogoda krakow

Press Return to look the city up; the answer shows the temperature, the
sky and today's low and high. It uses the Weather widget that comes with
Dockbar (found when Dockbar runs, or where apkg installs Dockbar); without
it the launcher says so. Weather data by Open-Meteo (CC BY 4.0). The city
you type is sent to that service, nothing else.


Files

Files and drawers of folders you choose are found by name, from three
letters on, in a Files section; several words narrow the search ("report
2026"). Return opens the file as a double click would; Tab offers Show in
Drawer, Copy Path and Open Shell Here. No folder is searched until you add
one in the settings (Files tab); there you can also leave folders out, and
names by pattern (for example #?.bak). The index is built in the background
and kept between starts; "Rescan Programs and Files" builds it again. The
row of that command says how many programs and files are known, how long
the last refresh took and when it was. A folder that cannot be reached (its disk is
not there) keeps the files known from the last walk.


ARexx

The launcher has the port JUMPSTART with the commands SHOW [text], HIDE,
TOGGLE, RESCAN, VERSION, QUIT and HELP. From a script:

  address JUMPSTART 'SHOW calc'

It can also send a command to another program: type "rx", a space, and
choose one of the public ports listed (not every port understands ARexx),
then the command:

  rx JUMPSTART VERSION

Return sends it; the answer appears under the row.


Colours

Settings, Look, "Colours": the name of a theme from the Themes drawer
beside the program (nord, dracula, gruvbox-dark, one-dark, tokyo-night,
rose-pine, catppuccin-mocha, catppuccin-latte, solarized-dark,
solarized-light, magicwb, amigaos31, high-contrast, dark, light), or a
theme file of your own. Empty means the launcher's own colours. The
themes are the Limpet terminal's; with Limpet installed, the themes in
its own drawer are found by name too.

"Theme" (Dark or Light) picks the variant. A theme has one of them; the
other is made from it, with the same hues.


Clipboard history

  clip            what was on the clipboard, texts and pictures, newest first
  clip invoice    only those with these letters

A picture (an IFF ILBM, as paint and screenshot programs put it on the
clipboard) is listed with a small copy of itself and its size in pixels;
"clip picture" lists the pictures. Return puts exactly the same picture
back, for pasting into another program.

The letters are looked for in the whole text, not only in its first line;
a text found by a later line shows that line.

Return puts the chosen text back on the clipboard; paste it where you
need it. Tab offers "Delete Entry", "Delete All Entries" and "Pause
History". While the history is paused nothing that is copied is kept;
"Pause or Resume Clipboard History" switches it from anywhere. The history
holds the last 50 entries from the moment the launcher started: texts up
to 64 KB each, pictures up to 32 MB each, 64 MB altogether. When that is
full the oldest entries go. It is kept in memory only: nothing is written to a disk, and it
is gone when the launcher quits or the computer restarts.


Pinned

Select a program, a file or a drawer, press Tab and choose "Pin". Pinned
things are listed when the panel opens with nothing typed, programs first.
"Unpin" in the same place takes one off the list.


Aliases and hotkeys

Select a program or one of the launcher's commands, press Tab and choose
"Set Alias..." or "Set Hotkey...".

  An alias is a short word. Typed whole, it puts that program first
  ("wc" for WordCraft).
  A hotkey starts the program from anywhere, without the panel. Type it
  the way commodities write keys: ctrl alt w, lalt f5, ramiga t.

Return keeps what you typed; Return with nothing typed removes it. The
row of a program shows its alias and hotkey. "Aliases and Hotkeys" lists
them all; Return on one changes or removes it. A command that asks
before it acts (Restart, Shut Down) opens the panel instead of acting.


Settings

Type "settings" and press Return on "Jumpstart Settings". Tabs: Programs
(folders searched for programs), Files (folders indexed for files, and
what is left out), Look (dark or light theme, compact rows, frosted
glass), General (start with the system) and About. "About Jumpstart" opens
the same window on its last tab. "Quit Jumpstart" and "Restart Computer"
are found the same way.

Programs are files with a tool icon, and scripts with an icon of their own
(a project icon started through IconX), in the chosen folders and in the
drawers directly inside them. To begin with these are SYS:Tools,
SYS:Utilities, SYS:System, SYS:Prefs and SYS:Packages (where apkg
installs).

The hotkey is the CX_POPKEY ToolType of the Jumpstart icon.


Removing it

Before you delete the drawer or remove the package, switch off "Start with
the system" in the settings (General), or delete Jumpstart.info from
SYS:WBStartup yourself. Settings, aliases and use counts are in
ENVARC:Jumpstart.


Problems and wishes

https://github.com/tomaszstaniak/aros-launcher/issues

Please say which system you ran it on (distribution or nightly date, and
the graphics driver). A screenshot helps when something looks wrong.


Licences

Jumpstart is MIT-licensed (LICENSE).

The Currency provider contains curl and OpenSSL (and, on some systems,
Brotli, zlib and Zstandard); their licence texts are in
Widgets/org.aros.currency/licenses. The certificate store in certs is
Mozilla's (MPL 2.0).

The icon of the Jumpstart drawer is the drawer of Gorilla, the default icon
set of AROS (images/IconSets/Gorilla in
https://github.com/aros-development-team/AROS), with a small mark added.
That picture alone is under the GNU General Public License 2.0, in
Gorilla-drawer-GPL-2.0.txt; both layers are in the source repository.


Requirements

@REQUIRES@
TrueType fonts in FONTS:TrueType (DejaVu Sans, as installed with the
system).

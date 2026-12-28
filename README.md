# mlvwmrc
by Morgan Aldridge <morgant@makkintosshu.com>

## OVERVIEW

**mlvwmrc** is a set of configuration files for Takashi HASEGAWA's [Macintosh-
like Virtual Window Manager (MLVWM)](https://github.com/morgant/mlvwm) with
the following goals:

* More accurate emulation of [System 7](https://en.wikipedia.org/wiki/System_7)
    and [MacOS 8](https://en.wikipedia.org/wiki/Mac_OS_8)/9/"Classic" user
    interfaces
* More complete configuration out-of-the-box
* Well structured configuration files
* Minimal scripting & utilities toward the aforementioned goals

Unfortunately, MLVWM only includes very rudimentary rc ([run
command](https://en.wikipedia.org/wiki/Run_commands)) file examples, thus
requiring the user to create their own configurations. Worse, since it doesn't
automatically generate per-application menu bar, menu, and menu item
configurations, the user must take on this _extremely tedious_ process
themselves. As it is only a hobbyist research project window manager, no
appropriate structure for the rc files (esp. for individual applications),
icons (i.e. pixmaps), themes, etc., is provided, making it hard to share and
integrate configurations amongst the user base.

Last, but not least, I wanted to reduce the amount of re-configuration needed
every time I configure MLVWM on my personal workstations, not to mention for
testing and development. _Itch, consider yourself scratched._

## PREREQUISITES

### Build

To build and install the **mlvwmrc** configuration files and related helper
utilities, you will need the following:

* `curl`
* ImageMagick
* `make`
* `rsync`
* `unzip`

**NOTE:** _The `make build` target does require an Internet connection to
download pixmap and pattern files from various sources for licensing reasons._

### Run

Post-installation, you will need the following to fully utilize the
configuration files and utilities:

* `mlvwm` (obviously!)
* `xdotool` (for `mlsdlapp` and `mlvwm-restart`)
* `gxmessage`
* [`maim`](https://github.com/naelstrof/maim) & [`slop`](https://github.com/naelstrof/slop) (for `mlvwm-screenshot`)

## USAGE

Run `make && make install` to install `.mlvwm/`, `.mlvwmrc`, and `bin/mlvwm-*`
in your home directory, including downloading and converting appropriate icons
and desktop patterns.

## TESTING

It is **highly suggested** that you test your `mlvwm` configuration prior to
attempting to use it as your default window manager, for the first time _or_
after making _any_ changes!

The easiest way to do this is using `Xephyr`. I do the following:

```
Xephyr :32 -screen 1024x768 &
DISPLAY=:32 mlvwm -debug
```

The above will run `mlvwm` in a window, so you can test within your existing
environment and easily troubleshoot or kill it if something goes wrong.

## SUGGESTED ADDITIONAL CONFIGURATION

### X Resources

Some X resources are included for specific applications. For example, there
are analog `oclock` & `xclock` resources inspired by the 1995 Apple
wristwatch face, plus [XMenu](https://github.com/phillbush/xmenu) resources
for System 6/7 or Mac OS 8/9 (a.k.a. 'Platinum') menus.

You can test them until your next logout/login cycle by running:

```
xrdb -merge ~/.mlvwm/.Xdefaults
```

If you like what you see, they can be automatically included by adding the
following to your own `~/.Xdefaults` file:

```
! MLVWM application styles
#import ".mlvwm/.Xdefaults"
```

You will also want to confirm that your `~/.Xdefaults` is being loaded/merged
in your `~/.xinit` (or `~/.xsession`, on some platforms) file. If it is not,
add the following before `mlvwm` is launched:

```
xrdb -merge $HOME/.Xdefaults
```

#### XMenu

As mentioned, there are [XMenu](https://github.com/phillbush/xmenu) resources
for menu styles. A few related projects use XMenu for Menu Extras and such, so
it's convenient to apply them globally. There are two files:

* `.mlvwm/Xresources/xmenu-mono` for System 6/7 style menus
* `.mlvwm/Xresources/xmenu-platinum` for Mac OS 8/9 (a.k.a. 'Platinum') style
    menus

You will need to uncomment the appropiate `#include` line in your
`~/.mlvwm/.Xdefaults` file for the MLVWM theme you're using.

### Disable High DPI

Unfortunately, MLVWM does not support High DPI (a.k.a. HiDPI) resolution
scaling, only a traditional 1:1 pixel scaling factor. It's suggested to add
the following to your `~/.xinitrx` or `~/.xsession` to disable High DPI in
GTK, Qt, and SDL X11 applications:

```
# Disable High DPI for GTK/Qt/SDL X11 applications
export GDK_SCALE=1                      # GTK
export QT_AUTO_SCREEN_SCALE_FACTOR=0    # Qt < 5.14
export QT_SCALE_FACTOR=1
export QT_ENABLE_HIGHDPI_SCALING=0      # Qt >= 5.14
export SDL_VIDEO_HIGHDPI_DISABLED=1     # SDL2
export SDL_VIDEO_X11_SCALING_FACTOR=1.0 # SDL3 >= 3.2.0 
```

For further details on High DPI in X11 applications, see:

* [GTK 4: Using GTK with X11 (X11-specific environment variables)](https://docs.gtk.org/gtk4/x11.html#x11-specific-environment-variables)
* [Qt 6.9: Graphics > High DPI (Environment Variable Reference)](https://doc.qt.io/qt-6/highdpi.html#environment-variable-reference)
* [Qt 5.15: High DPI Displays (High DPI Support in Qt)](https://qthub.com/static/doc/qt5/qtdoc/highdpi.html#high-dpi-support-in-qt)
* [SDL2: FAQ - Using SDL (What environment variables are used by SDL?)](https://wiki.libsdl.org/SDL2/FAQUsingSDL#what_environment_variables_are_used_by_sdl)
* [SDL2 `SDL_hints.h`](https://github.com/libsdl-org/SDL/blob/SDL2/include/SDL_hints.h)
    (see `SDL_HINT_VIDEO_HIGHDPI_DISABLED`)
* [SDL3: FAQ - Using SDL3 (What environment variables are used by SDL?)](https://wiki.libsdl.org/SDL3/FAQUsingSDL)
* [SDL3: Environment Variables](https://wiki.libsdl.org/SDL3/EnvironmentVariables)
    * [`SDL_HINT_VIDEO_X11_SCALING_FACTOR`](https://wiki.libsdl.org/SDL3/SDL_HINT_VIDEO_X11_SCALING_FACTOR)
* [SDL3 `SDL_hints.h`](https://github.com/libsdl-org/SDL/blob/main/include/SDL3/SDL_hints.h)
    (see `SDL_HINT_VIDEO_X11_SCALING_FACTOR`)

### GTK+ 3

There are several default settings which can be changed to make GTK
applications function more like they did under Mac OS. They can be applied to
your `~/.config/gtk-3.0/settings.ini`, but _please_ **back it up first!**

Additional settings can be found in the [Gtk.Settings](https://docs.gtk.org/gtk3/class.Settings.html)
documentation. Unfortunately, many depricated settings no longer have any
effect in GTK 3.x and are listed as "This setting is ignored."

**NOTE:** _Changes to `settings.ini` are only loaded into individual
applications when they are launched, so you should quit and restart any GTK
applications running when updates were saved._

#### Disable Client-Side Decorations (CSD)

Some of the included configurations are for GTK+ 3 applications which use
[client-side decorations (CSD)](https://en.wikipedia.org/wiki/Client-side_decoration),
resulting in window controls being included in the "header bar". These window
controls already exist in the `mlvwm` window title bars, so are redundant,
look out of place, and take up valuable screen real estate.

To disable client-side decorations, set `gtk-decoration-layout` to a blank
string (or [customize](https://docs.gtk.org/gtk3/property.Settings.gtk-decoration-layout.html)
as you see fit), for example:

```
\[Settings\]
gtk-decoration-layout = ""
```

#### Always Show Scroll Bars

By default, GTK 3 applications hide scroll bars unless there is active cursor
or scroll gesture activity in the window. You can force all GTK applications
to _always_ show their scroll bars by setting [`gtk-overlay-scrolling`](https://docs.gtk.org/gtk3/property.Settings.gtk-overlay-scrolling.html)
to `false`, for example:

```
\[Settings\]
gtk-overlay-scrolling = false
```

#### Change Scroll Bar & Slider Behavior

By default, scroll bars and sliders in GTK 3 applications will, when clicked
on, move the scroll/slider handle _to the point clicked_ instead of moving the
handle by an amount _toward the point clicked_ (equivalent to clicking on the
arrow buttons in the scroll bar). You can reverse this behavior by setting
[`gtk-primary-button-warps-slider`](https://docs.gtk.org/gtk3/property.Settings.gtk-primary-button-warps-slider.html)
to `false`, for example:

```
\[Settings\]
gtk-primary-button-warps-slider = false
```

### SDL

#### Launch SDL Applications with `mlsdlapp`

Since SDL sets the X window class for **all SDL applications** to `SDL_App`,
it can be difficult to create application styles which apply consistently to
different applications which were developed using SDL. For this reason, an
`mlsdlapp` script is provided which will launch a given SDL application,
applying a custom X window class name to all windows created by that
application instance.

Some SDL applications must be launced via `mlsdlapp` using a specific class
name parameter for the correct application styles to be applied. The specific
X window class name can be determined by reviewing the application's styles
configuration file in `.mlvwm/apps/`, for example:

* Lagrange: `mlsdlapp Lagrange lagrange [...]`
* Mednafen: `mlsdlapp Mednafen mednafen [...]`
* ScummVM: `mlsdlapp ScummVM scummvm [...]`
f
#### Don't Use Full Screen Mode in SDL Applications

Full screen windows, especially those for SDL applications (primarily games,
but not exclusively) are not currently supported by MLVWM. So, you should
configure your applications to always use windowed mode.

Unfortunately, many (most?) games launch in full screen mode, so check for
command line options which launch in windowed mode. Implementation varies from
game to game.

#### Work Around 'BadMatch' Errors for 'X_SetInputFocus' Requests

Are you experiencing intermittent and/or frequent X `BadMatch (invalid
parameter attributes)` errors for requests with `X_SetInputFocus` when running
SDL applications (especially games), such as the following?

```
X Error of failed request:  BadMatch (invalid parameter attributes)
  Major opcode of failed request:  42 (X_SetInputFocus)
  Serial number of failed request:  2374
  Current serial number in output stream:  2375
```

If so, this can be worked around by setting the `SDL_X11_FORCE_OVERRIDE_REDIRECT`
environment variable. This environment variable is described in
[`include/SDL_hints.h`](https://github.com/libsdl-org/SDL/blob/SDL2/include/SDL_hints.h)
thusly:

```
/**
 * Mark X11 windows as override-redirect.
 *
 * If set, this _might_ increase framerate at the expense of the desktop not
 * working as expected. Override-redirect windows aren't noticed by the window
 * manager at all.
 *
 * You should probably only use this for fullscreen windows, and you probably
 * shouldn't even use it for that. But it's here if you want to try!
 */
#define SDL_HINT_X11_FORCE_OVERRIDE_REDIRECT "SDL_X11_FORCE_OVERRIDE_REDIRECT"
```

As described, this will cause the SDL application's window(s) to _not be
handled by `mlvwm` at all_!

With that in mind, the suggested use with `mlvwm` and/or `mlvwmrc` is as
follows, highest priority to lowest:

1. Avoid using this workaround if at all possible!
2. Try launching the application from a terminal, first executing
    `export SDL_X11_FORCE_OVERRIDE_REDIRECT=1` and then the application itself
3. Write a wrapper script for the application which automatically sets the
    `SDL_X11_FORCE_OVERRIDE_REDIRECT=1` environment variable (see Step 2)
4. If the problem occurs frequently for _all SDL-based applications_, set the
    `SDL_X11_FORCE_OVERRIDE_REDIRECT=1` environment variable in your
    `~/.xinit` (or `~/.xsession`, if appropriate)

If you find you need to globally set `SDL_X11_FORCE_OVERRIDE_REDIRECT`, you
may want to also set `SDL_GRAB_KEYBOARD`. In that case, you'd want to add the
following to your `~/.xinit` or `~/.xsession`:

```
# Workaround for SDL2 X11 BadMatch/X_SetInputFocus errors
export SDL_X11_FORCE_OVERRIDE_REDIRECT=1
export SDL_GRAB_KEYBOARD=1
```

**NOTE**: _The above will prevent MLVWM global keyboard shortcuts from
functioning, so you'll likely be unable to switch applications and such._

##### Further Reading

* [SDL2 FAQ: Using SDL](https://wiki.libsdl.org/SDL2/FAQUsingSDL), especially:
    * [What environment variables are used by SDL?](https://wiki.libsdl.org/SDL2/FAQUsingSDL#what_environment_variables_are_used_by_sdl)
* [SDL3 FAQ: Using SDL3](https://wiki.libsdl.org/SDL3/FAQUsingSDL),
    especially:
    * [SDL3 Environment Variables](https://wiki.libsdl.org/SDL3/EnvironmentVariables)

### iDesk

Companion [iDesk](https://idesk.sourceforge.net/) configuration files are
available via the [mlvwmrc-ideskrc](https://github.com/morgant/mlvwmrc-ideskrc)
project.

## APPLICATIONS

Configurations for the following X11 applications are included:

* [0ad](https://play0ad.com/)
* [ARandR](https://christian.amsuess.com/tools/arandr/)
* [Audacity](https://www.audacityteam.org/)
* [Basilisk II](http://basilisk.cebix.net/)
* [Chromium](https://www.chromium.org/)
* [Claws Mail](https://claws-mail.org/)
* [Clementine](https://www.clementine-player.org/)
* [cool-retro-term](https://github.com/Swordfish90/cool-retro-term)
* [Firefox](https://www.getfirefox.com/)
* [Geeqie](https://www.geeqie.org/)
* [GKrellM](https://gkrellm.srcbox.net/)
* [Godot](https://godotengine.org/)
* [Gxmessage](https://trmusson.dreamhosters.com/programs.html#gxmessage)
* [HandBrake](https://handbrake.fr/)
* [HomeBank](https://www.gethomebank.org/en/)
* [KeePassXC](https://keepassxc.org/)
* [Kid3](https://kid3.kde.org/)
* [Krita](https://krita.org/)
* [Lagrange](https://gmi.skyjake.fi/lagrange/) (requires `mlsdlapp` wrapper)
* [Leafpad](https://github.com/tarot231/leafpad)
* [Links](http://links.twibright.com/)
* [LMMS](https://lmms.io/)
* [Mednafen](https://mednafen.github.io/) (requires `mlsdlapp` wrapper)
* [Meld](http://meldmerge.org/)
* [mpv](https://mpv.io/)
* [NetSurf](https://www.netsurf-browser.org/)
* oclock
* [PCManFM](https://en.wikipedia.org/wiki/PCMan_File_Manager)
* [QEMU](https://www.qemu.org/)
* [RetroArch](https://www.retroarch.com/)
* [Remmina](https://remmina.org/)
* [ScummVM](https://www.scummvm.org/) (requires `mlsdlapp` wrapper)
* [Simsu](https://gottcode.org/simsu/)
* [SMPlayer](https://www.smplayer.info/)
* [SolveSpace](https://solvespace.com/)
* [Vimb](https://fanglingsu.github.io/vimb/)
* [VLC](https://www.videolan.org/vlc/)
* [VYM (View Your Mind)](https://www.insilmaril.de/vym/)
* [Xarchiver](https://github.com/ib/xarchiver)
* Xcalc
* Xclock
* [Xephyr](https://www.freedesktop.org/wiki/Software/Xephyr/)
* Xload
* Xmag
* Xmessage
* [Xosview2](http://xosview.sourceforge.net/)
* [XpdfReader](https://www.xpdfreader.com/)
* Xterm
* [Xwf](https://github.com/morgant/xwf)
* [Zeal](https://zealdocs.org/)
* [Zutty](https://github.com/tomszilagyi/zutty)

## MENU EXTRAS

MLVWM supports 'swallowing' X11 application windows into the menu bar, much
like "Menu Extras" in macOS (née OS X; née Mac OS X). It is suggested to keep
these windows to a 16x16 icon size, but larger horizontal widths can work.

### INCLUDED

Configurations for the following X11 applications are included for use
'swallowed' into the menu bar:

* [Gromit-MPX](https://github.com/bk138/gromit-mpx)
* [mlclock](https://github.com/morgant/mlclock)
* oclock
* X11
* Xclock
* Xload
* [Xmem](https://git.sdf.org/bch/xmem)

### THIRD PARTY

Configurations for additional, optional, applications and utilities to be
'swallowed' into the menu bar are available from the following separate
projects:

* [ffssb2mlvwmrc](https://github.com/morgant/ffssb2mlvwmrc)
* [Xosview2 mini graphs](https://github.com/morgant/mlvwmrc-xosview2)
* [x11vnc Menu Extra](https://github.com/morgant/mlvwmrc-x11vnc)
* [xpomodmenu](https://github.com/morgant/xpomodmenu)
    ([xpomod](https://github.com/phillbush/xpomod) Pomodoro Menu Extra)
* [OpenBSD](https://www.openbsd.org/)-specific:
    * [APM (Advanced Power Management)](https://github.com/morgant/mlvwmrc-openbsd-apm)
    * [xsndiomenu](https://github.com/morgant/xsndiomenu)

### SYSTEM TRAY

MLVWM doesn't natively support the [System Tray Protocol](https://www.freedesktop.org/wiki/Specifications/systemtray-spec/),
but standalone X11 system tray applications such as the following _can_ be
swallowed into the menu bar. Unfortunately, we don't currently include
configurations for these, so you'll have configure them yourself:

* [stalonetray](https://kolbusa.github.io/stalonetray/)
* [trayer](https://github.com/sargon/trayer-srg)

**IMPORTANT:** _MLVWM currently has some [overdraw rendering issues when X11
applications which resize themselves are swallowed into the menu
bar](https://github.com/morgant/mlvwm/issues/36), so you'll want to configure
a fixed-size system tray._

## MLVWM-SPECIFIC UTILITY SCRIPTS

A few `mlvwm`-specific scripts are included and installed in `~/bin/`. You
should ensure that this directory is in your user's `PATH` environment
variable.

### mlsdlapp

`mlsdlapp` is a wrapper script for launching an SDL application, applying
a custom X window class name property to all windows created by the
application's instance. This works around a limitation in the SDL
implementation, ensuring propper styles can be applied to individual SDL
applications instead of applying generic styles to all SDL applications.

`mlsdlapp` must be executed with a minimum of two parameters:

1. The custom window class name to apply to child X windows of the
    application instance
2. The command and any options/parameters to launch the SDL application

For example, one can launch the ScummVM classic adventure game engine
as follows and the appropriate application styles will be applied (in this
case, as defined in `.mlvwm/apps/scummvm`):

```
mlsdlapp ScummVM scummvm
```

ScummVM is a prime example because the main window provides a UI for selecting
and launching individual games. Upon launching a game (e.g. "Myst" or "Indiana
Jones and the Fate of Atlantis"), the main window is closed and a new window
is created with the title set to that of the now-running game. Since
`mlsdlapp` continuously watches for new child windows and sets the X window
class name on all SDL windows created by ScummVM, even the new game window
will retain the correct ScummVM icon, menus, and other styling.

### mlvwm-message

`mlvwm-message` is a wrapper around `gxmessage` and `xmessage` (both of which
accept the same options), so that other `mlvwm`-specific scripts can use the
former, if available, or fall back to the latter.

Usage:

```
mlvwm-message [ -buttons label1[:value1],label2[:value2], ... ] [ options ] message ...
```

Example:

```
mlvwm-message -title "Yo" -buttons "Goodbye:1,Hello:2" -default "Hello" "Hello, world!"
```

### mlvwm-alert

`mlvwm-alert` is a wrapper around `mlvwm-message` which displays an alert-
style dialog with the provided title, message, and with a single "OK" button
to dismiss it.

Usage:

```
mlvwm-alert title message
```

Example:

```
mlvwm-alert "WARNING!" "This message will self destruct..."
```

### mlvwm-confirm

`mlvwm-confirm` is a wrapper around `mlvwm-message` which displays a
confirmation-style dialog with the provided title, message, and with two
buttons to dismiss it: "OK" to confirm (exit status `0`) and "Cancel" to deny
(exit status `1`).

Usage:

```
mlvwm-confirm title message
```

Example:

```
mlvwm-confirm "Shut Down" "Are you sure you want to shut down your computer now?"
```

### mlvwm-powerdown

`mlvwm-powerdown` is a wrapper around OS-specific commands to suspend/sleep,
reboot/restart, or shut/power down the computer. It accepts a single option,
either `-s` for suspend/sleep, `-r` for reboot/restart, or `-p` for power/shut
down. For the `-r` & `-p` options, it utilizes `mlvwm-confirm` to prompt for
confirmation before restarting or shutting down the computer.

This is primarily used to implement "Sleep", "Restart", and "Shutdown" menu
items in the default "Special" menu.

Usage:

```
mlvwm-powerdown [ -s | -r | -p ]
```

Example:

```
mlvwm-powerdown -p
```

### mlvwm-restart

`mlvwm-restart`, unlike `mlvwm-powerdown`, is unrelated to the power state of
the computer and is instead used to relaunch `mlvwm`, reloading
configurations. It requires `xdotool` to trigger a special keyboard shortcut
which is specified in the default configuration.

Usage:

```
mlvwm-restart
```

### mlvwm-screenshot

`mlvwm-screenshot` is a wrapper around `maim` which saves a date & time-
stamped PNG screenshot of the screen in the user's `~/Pictures/` directory.
Optionally, by specifying the `-s` option, it will allow the user to select an
area of the screen to be captured instead of the entire screen.

This is primarily used to implement the screenshots via keyboard shortcuts in
the default configuration.

Usage:

```
mlvwm-screenshot [ -s ]
```

Example:

```
mlvwm-screenshot -s
```

## DATA STRUCTURE

MLVWM loads its configuration from `~/.mlvwmrc`, but to break configuration up
into more logical and manageable chunks within a `~/.mlvwm/` directory. That
directory contains its own `.mlvwmrc` file which `~/.mlvwmrc` gets symlinked
to, and it takes advantage of the `Read` command (see
[mlvwm/CONFIGURATION](https://github.com/morgant/mlvwm/blob/master/CONFIGURATION))
to import the remaining configuration files.

The current structure is:

```
~/
  .mlvwmrc -> .mlvwm/.mlvwmrc
  .mlvwm/
    .mlvwmrc
    .initrc
    .restartrc
    .Xdefaults
    MenuBar
    VirtualDesktops
    theme/
      System7
      MacOS8
      MacOS9
    MenuExtras/
      xload
      …
    apps/
      .AppManifest
      Xterm
      Xcalc
      …
    pixmap/
      *.xpm
    Xresources/
      xclock
      …
  bin/
    mlsdlapp
    mlvwm-alert
    mlvwm-confirm
    mlvwm-message
    mlvwm-powerdown
    mlvwm-restart
    mlvwm-screenshot
```

### .mlvwmrc

The main `rc` file. It contains some important configuration settings and
commands, especially `IconPath`, but primarily loads other `rc` and
configuration files. The active theme can be changed by editing the
`Read .mlvwm/theme/System7` line to one of the other theme files.

### .initrc

Contains an `InitFunction` block which can be modified to run commands upon
initialization of MLVWM.

### .restartrc

Contains a `RestartFunction` block which can be modified to run commands upon
init or reload of MLVWM.

### .Xdefaults

Contains default X(7) resources, mostly `#include` lines which import
individual application-specific X resources configurations found in
`.mlvwm/Xresources/`. It simplifies the inclusion of all mlvwmrc X resources
at once as the user can edit their own `~/.Xdefaults` to append the following
line:

```
#import ".mlvwm/.Xdefaults"
```

Alternatively, once can manually merge them with their own configuration by
running the following:

```
xrdb -merge "$HOME/.mlvwm/.Xdefaults"
```

### VirtualDesktops

Contains configuration settings for virtual desktops, including the number of
virtual desktops (default is `1`.)

### MenuBar

Contains the default menu bar configuration, including loading Menu Extras. If
you want to enable/disable specific MenuExtras, this is currently the place
to do it.

**Important**: _The Apple menu is actually defined in the theme files as some
theme-specific settings need to be applied during creation, including icons.
For this reason, the theme files **must** be loaded _before_ the default menu
bar in `.mlvwmrc`.

### .AppManifest

Includes a `Read` command for each application-specific file in the `apps`
directory. This is primarily to limit the complexity of the main `.mlvwmrc`
file.

### CONTRIBUTING

I very much welcome requests, feedback, and improvements. Please see
[CONTRIBUTING](CONTRIBUTING.md) for details as to how to contribute, as well
as the style guide for mlvwmrc configuration files.

## SPECIAL THANKS

Many thanks to Takashi Hasegawa for creating [MLVWM](http://www2u.biglobe.ne.jp/~y-miyata/mlvwm.html)
and Steffen Beyer for providing [Apple/Mac icons in .xpm
format](http://web.archive.org/web/20191118161417/http://sb.fluomedia.org/macintosh/).

## LICENSE

_TBD_

Some icons included in this repository fall under the licenses and/or
copyrights of their respective projects, companies, organizations, or
individuals, including:

* The Apple logo, Finder, Balloon Help, and pencil icons are copyright Apple,
    Inc. (née Apple Computer, Inc.) and are included for private, non-
    commercial use only
* The [Xosview icon](https://www.iconfinder.com/icons/9548/xosview_icon) by
    Oxygen Team is licensed under [Creative Commons Attribution-NonCommercial-
    NoDerivs 2.5 Generic License](https://creativecommons.org/licenses/by-nc-nd/2.5/)

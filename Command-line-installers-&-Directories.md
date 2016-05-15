## Command-line installers & Directories

### Command-line installers
On Windows, devstrap uses [Scoop](http://www.scoop.sh) as command-line installer.

On Linux, devstrap uses [Linuxbrew](http://brew.sh/linuxbrew/) as command-line installer, plus distribution dependant installer (APT, RPM...).

On OSX, devstrap uses [Homebrew](http://brew.sh/) as command-line installer.

### Profile setup
In order to setup your profile to use devstrap, launch following command.
``` shell
$ ra profile [<value>]
```
If value is given, it will overload default value of ``DEVSTRAP_NAME`` environment variable.
If not, default value ``devstrap`` will be used.

As a result of the profile setup, following update will be done.

On Windows, devstrap updates profile file.
``` powershell
try { `$null = ra init } catch { }
```

On Linux and OSX, devstrap updates following files
* ``$HOME/.bashrc``
``` bash
# <ra version="x.y.z">
[ -n "$PS1" ] && source ~/.bash_profile
# </ra>
```
* ``$HOME/.bash_profile``
``` bash
# <ra version="x.y.z">
export DEVSTRAP_NAME=devstrap
case "$(uname -s)" in
  "Darwin")
    source /usr/local/bin/ra init
  ;;
  "Linux")
    source $HOME/.linuxbrew/bin/ra init
  ;;
esac
# </ra>
```

### Installer directories and shims/links
On Windows, Scoop installs software into ``~\AppData\Local\scoop`` directory. Command line shims are installed into ``~\AppData\Local\scoop\shims`` directory.

On Linux, Linuxbrew installs softwares into ``~/.linuxbrew/Cellar`` directory. Command line links are installed into ``~/.linuxbrew/bin``.

On OSX, Homebrew installs softwares into ``/usr/local/Cellar`` directory. Command line links are installed into ``/usr/local/bin``.

### Devstrap directories
Devstrap creates following directories:
* ``~/.devstrap`` for profile settings
  * ``~/.devstrap/ra`` for Rapid Administration settings
    * ``~/.devstrap/ra/libexec`` for plugins of strapped software
    * ``~/.devstrap/ra/profile.d`` for profile scripts of strapped software
  * ``~/.devstrap/ssh`` for SSH settings
    * ``~/.devstrap/ssh/config.d`` for config part files
    * ``~/.devstrap/ssh/known_hosts.d`` for known_hosts part files
* ``~/devstrap`` for putting companion directories of strapped softwares

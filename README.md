# utnils

Miscellaneous utilities (currently one lol) for Linux that I made mostly for my own use but you're free to use them too if you want to.

These utilities come with no warranty, use them at your own risk.

### safe-replace

A Bash script that replaces one file with another and, if you don't disarm it in time, reverts the change. Requires systemd and must be run as root. It is useful for changing network-related configuration files (like firewall files) when your access to the machine is limited (for instance, only via SSH). It also allows you to specify a command to be run after replacing the file, both after the initial replacement and after the reverting one.

Includes a shebang. Make sure it is executable and run it with the `--help` flag to find out how to use it.

## Licence

These tools are licensed under the [GNU LGPL](/LICENSE).<br>
Author: [niliby](https://niliby.eu)

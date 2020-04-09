
 * [About](#about)
 * [Instructions](#instructions)

---


## About

[Add-ons](https://github.com/qtoggle/qtoggleserver/wiki/Add-ons) are Python packages that can be installed along with qToggleServer to extend its functionality.


## Instructions

Installing add-ons is just like installing any other Python package, using the `pip` command. You'll first need to log in remotely to your Raspberry Pi using [SSH](https://github.com/ccrisan/thingos/wiki/SSH). Use `admin` (or `root`) with your configured admin password as credentials.

Once logged in, you can install your desired packages by running:

    # pip install <package>

After installation completes, follow the add-on instructions to enable and configure it in [qtoggleserver.conf](#qtoggleserver.conf) and restart qToggleServer:

    # service qtoggleserver restart

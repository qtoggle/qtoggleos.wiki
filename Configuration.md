 * [qtoggleserver.conf](#qtoggleserver-conf)
 * [System Settings](#system-settings)
 * [Installing Add-ons](#installing-add-ons)
 * [OS Configuration](#os-configuration)

---


## qtoggleserver.conf

qToggleServer is configured via the [`qtoggleserver.conf`](https://github.com/qtoggle/qtoggleserver/wiki/qtoggleserver.conf) file that lives in `/data/etc`. At first boot it is copied from `/etc/qtoggleserver.conf` which is a system-provided default configuration.

To edit the configuration file you can:

 * log in remotely using [SSH](https://github.com/ccrisan/thingos/wiki/SSH) and use the `nano` editor:

        # nano /data/etc/qtoggleserver.conf

 * insert the SD card into your Windows or OSX laptop and provide your `qtoggleserver.conf` file on the boot partition
 * insert the SD card into your Linux laptop and edit the `/etc/qtoggleserver.conf` file on the data partition

See [Partitions](https://github.com/ccrisan/thingos/wiki/Partitions) for more details on the partitions layout.


## System Settings

There are a few system settings that can and should be adjusted via the web app. Just go to the *Settings* page in the app and you'll notice the following system settings:

#### Device Name

The device name plays an important role in a master-slave qToggle setup and also represents the *hostname* of your board on the network. Use simple names made of non-accented letters, numbers and dashes.

#### Administrator/Normal/View-only Password

Every qToggle device has the following roles:

 * administrator role - unlimited privileges, used for administrative purposes
 * normal role - daily, regular usage with no access to the Settings page
 * view-only role - can only view the state of your qToggle device

By default, all passwords are empty. It is important to set up strong passwords for at least the administrator and normal roles, since these roles can do damage to your home automation.

The administrator password is also used when logging in remotely using [SSH](https://github.com/ccrisan/thingos/wiki/SSH) with user `root` or its alias `admin`. This is yet another reason for setting a strong administrator password.

#### Timezone

Choose the correct timezone of your device, so that the local time is used when writing time-based automation rules.

#### Wi-Fi Configuration

Since you're already viewing the app *Settings* page, your qToggleOS device has network access, whether wired or wireless. Nevertheless, you can view or change your WiFi configuration using these fields. Device will reboot/reconnect soon after changes are applied. Be sure to enter data correctly so that you don't break the device's network access.

#### IP Configuration

Since you're already viewing the app *Settings* page, your qToggleOS device has a working IP configuration. You may want though to set up a manual IP configuration using these fields. Device will reboot/reconnect soon after changes are applied. Be sure to enter data correctly so that you don't break the device's network access.


## Installing Add-ons

[Add-ons](https://github.com/qtoggle/qtoggleserver/wiki/Add-ons) are Python packages that can be installed along with qToggleServer to extend its functionality.

Installing add-ons is just like installing any other Python package, using the `pip` command. You'll first need to log in remotely to your Raspberry Pi using [SSH](https://github.com/ccrisan/thingos/wiki/SSH). Use `admin` (or `root`) with your configured admin password as credentials.

Once logged in, you can install your desired packages by running:

    # pip install <package>

After installation completes, follow the add-on instructions to enable and configure it in [qtoggleserver.conf](#qtoggleserver.conf) and restart qToggleServer:

    # service qtoggleserver restart


## OS Configuration

qToggleOS is based on [thingOS](https://github.com/ccrisan/thingos) so you'll find a lot of operating system-related information by reading the [thingOS wiki](https://github.com/ccrisan/thingos/wiki).

Most of the configuration files are already provided by qToggleOS and come with default values that provide a reasonable out-of-the-box experience. There are however some optional features that you'll probably want to configure:

 * [[Dynamic DNS]]
 * [[HTTPS]]

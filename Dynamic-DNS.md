### What's Dynamic DNS?

In a nutshell, dynamic DNS allows you to access your device from the Internet even if your IP address changes from time to time.

A DNS domain name refers to (in this context) the dotted address that you type in your browser to access websites. A dynamic DNS service allocates you a unique (fully qualified) domain name for your IP address.

Unfortunately a DNS domain name is not enough for you to access the device that lives inside your local network from the Internet. You'll also need to make sure you have:
 * a *public* (aka routable) IP address, whether static or dynamic
 * a port forwarding rule set up on your router that forwards incoming traffic on port `80` (`443` if you use [[HTTPS]]) to your device
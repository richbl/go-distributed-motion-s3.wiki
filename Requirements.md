- In order to compile the **DMS<sup>3</sup>** project components, an operational Go environment is required (this release of **DMS<sup>3</sup>** was developed using Go 1.22.5)
- A Unix-like operating system installed on the server and smart device client (SDC) endpoints
- While **DMS<sup>3</sup>** was written and tested under Linux (Ubuntu 17.04+, and various Debian and Raspian/Raspberry Pi OS releases), there should be no reason why **DMS<sup>3</sup>** won't work under other Linux distributions
- A motion detection application, such as [Motion](https://motion-project.github.io/ "Motion"), correctly installed and configured with appropriate video devices configured on all smart device clients
- Specific Unix and Unix-like commands and tools used by **DMS<sup>3</sup>** components include:
    - [aplay](http://en.wikipedia.org/wiki/Aplay "aplay"): ALSA audio player (optional)
    - [bash](https://en.wikipedia.org/wiki/Bash_(Unix_shell) "bash"): a Unix shell and command language
    - [cat](https://en.wikipedia.org/wiki/Cat_(Unix) "cat"): a standard Unix utility that reads files/input and writes them to standard output
    - [env](https://en.wikipedia.org/wiki/Env "env"): Unix shell command to run a program in an altered environment
    - [grep](http://en.wikipedia.org/wiki/Grep "grep"): globally search a regular expression and print
    - [ip](https://linux.die.net/man/8/ip "ip"): displays or manipulate routing, devices, policy routing, and tunnels
    - [pgrep](http://en.wikipedia.org/wiki/Pgrep "pgrep"): globally search a regular expression and print
    - [ping](http://en.wikipedia.org/wiki/Ping_(networking_utility) "ping"): ICMP network packet echo/response tool
    - [pkill](https://en.wikipedia.org/wiki/Pkill "pkill"): globally search a regular expression and send signals to a process

### Discussion: Wifi MAC Randomization Techniques

At its core, **DMS<sup>3</sup>** sensing relies on the concept of a *user proxy*. In this context, *a user proxy is any device representing a user that can be sensed on a home network*. A smartphone is an excellent user proxy, assuming that a user's smartphone is active on the home network when the user is "at home," and drops from the network when the user leaves and is then "not at home." **DMS<sup>3</sup>** performs this sensing by searching the end user's network for MAC addresses registered during the configuration of the **DMS<sup>3</sup>Server** component (in the `dms3server.toml` file).

Historically, MAC addresses have always represented, 1-for-1, the underlying hardware. However, more recently, and as a broader privacy policy, some device vendors now provide users the option to have their device generate MAC addresses randomly for over-the-air communications. This feature can disrupt the sensing services used by the **DMS<sup>3</sup>Server** component.

As a result, it's important to review smartphone (or other user proxies) privacy policies and feature options and configure them accordingly. A typical resolution available on smartphones permits users to set static MAC addresses for specific networks.
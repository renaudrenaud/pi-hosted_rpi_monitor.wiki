The [pi-hosted project](https://github.com/novaspirit/pi-hosted) is "a collection of tutorials for hosting a variety of server applications using [Docker](https://www.docker.com/) and [Portainer](https://github.com/portainer/portainer)".

With such a name, I suppose the first goal was to manage a list for the Raspberry Pi, and certainly for the Raspberry Pi 4, with plenty of CPU and RAM. From my side, I have tested few cards I have on my desk and I want to list them.

With this experience, I think I have learn 2 or 3 things:
* it runs even on a Raspberry Pi Zero 2!
* it even runs on a venerable Pi 3A+
* the amount of RAM is more important than the CPU

## List

| Card| Description | Hardware     | Software |
| :---                  |    :----   |          ---: |  :--- |
| Orange Pi Zero 2      | Manage all the other cards where portainer agent is installed     | H616@1.5 1Go RAM        |  BCM2835@1.3 459MiB  | Deb. GNU/Linux 11 (bullseye) aarch64    |
| Raspberry Pi 3A+      | Octoprint container running fine, except camera                   |     BCM2835@1.4 451MiB  | Debian GNU/Linux 11 (bullseye) aarch64    |
| Raspberry Pi Zero 2W  | X16 - Player audio with squeezelite and pixel server - overclocked|     BCM2835@1.3 459MiB  | Raspbian GNU/Linux 10 (buster) armv7l |
| Orange Pi 800         | with Manjaro, for tests                                           |     RK3399@1.4 3868MiB  | 5.18.5-4-MANJARO-ARM |

**Note**  
Also installed on "real computers" like Ryzen or Xeon processors with huge amount of cores, CPU power and RAM. But it's another story!

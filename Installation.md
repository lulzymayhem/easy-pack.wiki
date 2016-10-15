Installing EasyPack is extremely simple.

 1. Install git (`sudo pacman -S git` or `sudo apt-get install git`)

 2. Run `git clone https://github.com/lulzymayhem/easy-pack/`

 3. Run `cd easy-pack`

 4. Run `sudo sh easypack-install.sh`. This will install EasyPack. During this time it will ask for your password in order to move EasyPack into a position where it can be executed from anywhere in the system and to create a system-wide alias for EasyPack.
 5. During this process, it will also ask you for your distro. If you use the apt package manager, enter `Debian`. If you use the pacman package manager, enter `Arch`.
 6. Log out and log back in. The system-wide alias will have taken effect after this.
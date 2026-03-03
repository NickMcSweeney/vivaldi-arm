**DISCLAIMER**
1. I have created this for my own personal use and this comes with no promise of maintenence, reliability or functionality.
2. This is not my own work, I have based this on the official arch linux [vivaldi package](https://archlinux.org/packages/extra/x86_64/vivaldi/).
3. I have no association with vivaldi beyond being a happy user

This is a Arch Linux PKGBUILD for installing the vivaldi browser to the `aarch64` target. I created this because I like using vivaldi and it is not otherwise available.

Install:

    sudo pacman -S --needed base-devel
    git clone https://github.com/NickMcSweeney/vivaldi-arm.git
    cd vivaldi-arm
    makepkg -si

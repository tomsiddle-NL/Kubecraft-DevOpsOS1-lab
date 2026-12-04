# This is taken from the k3sinstall.sh from the site.
# in the first function it is defined to use sudo even when not run as sudo.

SUDO=sudo
    if [ $(id -u) -eq 0 ]; then
        SUDO=
    fi



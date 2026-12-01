# ubuntu

## index

- [Do `update` & `upgrade`](#update-upgrade)
- [Install `Git`](#install-git)
- [Install `GitHub Desktop`](#install-githubdesktop)
- [Install `Visual Studio Code`](#install-vscode)
- [Install `Thunderbird`](#install-thunderbird)
- [Install `Discord`](#install-discord)
- [Install `.deb` file](#install-deb)

<a id="update-upgrade"></a>

# Do `update` & `upgrade`

1. Update lists :

```
sudo apt update
```

2. Upgrade packages :

```
sudo apt upgrade
```

<a id="install-git"></a>

# Install `Git`

```
sudo apt-get install git
```

[OFFICIAL SITE : https://git-scm.com/install/linux](https://git-scm.com/install/linux)

<a id="install-githubdesktop"></a>

# Install `GitHub Desktop`

1. Check CPU architecture information :

```
lscpu
```

2. Find the `.deb` file that matches your CPU in the release notes and install :

[How to install `.deb` file](#install-deb)

[GitHub Desktop - The Linux Fork : https://github.com/shiftkey/desktop](https://github.com/shiftkey/desktop)

<a id="install-vscode"></a>

# Install `Visual Studio Code`

1. Run the following script to install the signing key :

```
sudo apt-get install wget gpg &&
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg &&
sudo install -D -o root -g root -m 644 microsoft.gpg /usr/share/keyrings/microsoft.gpg &&
rm -f microsoft.gpg
```

2. Create a `/etc/apt/sources.list.d/vscode.sources` file with the following contents to add a reference to the upstream package repository :

```
Types: deb
URIs: https://packages.microsoft.com/repos/code
Suites: stable
Components: main
Architectures: amd64,arm64,armhf
Signed-By: /usr/share/keyrings/microsoft.gpg
```

3. Lastly, update the package cache and install the package :

```
sudo apt install apt-transport-https &&
sudo apt update &&
sudo apt install code # or code-insiders
```

[OFFICIAL SITE : https://code.visualstudio.com/docs/setup/linux#_debian-and-ubuntu-based-distributions](https://code.visualstudio.com/docs/setup/linux#_debian-and-ubuntu-based-distributions)

<a id="install-thunderbird"></a>

# Install `Thunderbird`

```
sudo apt-get install thunderbird-l10n-<language_code>
```

For example, for French, use `sudo apt-get install thunderbird-l10n-fr`.:

[OFFICIAL SITE : https://support.mozilla.org/ja/kb/installing-thunderbird-linux](https://support.mozilla.org/ja/kb/installing-thunderbird-linux)

<a id="install-discord"></a>

# Install `Discord`

1. Download the `.deb` file from the official site and install it using the following command :

```
sudo apt-get install ./Discord.deb
```

[OFFICIAL SITE : https://discord.com/download](https://discord.com/download)

<a id="install-deb"></a>

# Install `.deb` file

```
sudo apt install ./<filename>.deb
```

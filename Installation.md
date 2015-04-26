### [Automated install](https://gist.github.com/vinctux/9f21ccf2e1e6bbacc106)

## Manual install

#### Dependencies
* `gtk2-engines-pixbuf` (`sudo apt-get install gtk2-engines-pixbuf`)

### Getting the source
#### Stable
This way lead to a stable theme version.
  1. Download the [latest release](https://github.com/eOS-themes/Xenite/releases/latest).
  2. Extract `Xenite.tar` archive to folder `/usr/share/themes`
  3. Done! The source will be in `/usr/share/themes/Xenite/`

#### Night build 
This way lead to the latest version from the `git` source.
  1. Navigate to `/usr/share/themes` (`cd /usr/share/themes`)
  2. Run this command: `git clone https://github.com/eOS-themes/Xenite.git`
  3. Done! The source will be in `/usr/share/themes/Xenite/`

### Updating
#### Stable
  1. Download the [latest release](https://github.com/eOS-themes/Xenite/releases/latest).
  2. Delete old folder `/usr/share/themes/Xenite/`
  3. Extract `Xenite.tar` archive to folder `/usr/share/themes`
  4. Done! The updated source will be in `/usr/share/themes/Xenite/`

#### Night build
  1. Navigate to `/usr/share/themes/Xenite/`
  2. Run `git pull origin master`
  3. Done! The updated source will be in `/usr/share/themes/Xenite/`
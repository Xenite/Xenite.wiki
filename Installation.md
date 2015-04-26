## Automated install
```shell
wget -O xenite-stable.sh https://raw.githubusercontent.com/eOS-themes/Xenite/master/setup/install.sh && chmod +x ./xenite-stable.sh && ./xenite-stable.sh
```

## Manual install
#### Dependencies
* `gtk2-engines-pixbuf` (`sudo apt-get install gtk2-engines-pixbuf`)

### Getting the source
This way lead to the latest version from the `git` source.

1. Navigate to `/usr/share/themes` (`cd /usr/share/themes`)
2. Run this command: `git clone https://github.com/eOS-themes/Xenite.git`
3. Done! The source will be in `/usr/share/themes/Xenite/`

### Updating
1. Navigate to `/usr/share/themes/Xenite/`
2. Run `git pull origin master`
3. Done! The updated source will be in `/usr/share/themes/Xenite/`
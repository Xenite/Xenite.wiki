###### _Xenite uses [themeon](https://github.com/vinctux/themeon) setup scripts._
#### NOTE: Current setup scripts are full of bugs and must be rewritten - hopefully soon. Please consider using the manual way of installing Xenite.
## ~~Automated install and update~~ (currently not supported)
~~Just run the following command:~~
```shell
sudo sh -c "curl https://raw.githubusercontent.com/eOS-themes/Xenite/master/setup/install.sh | bash"
```
~~In general, there is no need, that you run this command manually to pull new updates from git source. Since the last update, this command will do the following:~~
   1. ~~Install Xenite's dependencies~~
   2. ~~Pull source code to `/usr/share/themes`~~
   3. ~~Fix plank issue~~
   4. ~~_Create a cron job via crontab, which schedule to run an update script (`update.sh`) automatically at every startup_*~~

~~`*` - you can opt out in the installation process~~

## Manual install
#### Dependencies
* `gtk2-engines-pixbuf` (`sudo apt-get install gtk2-engines-pixbuf`)

### Getting the source
1. Navigate to `/usr/share/themes` (`cd /usr/share/themes`)
2. Run this command: `git clone https://github.com/eOS-themes/Xenite.git`
3. Done! The source will be in `/usr/share/themes/Xenite/`

### Updating
1. Navigate to `/usr/share/themes/Xenite/`
2. Run `git pull origin master`
3. Done! The updated source will be in `/usr/share/themes/Xenite/`

## Post-Install
The [Xenite development team](https://github.com/eOS-themes/Xenite/graphs/contributors) recommends you to use Xenite in combination with [GnomeYosemiteIcons](https://github.com/zacpier/GnomeYosemiteIcons) and installed [Numix Circle Icon Theme](https://github.com/numixproject/numix-icon-theme-circle).
You can simply installed them with the following command:
```shell
sudo sh -c "curl https://raw.githubusercontent.com/eOS-themes/Xenite/master/setup/post-install.sh | bash"
```

## Uninstall
To remove Xenite completely from your computer, simply run the following command:
```shell
sudo sh -c "curl https://raw.githubusercontent.com/eOS-themes/Xenite/master/setup/uninstall.sh | bash"
```
The only thing, which currently isn't automated by the remove script, is the deletion of crontab entry. To solve this issue, the command/script will power up the crontab editor (`crontab -e`). Search for `@reboot /usr/share/themes/Xenite/setup/update.sh` and delete it.
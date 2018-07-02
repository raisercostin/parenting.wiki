# Principles
- use whitelisting not blacklisting
- control undesired activities
  - bad content
  - consume time without any gain: roblox, minecraft, watch bad youtube

# Strategies
- create three accounts on device
  - admin - only you have access, only admin installs stuff on any account
  - projects - access for work, child has always access, always uninstall anything that is not allowed
  - fun - access for entertainment, child has access if the admin introduces the password, session expires after specific time

# Techniques
- remote control
  - https://www.spyzie.com/control-android/remote-control-android-phone-tablet.html
- user profiles
  - https://www.howtogeek.com/333484/how-to-set-up-multiple-user-profiles-on-android/
- disable password change
- control permissions on wifi 
  - windows: https://www.maketecheasier.com/block-wifi-network-windows10/
    ```
    rem Disable any wifi
    netsh wlan add filter permission=denyall networktype=infrastructure

    rem To allow only one specific wifi network
    netsh wlan add filter permission=allow ssid="Your WiFi Network Name" networktype=infrastructure
    
    rem Show current settings
    netsh wlan show filters

    rem To remove the allowed wifi network
    netsh wlan delete filter permission=allow ssid="Your WiFi Network Name" networktype=infrastructure

    rem To delete the constraint
    netsh wlan delete filter permission=denyall networktype=infrastructure
    ```
- blacklist sites in `etc/hosts` (https://www.windowsbbs.com/threads/way-to-browse-only-from-a-whitelist.101720/)
  ```
  #blocked sites
  0.0.0.0 youtube.com
  0.0.0.0 www.youtube.com
  ```

# Resources
- windows 10
  - os support - https://www.joshmoulin.com/windows-10-parental-control-settings/
- ios
  - os support - https://www.joshmoulin.com/ios-10-parental-control-settings/
- linux
  - https://wiki.archlinux.org/index.php/Parental_Control
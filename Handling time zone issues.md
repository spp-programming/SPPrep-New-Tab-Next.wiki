# Handling time zone issues
![Letter day with the warning emoji next to it](./images/timezone_intro.webp)

SPP New Tab displays a warning emoji (⚠️) next to the letter day if your time zone isn't set to Eastern US ([America/New_York](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones#List)) time. This could mean one of several things, with different troubleshooting steps for each:

## Read this first!
The same warning emoji is also used when the date changes. If you click on it and it says "Date changed", then please refresh the page to see if you actually need to continue with these steps. If you don't see the warning emoji, then you don't need to complete these steps.

## Are you in a different location?
If you're in a location that uses a different time zone and you're seeing the warning emoji, there isn't really anything you can do.

Keep in mind that some locations may appear to have the same time, but follow different rules for things like daylight savings. Checking if this is or isn't really the case is somewhat difficult with little to no return because it only impacts a small subset of users and doesn't impact functionality.

## Not in a different location?
If you're not traveling, your time zone is probably set incorrectly. You can follow these steps to change it:

### ChromeOS
> [!IMPORTANT]
> These steps DO NOT apply to school-issued Chromebooks. These devices have automatic time zone switching forced off and the time zone forced to America/New_York.
1. Click on the clock in the shelf, then click on the settings button

![Screenshot for step 1](./images/timezone_chromeos_step1.webp)

2. Click on "System preferences" in the sidebar

![Screenshot for step 2](./images/timezone_chromeos_step2.webp)

3. Click on "Time zone"

![Screenshot for step 3](./images/timezone_chromeos_step3.webp)

4. First, try setting it automatically. Click on "Set automatically" and choose either "Use your IP address to determine location" or "Use Wi-Fi or mobile networks to determine location". If it's set to one of those already, try setting it to the other option

![Screenshot for step 4, option 1](./images/timezone_chromeos_step4_alt1.webp)

![Screenshot for step 4, option 2](./images/timezone_chromeos_step4_alt2.webp)

5. Go back to SPP New Tab and refresh the page. If you still see the warning symbol, you need to set the time zone manually by clicking on "Choose from list" and selecting "Eastern Time (New York)"

![Screenshot for step 5](./images/timezone_chromeos_step5.webp)

6. Go back to SPP New Tab and refresh the page (again). The issue should be resolved!

### macOS
1. Click on the Apple menu, then click on "System Settings"

![Screenshot for step 1](./images/timezone_macos_step1.webp)

2. Click on General in the sidebar, then click on "Date & Time"

![Screenshot for step 2](./images/timezone_macos_step2.webp)

3. First, try setting it automatically. If it isn't enabled already, click on "Set time zone automatically using your current location"

![Screenshot for step 3](./images/timezone_macos_step3.webp)

4. Go back to SPP New Tab and refresh the page. If you still see the warning symbol, you need to set the time zone manually by clicking on "Set time zone automatically using your current location" to disable it, then select "New York, NY - United States" from the dropdown:

![Screenshot for step 4](./images/timezone_macos_step4.webp)

5. Go back to SPP New Tab and refresh the page (again). The issue should be resolved!

### Windows
> [!IMPORTANT]
> These steps are written for Windows 11. Because Windows 10 is already out of support, I don't want to write steps for it.
1. Right-click on the clock in the taskbar, then click on "Adjust date and time"

![Screenshot for step 1](./images/timezone_windows_step1.webp)

2. First, try setting it automatically. If it isn't enabled already, click on "Set time zone automatically"

![Screenshot for step 2](./images/timezone_windows_step2.webp)

3. Go back to SPP New Tab and refresh the page. If you still see the warning symbol, you need to set the time zone manually by clicking on "Set time zone automatically" to disable it, then select "Eastern Time (US & Canada)" from the dropdown:

![Screenshot for step 3](./images/timezone_windows_step3.webp)

4. Go back to SPP New Tab and refresh the page (again). The issue should be resolved!

### Linux
Your desktop environment probably has a way of doing this graphically, but I don't know which one you're using so I will be providing terminal commands instead.

> [!IMPORTANT]
> These steps assume you're using a systemd-based system. This is the case for most distributions, so if you don't know what this means then don't worry about it.

1. Run this command in a terminal. Most Linux systems don't support automatic time zone changes, so this command will just set it manually to the expected value.
```bash
sudo timedatectl set-timezone America/New_York
```
2. Go back to SPP New Tab and refresh the page. The issue should be resolved!
    * If the warning emoji is still there, try fully closing and re-opening your browser. Sandboxed apps, like Flatpaks and Snaps, might not have time zone changes propagate during runtime, so this works around that.
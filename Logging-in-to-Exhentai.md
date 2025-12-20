An ExHentai account is required to download galleries from exhentai.org. Account details can be added under _**Settings > Logins**_.

By default, HDoujin Downloader will attempt to find a mirror to download from if an account isn't provided. However, mirrors are not always available for all galleries.

## Addressing login issues
HDoujin is normally able to log in automatically if you provide your login details under _**Settings > Logins**_. However, it will occasionally fail if a capture or Cloudflare page is presented when trying to log in. If this happens, you can try one of the manual methods below.

### Logging in using the built-in web browser
You can use the built-in web browser to log in to any website that doesn't support automatic login.

1. From the menu at the top of the program window, go to _**Tools > Web Browser**_ to open the browser.
2. Navigate to the [E-Hentai login page](https://forums.e-hentai.org/index.php?act=Login&CODE=00), and log in normally.
3. Finally, navigate to [Exhentai](https://exhentai.org) to make it load the login cookies for that website.

After that, you can close the browser window and continue downloading normally.

### Adding login cookies manually

HDoujin Downloader may fail to log in automatically if it is served a CAPTCHA on the login page. To get around this problem, you'll need to copy your session cookies into HDoujin Downloader manually. See [here](https://github.com/HDoujinDownloader/HDoujinDownloader/wiki/Copying-cookies-into-HDoujin-Downloader) for detailed instructions explaining how to access your cookies and copy them into HDoujin Downloader.

1. Log in to ExHentai in your web browser.
2. Open your web browser's cookie editor to view your login cookies.
3. Copy the `ipb_member_id` and `ipb_pass_hash` cookies into HDoujin Downloader. Use `exhentai.org` as the domain, and copy the cookie name and value fields as they appear in your web browser.

You can check off "Remember cookie" to make HDoujin Downloader store the cookies between sessions. This process will only need to be repeated once the cookies expire.



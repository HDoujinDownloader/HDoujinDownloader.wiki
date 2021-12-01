An ExHentai account is required to download galleries from exhentai.org. Account details can be added under _**Settings > Logins**_.

By default, HDoujin Downloader will attempt to find a mirror to download from if an account isn't provided. However, mirrors are not always available for all galleries.

## Adding login cookies manually

HDoujin Downloader may fail to log in automatically if it is served a CAPTCHA on the login page. To get around this problem, you'll need to copy your session cookies into HDoujin Downloader manually.

1. Log in to ExHentai in your web browser.
2. Open your web browser's cookie manager. For example, in Google Chrome, this can be done by clicking the far left portion of the address bar, and clicking "Cookies".

<details>
<summary>Show screenshot</summary>
<img src="https://doujindownloader.com/wp-content/uploads/2017/01/faq_i_cant_log_in_to_exhentai_1.png"/>
</details>

3. Open up the e-hentai.org or exhentai.org folder from the list of domains. You will see several cookies listed. The ones that are relevant to your login session are `ipb_member_id`, `ipb_pass_hash`, and `ipb_session_id`.

<details>
<summary>Show screenshot</summary>
<img src="https://i.imgur.com/sTikHBZ.png"/>
</details>

4. Copy these three cookies into HDoujin Downloader using HDoujin Downloader's cookie editor (instructions [here](https://doujindownloader.com/copy-cookies/)). Use `exhentai.org` or `e-hentai.org` as the domain, and copy-and-paste the "Name" and "Content" fields as shown in your browser for each cookie.

You have the option of marking each cookie as "Persistent". If enabled, HDoujin Downloader will maintain the cookies between sessions so that this process will only need to be repeated when the cookies expire.



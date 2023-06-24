You can download SFW content from Pixiv without an account. However, an account is required in order to access NSFW content. 

HDoujin Downloader is currently unable to automate the login process ([#43](https://github.com/HDoujinDownloader/HDoujinDownloader/issues/212)), but you can still download NSFW content with the following steps:

1. Log in to Pixiv normally through your web browser.
2. In HDoujin Downloader, go to _**Settings > Downloads > General**_, and click the "Edit Cookies" button.

<details>
<summary>Show screenshot</summary>
<img src="https://github.com/HDoujinDownloader/HDoujinDownloader/assets/46956787/f8f95762-9365-46e9-90af-a439b03c9eef"/>
</details>

3. In the cookie editor, click the "import from web browser" button at the top.

<details>
<summary>Show screenshot</summary>
<img src="https://github.com/HDoujinDownloader/HDoujinDownloader/assets/46956787/06d18356-3db5-4019-a42c-58a2fe512936"/>
</details>

4. Select the appropriate browser and profile that you logged in with, and find the `PHPSESSID` cookie for `.pixiv.net`. Check the box next to it, and click OK, and click OK to close the cookie editor.

<details>
<summary>Show screenshot</summary>
<img src="https://github.com/HDoujinDownloader/HDoujinDownloader/assets/46956787/686de9cb-755b-483c-b5e4-1731831d1ef3"/>
</details>

You will now be able to download NSFW content from Pixiv using your account. If you get a login-related error in the future, the session cookie is likely expired. Just repeat this process again to resume downloading normally.
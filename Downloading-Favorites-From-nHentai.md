HDoujin Downloader needs to be able to access your nHentai account in order to download your favorites list. You can supply login info under **Settings > Logins**, after which you will be able to add your favorites (i.e. https://nhentai.net/favorites/) to the download queue.

| :warning:  If logging in fails, you're probably receiving a login captcha. Disable your login in HDoujin Downloader if you have added one, and follow the instructions below to log in manually. |
|-|

## Logging in manually

Instead of entering your login details, you can also login manually by providing the `sessionid` cookie from your web browser.

How you access your cookies varies depending on the web browser you're using. For example, in Chrome, you can access them by clicking the lock on the left side of the address bar and selecting "Cookies".

<details>
<summary>Show screenshot</summary>
<p align="center">
  <img src="https://user-images.githubusercontent.com/46956787/142756188-a75a78ff-f1af-466c-a6d0-864192947003.png"/>
  <img src="https://user-images.githubusercontent.com/46956787/142756272-44ef5262-1234-45d3-802c-d921eb03948e.png" /> 
</p>
</details>

Once you've found your `sessionid` cookie, you can copy it into HDoujin Downloader with the following steps:

1. In HDoujin Downloader, go to _**Settings > Downloads > General**_.
2. Click on the "Edit Cookies" button near the bottom of the settings page.
3. Click the "plus" button at the top of the cookies dialog to add a new cookie.
4. Put `nhentai.net` for the domain, and copy the cookie name and content from your web browser.

<details>
<summary>Show screenshot</summary>
<p align="center">
  <img src="https://user-images.githubusercontent.com/46956787/142756428-74da6b5f-04b9-4409-bc62-2c213667908f.png"/>
</p>
</details>

5. Click OK, and the cookie will be added.

Your session cookie will now be sent with all requests to nHentai, so you can now add your favorites list to the download queue.

## Downloading all favorites

When you add your favorites list to the download queue, only the first page of galleries will be added. To add all of the galleries in your favorites, do the following:

1. In HDoujin Downloader, go to _**Manga > Add From List**_ from the menu at the top of the program window.
2. In the textbox near the bottom next to the "Generate" button, use the following URL template: `https://nhentai.net/favorites/?page=(1-10)`
3. There are a range of numbers at the end of the template ("1-10"). Edit this range to correspond to the number of pages of favorites that you have. For example, if you have 25 pages of favorites, you would change it to `https://nhentai.net/favorites/?page=(1-25)`.
4. Click "Generate", and all page URLs will be generated (e.g. `https://nhentai.net/favorites/?page=1`, `https://nhentai.net/favorites/?page=2`, and so on).
5. Click OK, and all pages will be added to the download queue.
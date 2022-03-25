Free chapters that can be accessed without an account can be downloaded from Toptoon Plus. If you want to download chapters tied to your account, you'll need to copy your `token` value from your web browser into HDoujin Downloader.

## Copying your token

1. Log out from Toptoon Plus in your web browser if you're already logged in.
2. Open Developer Tools by pressing F12, and go to the "Network" tab.
3. Log in to your account normally.
4. Look for a request called `generateToken`. Click the request.
5. Click the "Preview" tab, expand the `data` node, and copy the value of the `token` property.<sup>[1](#1)</sup>

<details>
<summary>Show screenshot</summary>
<img src="https://user-images.githubusercontent.com/46956787/158099293-878ba6fb-ffcd-4ac8-a3e7-31ec355412a9.png"/>
</details>

6. In HDoujin Downloader, paste the value under _**Tools > Site Preferences > TOPTOON PLUS**_, in the "Token" textbox.

After that, you should be able to download chapters tied to your account.

***

<a name="1">1</a>: Your token will look something like `e48adb85-d6c5-465e-ba55-7f16b785fc63` (yours will be different). Only copy the part _after_ `token:`.
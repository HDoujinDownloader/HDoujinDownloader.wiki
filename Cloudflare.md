Some websites use Cloudflare's [anti-bot features (IUAM)](https://blog.cloudflare.com/tag/iuam/) to protect themselves against bots and DDoS attacks. This mode can also interfere with HDoujin Downloader, but there are some workarounds available.

Cloudflare issues challenges that are meant to be solved by a web browser to prove that it's not a bot. You'll see a message that says something like "checking your browser" or that the website "needs to review the security of your connection". HDoujin Downloader has several solvers that attempt to generate solutions to these challenges, but when it fails to generate a valid solution, you may see one of the following error messages.

| ℹ️ The most reliable method is [using the built-in web browser](#using-the-built-in-web-browser) to bypass the challenge manually. |
|-|

## Cloudflare-related error messages

### Cloudflare (IUAM)

An anti-bot challenge was detected, but it couldn't be solved. This can usually be resolved by downloading and enabling the [[FlareSolverr plugin|FlareSolverr IUAM Challenge Solver]].

If you continue getting the same error message, you may be getting a CAPTCHA challenge. See the instructions below for information on CAPTCHA challenges.

### Cloudflare (Captcha)

A CAPTCHA challenge was detected, which cannot be solved automatically. The presence of this challenge indicates that your IP address may haven been flagged by Cloudflare. This is not an IP ban, but you will need to solve a CAPTCHA in order to access the website.

If you use a VPN or proxy, you can try changing your IP address and seeing if the request is still blocked. See [[VPNs and Proxies]] for more information.

You can also solve the captcha in your web browser and copy your Cloudflare cookies into HDoujin Downloader. See [Bypassing Cloudflare manually](#bypassing-cloudflare-manually) for more information.

## Bypassing Cloudflare automatically

| ⚠️ The [[FlareSolverr plugin\|FlareSolverr IUAM Challenge Solver]] is currently unreliable. It is recommended to use [the built-in web browser](#using-the-built-in-web-browser) to bypass the challenge manually. |
|-|

HDoujin Downloader can bypass Cloudflare challenges automatically using the [[FlareSolverr plugin\|FlareSolverr IUAM Challenge Solver]], which is included by default. 

If the FlareSolverr plugin is missing or outdated, see the instructions [[here\|FlareSolverr IUAM Challenge Solver]] to download and enable the plugin.

## Bypassing Cloudflare manually

If HDoujin Downloader is unable to bypass the Cloudflare challenge automatically, you can use a web browser to solve the challenge instead. Using the built-in web browser is the easiest and recommended method.

### Using the built-in web browser

Open the built-in web browser by going to _**Tools > Web Browser**_ from the menu at the top of the program window. Use the browser to navigate to the affected website, and wait for the Cloudflare challenge to finish.

After the challenge passes, you can close the browser window and resume downloading normally.

### Using an external web browser

you can solve the challenge in your web browser and copy the solution details to HDoujin Downloader. You need to copy the user agent of your web browser, as well as the `cf_clearance` cookie.

If HDoujin Downloader is unable to bypass the Cloudflare challenge automatically, you can solve the challenge in your web browser and copy the solution details to HDoujin Downloader. You need to copy the user agent of your web browser, as well as the `cf_clearance` cookie.

1. Open the website in your web browser, and wait for Cloudflare to finish.

<details>
<summary>Show screenshot</summary>
<p align="center">
<img src="https://github.com/HDoujinDownloader/HDoujinDownloader/assets/46956787/50a93966-3785-49c5-a2ee-3eebaf44f5de"/>
</p>
</details>

2. Press F12 to open Developer Tools, and refresh the page.
3. Go to the **Network** tab, click the first request in the list, and scroll to the **Request Headers** section. Find the value of the `cf_clearance` cookie and the user agent of the web browser.

<details>
<summary>Show screenshot</summary>
<p align="center">
<img src="https://github.com/HDoujinDownloader/HDoujinDownloader/assets/46956787/04c14267-ba2d-40a0-b5c5-fabf615daa76"/>
</p>
</details>

4. Copy the user agent string and clearance cookie into HDoujin Downloader.

<details>
<summary>Show screenshot</summary>
<p align="center">
<img src="https://github.com/HDoujinDownloader/HDoujinDownloader/assets/46956787/5101ce50-60ae-4181-8367-532d373b46dd"/>
<img src="https://github.com/HDoujinDownloader/HDoujinDownloader/assets/46956787/5e58d377-b97d-4c94-aaad-9a7ba5ab3c75"/>
</p>
</details>

After that, you will be able to download from the site normally. You may need to repeat this process when the clearance cookie expires.
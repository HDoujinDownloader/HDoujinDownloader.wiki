[FlareSolverr](https://github.com/FlareSolverr/FlareSolverr) is a proxy server for bypassing Cloudflare's [anti-bot challenges (IUAM)](https://blog.cloudflare.com/tag/iuam/). HDoujin Downloader is able to use FlareSolverr to access websites that have enabled Cloudflare's anti-bot features.

| ⚠️ The FlareSolverr plugin is currently unreliable. It is recommended to use [[the built-in web browser\|Cloudflare#using-the-built-in-web-browser]] to bypass the challenge manually. |
|-

## Using the FlareSolverr plugin

FlareSolverr is included by default with newer versions of HDoujin Downloader.

FlareSolverr leverages your existing Google chrome installation to bypass the challenges. Having the [latest version](https://www.google.com/intl/en_us/chrome/) of Google Chrome installed is necessary for FlareSolverr to function. 

FlareSolverr is enabled by default, but you can ensure that it is enabled with the following steps:

1. Open the settings menu by going to _**Tools > General settings**_ from the menu at the top of the program window.
2. In the _**Cloudflare solvers**_ section, set the challenge solver to "FlareSolverr".

If you need to update your FlareSolverr plugin, see the section below.

## Updating the FlareSolverr plugin

If you don't already have the FlareSolverr plugin, or need to manually update to a newer version of the plugin, follow the instructions below.

1. Download FlareSolverr from [here](https://github.com/FlareSolverr/FlareSolverr/releases/latest/download/flaresolverr_windows_x64.zip), or the latest release from [FlareSolverr/releases](https://github.com/FlareSolverr/FlareSolverr/releases/latest).
2. Copy the downloaded ZIP archive to the **plugins** folder inside of your HDoujin Downloader folder. If you don't have a plugins folder, create one.<sup>1</sup>

<details>
<summary>Show screenshot</summary>
<img src="https://user-images.githubusercontent.com/28276798/166130312-8e71da4e-14bb-4775-8af9-4d5785abe442.png"/>
</details>

3. Start HDoujin Downloader, and open the settings menu by going to _**Tools > General settings**_ from the menu at the top of the program window.
4. In the **_Cloudflare solvers_** section, set the challenge solver to "FlareSolverr". 

If HDoujin Downloader was already running when you copied the ZIP archive to the plugins folder, you'll need to restart it for the plugin to take effect.

***

<sup>1</sup>It is recommended to delete any existing versions of the FlareSolverr plugin before copying in a new version. This ensures that HDoujin Downloader always uses the latest version of the plugin.

[FlareSolverr](https://github.com/FlareSolverr/FlareSolverr) is a proxy server for bypassing Cloudflare's [anti-bot challenges (IUAM)](https://blog.cloudflare.com/tag/iuam/). HDoujin Downloader is able to use FlareSolverr to access websites that have enabled Cloudflare's anti-bot features.

FlareSolverr is not included by default, but it can be used as a plugin with HDoujin Downloader `v2021.1.12.0-alpha` and later. See the instructions below to download and enable the plugin.

## Using the FlareSolverr plugin

1. Download FlareSolverr from [here](https://github.com/FlareSolverr/FlareSolverr/releases/download/v2.2.10/flaresolverr-v2.2.10-windows-x64.zip), _or_ download the latest release from [FlareSolverr/releases](https://github.com/FlareSolverr/FlareSolverr/releases/latest).
2. Copy the downloaded ZIP archive to the `plugins`  folder in your HDoujin Downloader folder. If you don't have a plugins folder, just create one.

<details>
<summary>Show screenshot</summary>
<img src="https://user-images.githubusercontent.com/28276798/166130312-8e71da4e-14bb-4775-8af9-4d5785abe442.png"/>
</details>

3. Start HDoujin Downloader and open the preferences menu by selecting _**Tools > Preferences**_ from the menu at the top of the window.
4. In the "Cloudflare solvers" section, set the challenge solver to "FlareSolverr IUAM Challenge Solver". 

If HDoujin Downloader was already running when you copied the ZIP archive to the plugins folder, you'll need to restart it for the plugin to take effect.

## Updating the FlareSolverr plugin

To see if there is an updated version of the plugin available, go to [FlareSolverr/releases](https://github.com/FlareSolverr/FlareSolverr/releases/latest). You can compare it to the FlareSolverr version inside of your `plugins` folder, which will look something like `flaresolverr-vX.X.X-windows-x64`, where `vX.X.X` is the version number.

If there is a newer version available, simply follow the [steps above](#using-the-flaresolverr-plugin) to download the latest version of the plugin.

If you have multiple FlareSolverr versions in your `plugins` folder, HDoujin Downloader will automatically detect and use the latest one.
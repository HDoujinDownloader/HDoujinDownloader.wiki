[FlareSolverr](https://github.com/FlareSolverr/FlareSolverr) is a proxy server for bypassing Cloudflare's [IUAM challenges](https://blog.cloudflare.com/tag/iuam/). HDoujin Downloader is able to use FlareSolverr to access websites that have enabled IUAM. 

FlareSolverr is not included with HDoujin Downloader by default, but it can be used as a plugin with version [`v2021.1.12.0-alpha`](https://github.com/HDoujinDownloader/HDoujin-Downloader/releases/tag/v2021.1.12.0-alpha) and later.

## Using FlareSolverr with HDoujin Downloader

| :warning:  FlareSolverr v1.2.9 is the recommended version to use with HDoujin Downloader. Newer versions will still work, but may cause issues with certain websites. |
|-|

1. Download FlareSolverr from [here](https://github.com/FlareSolverr/FlareSolverr/releases/download/v1.2.9/flaresolverr-v1.2.9-windows-x64.zip) (or download the latest release from [Releases](https://github.com/FlareSolverr/FlareSolverr/releases/latest)).
2. Copy the downloaded ZIP archive to the `plugins` folder in your HDoujin Downloader folder (if you don't have a `plugins` folder, just create one).
3. Start HDoujin Downloader and open the preferences menu by selecting `Tools > Preferences` from the menu at the top of the window.
3. In the `Cloudflare solvers` section, set the challenge solver to `FlareSolverr IUAM Challenge Solver`. 

If the program was already running when you copied the ZIP archive to the `plugins` folder, you'll need to restart it for the plugin to take effect.

That's it! HDoujin Downloader will start the FlareSolverr proxy server on port `8191` when it is needed.
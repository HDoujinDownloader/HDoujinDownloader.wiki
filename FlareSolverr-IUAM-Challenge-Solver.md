[FlareSolverr](https://github.com/FlareSolverr/FlareSolverr) is a proxy server for bypassing Cloudflare's [anti-bot challenges](https://blog.cloudflare.com/tag/iuam/). HDoujin Downloader is able to use FlareSolverr to access websites that have enabled Cloudflare's anti-bot features.

FlareSolverr is not included by default, but it can be used as a plugin with HDoujin Downloader `v2021.1.12.0-alpha` and later. See the instructions below to download and enable the plugin.

## Using the FlareSolverr plugin

| :warning:  [FlareSolverr v1.2.9](https://github.com/FlareSolverr/FlareSolverr/releases/download/v1.2.9/flaresolverr-v1.2.9-windows-x64.zip) is the recommended version to use with HDoujin Downloader. Newer versions will still work, but may cause issues with certain websites. |
|-|

1. Download FlareSolverr from [here](https://github.com/FlareSolverr/FlareSolverr/releases/download/v1.2.9/flaresolverr-v1.2.9-windows-x64.zip), _or_ download the latest release from [FlareSolverr/releases](https://github.com/FlareSolverr/FlareSolverr/releases/latest).
2. Copy the downloaded ZIP archive to the "plugins"  folder in your HDoujin Downloader folder. If you don't have a "plugins" folder, just create one.
3. Start HDoujin Downloader and open the preferences menu by selecting "Tools > Preferences" from the menu at the top of the window.
3. In the "Cloudflare solvers" section, set the challenge solver to "FlareSolverr IUAM Challenge Solver". 

If the program was already running when you copied the ZIP archive to the "plugins" folder, you'll need to restart it for the plugin to take effect.

That's it! HDoujin Downloader will start the FlareSolverr proxy server on port 8191 when it is needed.
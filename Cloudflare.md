Some websites use Cloudflare's ["I'm Under Attack Mode" (IUAM)](https://blog.cloudflare.com/tag/iuam/) to protect themselves against bots and DDoS attacks. This mode can also interfere with HDoujin Downloader, but there are some workarounds available.

Cloudflare issues challenges that are meant to be solved by a web browser in order to prove that it's not a bot. HDoujin Downloader has several solvers that attempt to generate solutions to these challenges, but when it fails to generate a valid solution, you may see one of the following error messages.

| :warning:  Currently the most reliable solver is the [[FlareSolverr IUAM Challenge Solver]]. See the instructions [[here\|FlareSolverr IUAM Challenge Solver]] to download and enable the plugin. |
|-|

## Cloudflare (IUAM)

An anti-bot challenge was detected, but it couldn't be solved. This can usually be resolved by downloading and enabling the [[FlareSolverr plugin|FlareSolverr IUAM Challenge Solver]].

If you continue getting the same error message, you may be getting a captcha challenge. See the instructions below for information on captcha challenges.

## Cloudflare (Captcha)

A captcha challenge was detected, which cannot be solved automatically. The presence of this challenge indicates that your IP address may haven been flagged by Cloudflare. This is not an IP ban, you will need to solve a captcha in order to access the website.

Select the "Web Driver IUAM Challenge Solver" under "Tools > Preferences > Cloudflare solvers" and uncheck "Headless". This will allow you to interact directly with the captcha and solve it manually.

Alternatively, you can try using a VPN or proxy to change your IP address. See [here](https://doujindownloader.com/faq-what-vpn-do-you-recommend/) for more information.


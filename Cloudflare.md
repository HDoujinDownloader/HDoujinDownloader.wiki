Some websites use Cloudflare's ["I'm Under Attack Mode" (IUAM)](https://blog.cloudflare.com/tag/iuam/) to protect themselves against bots and DDoS attacks. This mode can also interfere with HDoujin Downloader, but there are some workarounds available.

Cloudflare issues challenges that are meant to be solved by a web browser in order to prove that it's not a bot. HDoujin Downloader has several solvers that attempt to generate solutions to these challenges, but when it fails to generate a valid solution (and gets flagged as a bot as a result), you may see one of the following error messages.

At the time of writing, the most reliable solver is the [[FlareSolverr IUAM Challenge Solver]]. Make sure that you have downloaded the FlareSolverr plugin by following the instructions [[here|FlareSolverr IUAM Challenge Solver]], and then select the `FlareSolverr IUAM Challenge Solver` under `Tools > Preferences > Cloudflare solvers`.

## "Your connection to example.com is being blocked by Cloudflare's DDoS protection"

If you get an error message along these lines, that means the browser verification challenge was detected, but HDoujin Downloader was unable to solve it. Follow the instructions [[here|FlareSolverr IUAM Challenge Solver]] to make sure the FlareSolverr plugin is available and enabled.

If you continue getting the same error message, you may be encountering a captcha challenge. Select the `Web Driver IUAM Challenge Solver` under `Tools > Preferences > Cloudflare solvers`, and uncheck `Headless`. This will allow you to interact directly with the captcha and solve it manually.

## "Your connection to example.com is being blocked by Cloudflare's spam filter"

If you get an error message that says something along these lines, that means your IP address is blacklisted by Cloudflare. This is not an IP ban, but it means that you will need to solve a captcha in order to access the website.

Select the `Web Driver IUAM Challenge Solver` under `Tools > Preferences > Cloudflare solvers`, and uncheck `Headless`. This will allow you to interact directly with the captcha and solve it manually.

Alternatively, you can try using a VPN or proxy to change your IP address to one that isn't blacklisted. You can find more information about using VPNs with HDoujin Downloader [here](https://doujindownloader.com/faq-what-vpn-do-you-recommend/).

***

If all else fails, please [generate a log file](https://doujindownloader.com/generating-error-logs/) and email it to me, and I'll see what I can do.



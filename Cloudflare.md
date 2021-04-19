Some websites use Cloudflare's ["I'm Under Attack Mode" (IUAM)](https://blog.cloudflare.com/tag/iuam/) to protect themselves against bots and DDoS attacks. This mode can also interfere with HDoujin Downloader, but there are some workarounds available.

Cloudflare issues challenges that are meant to be solved by a web browser in order to prove that it is not a bot. HDoujin Downloader has several solvers that attempt to generate solutions to these challenges, but when it fails to generate a valid solution (and gets flagged as a bot as a result), you may see one of the following error messages.

## "Your connection to example.com is being blocked by Cloudflare's DDoS protection"

If you get an error message that says something along these lines, that means the challenge was detected, but was unable to be solved. 

When this happens, you should check your Cloudflare settings under `Tools > Preferences > Cloudflare`. Make sure that your `Challenge solver` setting is set to `Web Driver` (which is the most reliable solver that uses your installed web browser to solve the challenge).<sup>1</sup>

If you're still getting the same error message, it's possible that you're encountering a captcha challenge. In this case, go back to your Cloudflare settings under `Tools > Preferences > Cloudflare`, and uncheck `Headless`. This will allow you to interact directly with the captcha and solve it manually.

## "Your connection to example.com is being blocked by Cloudflare's spam filter"

If you get an error message that says something along these lines, that means your IP address is blacklisted by Cloudflare. This is not an IP ban, but it means that you will need to solve a captcha in order to access the website.

When this happens, you should check your Cloudflare settings under `Tools > Preferences > Cloudflare`. Make sure that your `Challenge solver` setting is set to `Web Driver` (which is the most reliable solver that uses your installed web browser to solve the challenge), and the `Headless` setting is **unchecked**, which will allow you to solve the captcha manually.<sup>1</sup>

Alternatively, you can try using a VPN or proxy to change your IP address to one that isn't blacklisted. You can find more information about using VPNs with HDoujin Downloader [here](https://doujindownloader.com/faq-what-vpn-do-you-recommend/).

***

If all else fails, you can [generate a log file](https://doujindownloader.com/generating-error-logs/) and email it to me, and I'll see what I can do!

***

<sup>1</sup>Note that this setting is only available if you have a supported web browser installed, which are shown under `Tools > Preferences > External Applications`.



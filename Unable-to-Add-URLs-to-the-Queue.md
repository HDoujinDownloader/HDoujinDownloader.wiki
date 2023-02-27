If you try to add a URL to the download queue and it disappears without anything being added, HDoujin Downloader is probably having issues communicating with that particular website. Listed below are some common situations that can prevent URLs from being added properly.

## Blocked by firewall or antivirus software

Your firewall or antivirus software may be blocking HDoujin Downloader from accessing the internet. You can verify this problem by trying to check for updates by going to _**Help > Check for Updates**_: If it fails, there is a good chance that the program cannot access the internet.

To solve this problem, add HDoujin Downloader to your antivirus software's exceptions list.

## Blocked by ISP

Some countries and ISPs block access to certain websites. If you normally need to use a proxy or VPN to access a given website in your web browser, you'll need to make sure that it's configured to work with HDoujin Downloader too. You can add proxy information under _**Settings > Proxy**_.

Note that all VPN software will tunnel traffic from all applications. Psiphon, for example, only affects web browser traffic in VPN mode. Similarly, VPN browser extensions will only work for the browsers you've installed them on.

For more information on using VPNs, see [[VPNs and Proxies]].

## Blocked by Cloudflare

Cloudflare provides anti-scraping services that can interfere with HDoujin Downloader. If you see an error message about getting "blocked by Cloudflare", it has prevented the program from accessing the site in question.

For information on getting around Cloudflare, see [[Cloudflare]].

## Outdated modules

HDoujin Downloader uses "modules" to provide support for each website. By default, your modules are updated automatically each time you restart the program. However, sometimes this update process runs into problems and needs to be triggered manually.

Start by making sure your module repositories are properly configured. For more information, see [[Module Repositories]]. You can then initiate a module update by going to _**Tools > Module Browser**_, selecting the "Options" tab, and clicking the "Sync Now" button.

Once your modules are up to date, try adding the URL to the download queue again.

***

If the issue persists, it's likely that the support module in question is outdated. Generate a log file for one of the affected URLs by following the instructions [here](https://doujindownloader.com/generating-error-logs/), and I'll check it out! 
[FlareSolverr](https://github.com/FlareSolverr/FlareSolverr) is a proxy server for bypassing Cloudflare's [IUAM challenges](https://blog.cloudflare.com/tag/iuam/). HDoujin Downloader is able to use FlareSolverr to access websites that have enabled IUAM.

## Starting FlareSolverr

The FlareSolverr proxy server must be running on your computer in order for HDoujin Downloader to communicate with it. 

### Starting FlareSolverr manually

Instructions for downloading and running FlareSolverr can be found on its repository page [here](https://github.com/FlareSolverr/FlareSolverr). The basic steps are as follows:

* Install [NodeJS](https://nodejs.org/)
* Clone the FlareSolverr repository and open a shell in that path (`Command Prompt` on Windows)
  * You can alternatively download the repository as a [ZIP archive](https://github.com/FlareSolverr/FlareSolverr/archive/master.zip)
* Run `npm run build` command to compile TypeScript code
* Run `npm start` command to start FlareSolverr

FlareSolverr will then start a local proxy server on port `8191`.

## Enabling FlareSolverr in HDoujin Downloader

Once FlareSolverr is running on your computer, you can enable it in HDoujin Downloader under `Tools > Preferences > Cloudflare` (select the `FlareSolverr IUAM Challenge Solver` solver).
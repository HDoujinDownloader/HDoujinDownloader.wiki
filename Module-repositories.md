Module repositories are sources from which HDoujin Downloader can download and update website support modules, which handle the logic for downloading from different websites.

The [Official Lua Repository](https://github.com/HDoujinDownloader/HDoujinDownloader/tree/master/modules/lua) is the primary module repository, containing website support modules written in Lua. By default, the program will synchronize its modules on startup with this repository. Some modules are also compiled into HDoujin Downloader directly, and listed under the "Internal" repository.

A list of currently enabled repositories can be seen by selecting _**Tools > Module Browser**_ from the menu at the top of the program window. The order in which they are listed denotes their priority. If two repositories have a module for the same website, the repository listed first will take priority.

<details>
  <summary>Show screenshot</summary>
  <img src="https://user-images.githubusercontent.com/46956787/142753274-5af5af07-59fd-417c-8a6a-fb3181cd699b.png"/>
</details>

| :bulb:  The [Official Lua Repository](https://github.com/HDoujinDownloader/HDoujinDownloader/tree/master/modules/lua) must be enabled for a vast majority of websites to work properly. If you don't see it listed under _**Tools > Module Browser**_, follow the instructions below to enable it. |
|-|

## Adding new module repositories

You can add your own module repositories to supplement the default repositories.

1. Open the module browser by selecting _**Tools > Module Browser**_ from the menu at the top of the program window.
2. Above the repository list on the left, click the "plus" button to add a new repository.
3. Enter the URL of the repository ([example](https://github.com/HDoujinDownloader/HDoujinDownloader/tree/master/modules/lua)).
4. Click OK, and the repository will be added at the bottom of the list and begin syncing.

<details>
  <summary>Show screenshot</summary>
  <img src="https://user-images.githubusercontent.com/46956787/142753429-a4a813d4-020d-40c4-a43d-e06d88bbe48b.png"/>
</details>

## Updating your modules

Modules can be updated by syncing your repositories, downloading the latest updates and fixes. By default, repositories are synced automatically each time HDoujin Downloader is started. The synchronization process can still be initiated manually if necessary.

To manually synchronize a repository, go to _**Tools > Module Browser**_ and select a repository from the list on the left (e.g. "Official Lua Repository"). Then go to the "Options" tab, and click the "Sync Now" button.

If synchronization fails, you can still update your modules manually as a last resort. Download the latest module updates [here](https://github.com/HDoujinDownloader/HDoujinDownloader/archive/refs/heads/master.zip), extract the archive, and copy the contents of the "modules" folder into the "modules" folder in your HDoujin Downloader folder.


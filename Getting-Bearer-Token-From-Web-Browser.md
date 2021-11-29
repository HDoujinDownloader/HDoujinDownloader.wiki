Some websites use OAuth to handle logins (e.g. signing in through Google, Facebook, etc.). Your session is then identified by a "bearer token" that is sent by your web browser with all requests to the website you've logged in to.

Where these logins aren't handled automatically by HDoujin Downloader, you can copy your bearer token manually from your web browser.

## Getting your bearer token

1. Sign in to the website normally in your web browser.
2. In your web browser, press F12 to open DevTools.
3. Go to the "Network" tab.

<details>
<summary>Show screenshot</summary>
<img src="https://user-images.githubusercontent.com/46956787/143800914-2ede8071-2250-43d9-aea2-d4a5f29e45ae.png"/>
</details>

4. Refresh the webpage.
5. Go through the requests until you find one with an `authorization` header. Right-click the header, and select _**Copy value**_.

<details>
<summary>Show screenshot</summary>
<img src="https://user-images.githubusercontent.com/46956787/143801673-1efdbb0e-958b-465d-85bd-f9d0e1d8e238.png"/>
</details>

6. In HDoujin Downloader, go to _**Tools > Site preferences**_, and paste the value you copied into the appropriate field.

<details>
<summary>Show screenshot</summary>
<img src="https://user-images.githubusercontent.com/46956787/143801614-d93ab925-2a71-406b-a042-48dfc10e063d.png"/>
</details>

HDoujin Downloader will now send your bearer token with future requests.
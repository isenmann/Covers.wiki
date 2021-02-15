# Spotify integration

Covers supports Spotify integration and adds your albums from your Spotify library into Covers seamlessly. This page describes how to connect Covers with your Spotify account.

## Requirements
**You need a Spotify premium account to stream music from Spotify over their API, so with the free account it won't work!**

## Limitations
* the integration works only on a desktop PC, on Android or iOS there won't be any music streaming. This is because of a [limitation of the Spotify API](https://developer.spotify.com/documentation/web-playback-sdk/#about-the-sdk)
* only albums which you have liked on Spotify (added in your Spotify library) will be displayed in Covers. More detailed, all albums listed here: https://open.spotify.com/collection/albums

## Create an app
Because your are using Covers on your own computer you have to create an own app in your Spotify account. Do the following:
1. login into your Spotify account via your browser
2. open the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard/) and login with the same credentials as in Spotify
3. click on the button 'Create An App' on the upper right on your dashboard
4. Add **Covers** as the app name, type any text you want as app description and check the two checkboxes below to accept the terms of service, click 'Create'
5. after that click on 'Edit settings' on the upper right in the dashboard
6. add as Redirect URI "http://localhost:5000/Spotify/Callback" and click 'Add'. **IMPORTANT: Change 'localhost' with the IP address of your PC where Covers is running, also change port 5000 to the port you have specified in the appsettings.json file (can be found in the root directory of Covers) in the Kestrel section (default: 5000)**
7. save the settings (button on the bottom)
8. on the left click on 'Show client secret'
9. copy ClientID and ClientSecret to the appsettings.json file of Covers, there is a Spotify section
10. copy also the redirect URI from step 6 into the appsettings.json file. It should look something like this:
```
"Kestrel": {
    "Endpoints": {
      "Http": {
        "Url": "http://0.0.0.0:5000"
      }
    }
  },
  "Spotify": {
    "ClientID": "414ef7d7b942c48fe6e7a8b089c0c8",
    "ClientSecret": "201c3d1df4ad1a4c83937cf99a6d9",
    "CallbackUri": "http://192.168.1.22:5000/Spotify/Callback"
  }
```
11. save the appsettings.json file and start Covers
12. point your browser to the Cover URL, in the above example http://192.168.1.22:5000 (default: http://localhost:5000) 
13. you should be redirected to Spotify and must login (if not already done), after that approve the app that it can access your data
14. you will be redirected to the Covers overview page and your Spotify albums will be added
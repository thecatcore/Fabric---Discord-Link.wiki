This short guide describes how to get a token and channel ID for Discord in a few steps.

## Create an application in Discord's system
Go to their Developer site and create an application.
If you aren't logged in, it will send you to the login page.
Simply press on the "Create An Application" button.
![](https://camo.githubusercontent.com/65237ba9b77cff34e6d09b0a919b87c7b3e9169b/687474703a2f2f692e696d6775722e636f6d2f5764484d3570562e706e67)

Give the application a name, this should be the name you want your bot on Discord to have.
![](https://camo.githubusercontent.com/377697900b4579ee5753ac526a0bc40daaa9f415/68747470733a2f2f692e696d6775722e636f6d2f6e3855536f6c572e706e67)

This will then allow you to create a Bot for the application this can be done by going into the Bot section on the left, and clicking Add Bot
![](https://camo.githubusercontent.com/a5e9f0a301f8739f44947294bc3e835ba0060dfc/68747470733a2f2f692e696d6775722e636f6d2f6f5878506c6d702e706e67)

From here you can Reveal and Copy the Token which is needed for the config file ![](https://camo.githubusercontent.com/a6b0af5df63fa5187fe8bb30e4825675ded12ec6/68747470733a2f2f692e696d6775722e636f6d2f6448557264584d2e706e67)

## Add your new Discord bot user to your Discord server/guild
Under the General Information tab, you can see a "Client ID".
Replace CLIENT_ID in the following URL and go to the page.
https://discordapp.com/oauth2/authorize?client_id=CLIENT_ID&scope=bot&permissions=3072

![](https://camo.githubusercontent.com/4b0a50d5ebc7e26f28a8a7d87563c86afafb7e7c/68747470733a2f2f6368696b616368692e6e65742f4368696b61636869446973636f72642f77696b692f646973636f72642d746f6b656e2d352e706e67)

## Get the channel ID of the Discord text channel
On Discord, open your User Settings -> Appearance -> Enable Developer Mode.
![](https://camo.githubusercontent.com/b13b3a7bd87a1b9f6a41a31f3d92496df4f34952/68747470733a2f2f6368696b616368692e6e65742f4368696b61636869446973636f72642f77696b692f646973636f72642d746f6b656e2d362e706e67)

Rightclick on the Discord text channel you want the bot to interact with and press "Copy ID".

![](https://camo.githubusercontent.com/caf9c8705f514596cb241816e26e8cab0c349dd9/68747470733a2f2f6368696b616368692e6e65742f4368696b61636869446973636f72642f77696b692f646973636f72642d746f6b656e2d372e706e67)

# Insert the token into the config file on the Minecraft server
If you don't have the config file, start the server with the mod installed, and it will generate a default config file.
Insert the bot token and channel ID in to the config.

## Snippet example of config file
There are 2 areas that need editing

First off at the top is where you add your Bot Token (Line 2 if using Notepad++)
```
    "token": "NTI5MzI1MzY4OTAyMDI1MjI3.DwvNFQ.5aNKUvYlAKqKKq6UJ1fRiARKNXQ",    
```
Then on the Channels section (this is the ones on line 4 and 5 if using Notepad++) and looks like this around it
 ```
    "chatChannels": [],
    "logChannels": [],   
```
the channel ID needs to be added as follows.
 ``` 
  "chatChannels": [
    "<a channel id>"
  ],
  "logChannels": [
    "<another channel id>"
  ], 
```
Note : A logChannel is not required for the mod to work
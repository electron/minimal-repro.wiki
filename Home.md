Welcome to the electron-quick-start wiki!

Hi there...

People like me having trouble to install electron in Ubuntu environment.

Simple Steps

To Install electron externally run this code in terminal

sudo npm install -g electron --unsafe-perm=true --allow-root

To Install project folder Download folder 
https://github.com/electron/electron-quick-start.git

run the command inside the electron-quick-start folder
sudo npm install and 
change package.json file to


{
  "name": "electron-quick-start",
  "version": "1.0.0",
  "description": "A minimal Electron application",
  "main": "main.js",
  "scripts": {
    "start": "./node_modules/.bin/electron ."
  },
  "repository": "https://github.com/electron/electron-quick-start",
  "keywords": [
    "Electron",
    "quick",
    "start",
    "tutorial",
    "demo"
  ],
  "author": "GitHub",
  "license": "CC0-1.0",
  "devDependencies": {
    "electron": "~1.7.8"
  }
}


# Guide for building SSGL from source
## 1. Download the source
* Download [this archive](https://github.com/cermak-petr/ssgl-doom-launcher/archive/refs/heads/latest.zip)  
* Extract it in some directory
## 2. Install Node.js
* Download [Node.js](https://nodejs.org/en/download) for your OS and install it.
## 3. Install electron-builder
* Open terminal and run this command:  
`npm install -g electron-builder`
## 4. Install dependencies
* Open the extracted archive
* Open terminal in the sub-folder "app"
* Run the following command:  
`npm install`
* If on MacOS, install dmg-license  
`npm install dmg-license`
## 5. Build package for your OS
* In the "app" folder, run this command:  
`npm run package`
## 6. Run SSGL
* Navigate to "ssgl-doom-launcher/app/dist" in your file manager
* You should see a runnable package for your OS
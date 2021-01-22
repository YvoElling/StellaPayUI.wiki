
# Installation
To setup StellaPayUI on a RPI, you'll need to install a few things. First off, start by cloning this repo and initializing the submodule in it (`git submodule update --init --recursive`). 

### Kivy (MD)
This project was built and tested on a Raspberry Pi 4 Model B, although it can be run on any other system (I presume). Since this project uses Kivy and KivyMD, make sure to install those as well. Install instructions can be found [here](https://kivy.org/doc/stable/installation/installation-linux.html) for Kivy and [here](https://kivymd.readthedocs.io/en/latest/getting-started/) for KivyMD.

### NFC scanner
Next up, use [these installation instructions](https://github.com/YvoElling/PythonNFCReader/blob/master/README.md) to install the submodule dependencies. That should allow you to set up the NFC scanner. 

# Running StellaPay UI
After you've installed everything, you can use the [autostart.sh](https://github.com/YvoElling/StellaPayUI/blob/master/autostart.sh) file to start StellaPay UI. Note that the autostart script will automatically pull the latest version of the current branch it's on (from Github). *Never push to the master if you haven't tested it!*

If you start StellaPay for the first time, it will start complaining about an authentication token that it's missing. 


### Authentication to the backend
To be able to retrieve products and make payments, StellaPay needs a connection to the backend. This is done using some credentials, which are specified in a credentials file called `authenticate.json`. SP will automatically create it for you, but you have to enter your credentials. Credentials are stored in JSON syntax, like so:

```json
{  
  "username": "test",  
  "password": "test123"  
}
```
To obtain credentials, please contact the authors. 

### Configuring hostnames
When you run SP for the first time, it creates a `stellapay.ini` file. This file can be used to configure StellaPay. Default options are like this:

```ini
[device]  
width = 1920  
height = 1080  
show_cursor = True  
fullscreen = True

[server]  
hostname = https://hostnameofthebackend
```
The first few options are trivial. You can configure what the size of your screen is and whether StellaPay should run in fullscreen mode or not. Note that the recommended resolution to run StellaPay is 1280x720 (on RPI). Faster systems can have higher resolutions.

The server section is used to connect to the backend. This section is optional and if it is not provided, StellaPay will automatically connect to a hardcoded address. When working on StellaPay, use a test server instead of the production server!

To get the hostname of the backend, you'll also need to contact the authors.
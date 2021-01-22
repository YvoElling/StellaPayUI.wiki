
# Installation
To setup StellaPayUI on a RPI, you'll need to install a few things. First off, start by cloning this repo and initializing the submodule in it (`git submodule update --init --recursive`). 

### Kivy (MD)
This project was built and tested on a Raspberry Pi 4 Model B, although it can be run on any other system (I presume). Since this project uses Kivy and KivyMD, make sure to install those as well. Install instructions can be found [here](https://kivy.org/doc/stable/installation/installation-linux.html) for Kivy and [here](https://kivymd.readthedocs.io/en/latest/getting-started/) for KivyMD.

### NFC scanner
Next up, use [these installation instructions](https://github.com/YvoElling/PythonNFCReader/blob/master/README.md) to install the submodule dependencies. That should allow you to set up the NFC scanner. 

# Running StellaPay UI
After you've installed everything, you can use the [autostart.sh](https://github.com/YvoElling/StellaPayUI/blob/master/autostart.sh) file to start StellaPay UI. It will start complaining about an authentication token that it's missing.

### Authentication to the backend
To be able to retrieve products and make payments, StellaPay UI needs a connection to the backend. This is done using some credentials, which are specified in a credentials file called `authenticate.json`. SPUI will automatically create it for you, but you have to enter your credentials. Credentials are stored in JSON syntax, like so:

```json
{  
  "username": "test",  
  "password": "test123"  
}
```
To obtain credentials, please contact the authors. 


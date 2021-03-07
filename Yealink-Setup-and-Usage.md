# Yealink T42G

The Yealink T4XG series is no longer in production but it still a functional and fairly up to date phone that can be picked up cheaply on EBay. They're highly flexible, configurable but lack support for modern codecs such as Opus.

These settings may well apply to other Yealink devices.

## Access the Web Interface

To find the IP address of your phone navigate to the following menu using the buttons on the phone:

`Menu Soft Key > Status`

Type the IP into your browser and you should be presented with the configuration web interface. The default credentials are admin / admin

## Set a password

It's important to update the password from the default as soon as possible. In the web interface go to `Security > Password` and update it to something secure.

![](https://github.com/Online-Amateur-Radio-Club-M0OUK/OARC/raw/master/wiki/images/yealink/yealink-t42g-password.png)

## Configure Date / Time

Navigate to `Settings > Time&Date` in the web interface and set it up as shown below, adjusting your Timezone if required:

![](https://github.com/Online-Amateur-Radio-Club-M0OUK/OARC/raw/master/wiki/images/yealink/yealink-t42g-date-time.png)

## Configure your Account

Navigate to `Account` in the web interface and select an account that's not in use. Use the following screenshots as a guide to configuring the line, using your assigned Extension Number and Password:

### With Encryption

![](https://github.com/Online-Amateur-Radio-Club-M0OUK/OARC/raw/master/wiki/images/yealink/yealink-t42g-account-secure.png)

To enforce SRTP click on `Advanced` on the left and set it to Compulsory:
![](https://github.com/Online-Amateur-Radio-Club-M0OUK/OARC/raw/master/wiki/images/yealink/yealink-t42g-account-secure-2.png)

### Without Encryption 

![](https://github.com/Online-Amateur-Radio-Club-M0OUK/OARC/raw/master/wiki/images/yealink/yealink-t42g-account-insecure.png)

## Configure Codecs 

Once you've setup your account, click on Codecs on the left to set codec priority. These phones don't support Opus so we prioritise G722 for "HD" Voice Quality:

![](https://github.com/Online-Amateur-Radio-Club-M0OUK/OARC/raw/master/wiki/images/yealink/yealink-t42g-account-codecs.png)

## Configure Busy Lamps

To configure Busy Lamps (BLFs) navigate to `DssKey` in the web interface and select an available Line Key. Configure it as shown below, remembering to update the extension number and label:

![](https://github.com/Online-Amateur-Radio-Club-M0OUK/OARC/raw/master/wiki/images/yealink/yealink-t42g-blf.png)

# Polycom VVX 450

The VVX 450 is one of the current offerings, featuring a colour screen, 12 line keys and support for low bandwidth and high quality codecs such as G722 and Opus. They can be purchased as cheaply as £30 on EBay if you get lucky at auction time.

One limitation I found was with BLFs - The Polycom incorrectly forwards them to the SIP server on Line 1. If you only intend to use one SIP server that's fine, but it's a bit of an issue if you have registrations to multiple servers and want BLF active on several.

These settings may well apply to other Polycom devices.

## Access the Web Interface

To find the IP address of your phone navigate to the following menu using the buttons on the phone:

`Home Button > Settings > Status > Network > TCP/IP Parameters`

Type the IP into your browser and you should be presented with the configuration web interface. The default password is 456.

## Configure Date / Time

Navigate to `Settings > Date/Time` in the web interface and set it up as shown below, adjusting your Timezone if required: 

![](https://github.com/Online-Amateur-Radio-Club-M0OUK/OARC/raw/master/wiki/images/polycom/polycom-vvx-450-date-time.png)

[[https://github.com/Online-Amateur-Radio-Club-M0OUK/OARC/blob/master/wiki/images/polycom/polycom-vvx-450-date-time.png]]

## Configure your "Line"

Navigate to `Settings > Lines` in the web interface and select a line that's not in use.

### With Encryption

![](https://github.com/Online-Amateur-Radio-Club-M0OUK/OARC/raw/master/wiki/images/polycom/polycom-vvx-450-line-secure.png)

### Without Encryption 

![](https://github.com/Online-Amateur-Radio-Club-M0OUK/OARC/raw/master/wiki/images/polycom/polycom-vvx-450-line-insecure.png)

## Configure Codecs 

Navigate to `Settings > Audio Codec Priority` in the web interface. For best audio quality use the configuration below:

![](https://github.com/Online-Amateur-Radio-Club-M0OUK/OARC/raw/master/wiki/images/polycom/polycom-vvx-450-codecs.png)



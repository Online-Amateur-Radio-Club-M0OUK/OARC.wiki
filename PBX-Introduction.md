The Online Amateur Radio Community host a PBX to allow members to contact each other and hold SIP nets (also known as Conferences)

To request an extension join #sip-network on the Discord server and check the links at the top. Once you've filled in the form someone should be in touch in a day or two to give you the login details.

# Features
* Free calls between extensions on the system
* Conference bridges
* Voicemail
* Listen to the [OARC Bridge](https://www.oarc.uk/digital-channels)
* More to come

# Technical Highlights

* Support for OPUS, a good quality, low bandwidth codec with Forward Error Correction - Useful for mobile clients or clients connecting via WiFi
* Support for "HD" audio (G722)
* TCP support - useful for working around shonky phone / router behaviour and extending battery life on mobile devices
* TLS and SRTP support to encrypt communications subject to the following caveats:
    * There's no guarantee the person you're calling is using encryption
    * SRTP needs enabling manually, ask in #sip-network
    * Encryption *isn't* end-to-end
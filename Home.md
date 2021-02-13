Read the important migration page first, when you are migrating from [v1.* to v2.*](https://github.com/lathoub/Arduino-AppleMIDI-Library/wiki/Migration-from-v1.*-to-v2.*) or from [v2.* to v3.*](https://github.com/lathoub/Arduino-AppleMIDI-Library/wiki/Migration-from-2.*-to-3.*)

## On RTP-MIDI

From the creators: https://john-lazzaro.github.io/rtpmidi/

[Wiki](https://en.wikipedia.org/wiki/RTP-MIDI) and [Introduction](https://www.jlightmedia.com/rtp-midi) to RTP-MIDI aka AppleMIDI

## Minimum Setup

All examples in the [examples](https://github.com/lathoub/Arduino-AppleMIDI-Library/tree/master/examples) folder

### W5500 based Ethernet

```cpp
#include <Ethernet.h>
#include <AppleMIDI.h>
APPLEMIDI_CREATE_DEFAULTSESSION_INSTANCE();
...
byte mac[] = { 0xDE, 0xAD, 0xBE, 0xEF, 0xFE, 0xED };
...

void setup()
{
  Ethernet.begin(mac);

  MIDI.begin(); // just like the serial MIDI interface

```

That is it, the rest is like you would make a MIDI application using the [FortySevenEffects MIDI library](https://github.com/FortySevenEffects/arduino_midi_library).

`APPLEMIDI_CREATE_DEFAULTSESSION_INSTANCE();`

resolves to

`APPLEMIDI_CREATE_INSTANCE(EthernetUDP, MIDI, "AppleMIDI-Arduino", DEFAULT_CONTROL_PORT);`

                               |         |             |             |
                               |         |             |             +-> Default UDP port is 5004
                               |         |             +---------------> AppleMIDI session name
                               |         +-----------------------------> Variable name used in the sketch
                               |                                         also create an instance AppleMIDI
                               +---------------------------------------> UDP class from the Ethernet lib.


### Minimum Setup on an ESP32

```cpp
#include <WiFi.h>
#include <WiFiClient.h>
#include <WiFiUdp.h>

#include <AppleMIDI.h>
APPLEMIDI_CREATE_DEFAULTSESSION_INSTANCE();
...
void setup()
{
  WiFi.begin("yourSSID", "secretpasswd");

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    DBG("Establishing connection to WiFi..");
  }

```

## Knowing when your device is connected to a session

Add callbacks for AppleMIDI connection and disconnection

```cpp
  AppleMIDI.setHandleConnected([](const APPLEMIDI_NAMESPACE::ssrc_t & ssrc, const char* name) {
    DBG(F("Connected to session"), ssrc, name);
  });
  AppleMIDI.setHandleDisconnected([](const APPLEMIDI_NAMESPACE::ssrc_t & ssrc) {
    DBG(F("Disconnected"), ssrc);
  });
```

[More on callbacks](https://github.com/lathoub/Arduino-AppleMIDI-Library/wiki/Using-AppleMIDI-Callbacks) 
# Cove

A one-page phone remote for a WLED light controller: find it on the home network, turn it on and off, set brightness and colour, run presets, and watch the LEDs live.

Open it at **https://debkosh.github.io/wled-cove/**.

## Reaching the controller

The page is served over https and the controller speaks plain http on the home network. Browsers handle that differently:

- **Chrome (Android and desktop)** asks once for permission to reach devices on the local network, then works, including the scan.
- **Safari and Firefox** block it. The page then offers links that open the controller directly.

Under **Set up the controller**, *Copy this app to the controller* uploads this page to the controller as `cove.htm`. Opened from there (`http://<controller>/cove.htm`) it works in every browser.

## Network name (mDNS)

Every WLED controller also announces a name on the network, like `wled.local`. You can type that instead of the IP. Once connected, the app remembers the name and tries it when the saved IP stops answering, for example after the router hands out a new address. A browser can look up a `.local` name only if the phone's system can: iPhone, Mac and Windows do, Android only on recent versions. A browser cannot list the names on the network, so finding an unknown controller still needs Scan.

## Scan

Scan checks `x.y.z.1` to `x.y.z.254` on the network you enter, 32 at a time, and lists every WLED that answers `/json/info`.

## Restore our cove setup

This button is specific to one installation: two RGBW strips of 100 and 97 LEDs on pins 16 and 2, a ledmap that splits them into two halves running from the clock wall, presets for a fill-then-brighten power-up in the white chip's warm white, power-up preset 10, and the push button and AudioReactive turned off, a 20 fps frame cap (the fill grows one LED per frame), and Ethernet off (it connects over Wi-Fi). Don't use it on another controller.

## License

MIT

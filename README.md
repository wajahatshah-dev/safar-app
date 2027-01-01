<img src="pictures/app-icon.png" width="96" alt="">

# Safar

A clean, light home screen for Android car displays. *Safar* means journey.

### [Download Safar](https://github.com/wajahatshah-dev/safar-app/releases/latest/download/Safar.apk)

For car displays with Android 8 or newer. About 3.6 MB, no ads, no account. Free while it is being tested.

![Home](pictures/home.jpg)

| | |
|---|---|
| ![Dark](pictures/home-dark.jpg) | ![Music](pictures/music.jpg) |
| ![Radio](pictures/radio.jpg) | ![Prayer times](pictures/prayer.jpg) |
| ![A call](pictures/call.jpg) | ![A switch for every reminder](pictures/reminders.jpg) |
| ![Where to](pictures/where.jpg) | ![On a journey](pictures/directions.jpg) |
| ![The next stops, the speed limit and fog](pictures/stops.jpg) | ![A place from the phone](pictures/send.jpg) |
| ![Two ways to the same place](pictures/ways.jpg) | ![Round a town instead of through it](pictures/detour.jpg) |

## What it does

- **Home**: the streets around you, Android Auto and Apple CarPlay, what's playing, and the things you use most.
- **Map**: search it, or go to Home, Office, petrol, masjid, food, ATM and your last places with one touch, with turn by turn directions. Home and Office say how many minutes away they are. It does not know the traffic. One button hands the place to Google Maps, which does.
- **Sent from your phone**: scan the code on the display, paste a link from Google Maps or WhatsApp, and the place opens in the car. The phone needs no app and no account, only the same Wi-Fi.
- **Stops**: the next petrol pump, food, masjid and rest area with their distance. Add one, and after it the journey goes on by itself.
- **Speed and limit**: how fast you go, beside the sign of what the road allows, as far as the free map knows it.
- **Fog and heavy rain** on the way are told before you set off.
- **More than one way**: Safar shows them side by side with their times. Take another road than it says, and it goes on with you and tells you how many minutes slower or faster that is.
- **Without internet**: the map for the whole way is stored when you set off, about 5 MB for 330 km.
- **Signals and cameras**: traffic signals, speed cameras, toll booths and railway crossings on the way, as far as OpenStreetMap knows them. It does not know all of them, so do not rely on it. Where such warnings are not allowed, turn them off in Settings.
- **Music**: your own songs from a USB stick or storage, Spotify, YouTube Music, Bluetooth and the radio. Swipe the music card to go from one to the next.
- **Calls**: a slim bar at the top, over any app.
- **Prayer times** of the city you are in: the next one stands under the date. They change by themselves when you drive to another city, and need no internet.
- **The car itself**: reminders for oil, token tax and insurance.
- **Android Auto**: with a cable or without one. Safar sets it up and shows what has to be done on the phone.
- **Quiet start**: nothing plays until you press play. A switch in Settings lets the music carry on instead.
- **Light and dark**, right and left-hand drive. Every reminder has its own switch.
- Video and browser stay locked while the car is moving.

## Install

1. On the car's display, open this page in the browser and tap **Download Safar**. Or download it on a phone or computer and bring it on a USB stick.
2. Open the file and allow the install. If Android asks, allow the browser or the file app to install apps.
3. Open Safar and go through the set-up list. Every item can be skipped.
4. Press Home and choose Safar. The old home screen stays installed: to go back, uninstall Safar.

The [releases page](https://github.com/wajahatshah-dev/safar-app/releases/latest) also has `Safar-full.apk`. It can show the song of every other app, but it needs access to notifications, and Google Play Protect may block it. The normal one is right for almost everyone.

## Updates

Safar looks for a new version once a day and offers it on Home while the car is parked. One touch fetches it, Android asks you before it is installed, and Safar comes back by itself. Your places, stations and settings stay. A switch in **Settings > General** turns this off.

## Cars

Tried so far in a **Honda City** and a **Honda Civic**. The layout fits itself to the display: 7, 9 and 10 inch, extra-wide, and upright.

<img src="pictures/wide.jpg" width="76%" alt="Extra-wide"> <img src="pictures/upright.jpg" width="21%" alt="Upright">

| | Honda City and Civic | Other Android displays |
|---|---|---|
| Home, music, map, directions, apps | yes | should work |
| Left and right on the wheel | should work | should work |
| Calls in a slim bar | yes | should work |
| Comes up when the car starts | yes | if the display opens its home screen |
| SOURCE on the wheel | yes | not yet |
| Safar's own radio page | yes | no |
| Apple CarPlay by cable without another app | works in the Civic, not tried in the City yet | no |

Version 0.6 has been tried in a parked Honda City: updates, the map, ways, prayer times and sending a place. It has not been on a long drive yet. If you try Safar in another car, open **Settings > Car check** and share a photo of the details in an [issue](https://github.com/wajahatshah-dev/safar-app/issues).

**Android Auto** works through [Open Headunit](https://github.com/andreknieriem/open-headunit), which Safar fetches from its [releases page](https://github.com/andreknieriem/open-headunit/releases) when you ask for it. To connect without a cable, turn the phone's hotspot off, because the phone has to join the display's own Wi-Fi.

The reverse camera stays with the display, which draws it over every app.

## Privacy

Nothing is collected. Safar talks to these services:

- [OpenFreeMap](https://openfreemap.org) for the map around you and along your way.
- [Open-Meteo](https://open-meteo.com) for the temperature, and for fog and rain on a longer way. It only gets positions to the nearest 10 km or so.
- [Photon](https://photon.komoot.io) when you search. It gets what you typed and your position to the nearest 10 m or so. It also names the town where fog begins, a spot that was sent without a name, and the town for the prayer times outside Pakistan.
- [OSRM](https://routing.openstreetmap.de) or [BRouter](https://brouter.de) when you look at a place, when you leave the route on a journey, and for the minutes to Home and Office. They get your position, which way you are driving, and the place.
- [Overpass](https://overpass.private.coffee) on a journey outside Pakistan, to find the limits, signals and stops on it. It gets the way you are going to drive. In Pakistan nobody is asked, because Safar has the roads with it.
- GitHub once a day, to see whether there is a new Safar, and when you set up or update Android Auto.

A place sent from a phone goes straight to the display over the Wi-Fi. Only where a short link leads is asked at Google. The journey you are on is written down on the display, so that it can carry on after a stop. It is deleted when you arrive or end it. Searching by voice uses the speech app on the display, usually Google's. If you choose Safar as the phone app, it looks up who is calling in the display's own phone book. Names and numbers never leave the display.

## Thanks

Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors ([report a mistake in the map](https://www.openstreetmap.org/fixthemap)), tiles by [OpenFreeMap](https://openfreemap.org) and [OpenMapTiles](https://openmaptiles.org). Search by [Photon](https://photon.komoot.io), routes by [OSRM](https://project-osrm.org) and [BRouter](https://brouter.de). Weather by [Open-Meteo](https://open-meteo.com). Typeface [Inter](https://rsms.me/inter/), symbols from [Material Symbols](https://fonts.google.com/icons), secure connections on older Android by [Conscrypt](https://github.com/google/conscrypt).

The button codes and the list of apps that are safe to turn off were worked out on a Honda Civic by the owner behind [clean-your-headunit-skill](https://github.com/ahmadbilaldev/clean-your-headunit-skill) and [headunit-carplay-with-shortcuts](https://github.com/ahmadbilaldev/headunit-carplay-with-shortcuts). How to talk to the CarPlay inside these displays was worked out in [carplay-autochips-ac8257](https://github.com/ibii4466/carplay-autochips-ac8257) and [headunit-carplay](https://github.com/riazosama/headunit-carplay).

## Licence

© 2026-2027 Wajahat Shah. All rights reserved. You may install and use Safar for free while it is being tested. Please share the link to this page rather than the file, so that everyone gets the newest version. The borrowed parts keep their own licences, listed in [NOTICE.md](NOTICE.md).

Safar is not made or endorsed by Honda, Google or Apple. It comes without a warranty. Watch the road, not the screen.

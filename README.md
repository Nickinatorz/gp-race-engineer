<p align="center"><img src="docs/images/logo.svg" alt="GP Race Engineer" width="360"></p>

<p align="center"><b>Your own race engineer for Le Mans Ultimate.</b><br>
He talks to you, listens to you, and shows you exactly where your lap time is.</p>

<p align="center"><a href="https://github.com/Nickinatorz/gp-race-engineer/releases/download/v0.9.0-beta/GP-Setup.exe"><b>⬇ Download GP 0.9.0 beta for Windows</b></a><br>
<sub>about 1 GB · Windows 10 or 11, 64-bit · free during the beta</sub></p>

<p align="center"><a href="README.nl.md">Nederlands</a> · <a href="#install">Install</a> · <a href="#what-you-can-ask">What you can ask</a> · <a href="#questions-and-problems">Help</a> · <a href="https://www.paypal.com/donate/?hosted_button_id=BPNRKXN9J9W6U">Donate</a></p>

> [!NOTE]
> **GP is a beta.** Things can still go wrong or change. Found something? Open an [issue](https://github.com/Nickinatorz/gp-race-engineer/issues).

![The start screen: a map of the track with the corners where you lose the most time](docs/images/start.png)

## In short

| | |
| --- | --- |
| 🎯 **Brake at the right spot** | A countdown and beeps for every braking point, taken from a fast reference lap. The better you know a corner, the less help you get. |
| 🗣️ **Talk to your engineer** | Say "GP" or press a button on your wheel and ask your question. He answers out loud. |
| 📈 **See where your time is** | Every corner compared with a faster lap, with one clear tip. |
| 👻 **Race a ghost in 3D** | Watch your own lap back next to the reference, with brake, throttle and steering. |
| ⛽ **Fuel and pit stops** | He works out your fuel and Virtual Energy and fills in the pit menu. |
| 🔧 **Setup help** | Tell him what the car does. He tells you what to change, and by how many clicks. |

## Install

1. Download [**GP-Setup.exe**](https://github.com/Nickinatorz/gp-race-engineer/releases/download/v0.9.0-beta/GP-Setup.exe) and open it.
2. Windows may show a warning, because GP has no paid certificate. Choose **More info**, then **Run anyway**.
3. GP starts with a short tour: language, sound, talking to GP and the overlay.
4. Start Le Mans Ultimate and drive. GP finds the game by itself.

You need about 3 GB of free disk space while installing. Everything is included, there is nothing else to install.

**Updates:** a bell at the top of the window tells you when there is a new version. One click updates GP, and your laps stay.

**Remove:** Windows Settings › Apps › GP Race Engineer.

<details>
<summary>Check that your download is complete (SHA-256)</summary>

```
certutil -hashfile GP-Setup.exe SHA256
```

The result should be:

```
995000e30cf68c2695664a33c32069a8d760a2f71d3c8f3b3b166fbcf02fdd49
```

</details>

## While you drive

![The live screen: gap to the reference, the next braking point, the map, and the chat with GP](docs/images/live.png)

- **Braking points:** a countdown, a beep, and tips on how to release the brake.
- **Spotter:** car left, car right, clear. Silent in qualifying.
- **Race engineer:** positions, gaps, flags, penalties, damage, tyres, weather and strategy.
- **You decide how much he talks:** little, normal or a lot. Say "be quiet" and he is.

You can close the window. GP keeps running next to the clock.

### On top of the game

GP can show separate boxes over the game, and draw a racing line that follows the reference lap. Set the game to **Borderless** for this. It does not work in Fullscreen or VR.

<img src="docs/images/overlay.png" alt="Overlay settings" width="720">

## After your session

### Watch your lap next to a ghost

![3D review: your car in blue, the ghost in orange, with brake, throttle and steering for both](docs/images/review.png)

Compare with the fastest lap GP knows, with your own best, or with the theoretical fastest: the best corners put together.

### Every lap, corner by corner

![Lap overview with the three corners to practise first](docs/images/laps.png)

## Learn a track without the racing line

![Training screen](docs/images/training.png)

First the shape of the track, then the braking points, then the tips. Drive a corner well often enough and the beeps disappear there. Short on time? Start a timed training and GP takes you through your weakest corners.

## Car, setup and fuel

<table>
<tr>
<td width="50%"><img src="docs/images/setup.png" alt="Setup engineer"><br><b>Setup.</b> Click what you feel, or just say it: "the rear steps out in turn 4".</td>
<td width="50%"><img src="docs/images/fuel.png" alt="Fuel calculator"><br><b>Fuel.</b> What to take at the start, worked out from your own laps.</td>
</tr>
</table>

## What you can ask

GP understands English and Dutch, and always answers in English. A few examples:

| Ask | You hear |
| --- | --- |
| "Where am I losing time?" | your weakest corners |
| "How was my line in the last corner?" | what to do differently |
| "Where is P1 faster than me?" | the sectors and corners |
| "How much fuel do I need?" | litres and Virtual Energy |
| "Do I need to repair?" | whether it pays off |
| "Box in two laps" | he sets up the stop in time |
| "The rear steps out in turn 4" | what to change |

To let GP press **Pit Request** for you, give it a keyboard key in the controls of the game.

## Your data

- GP runs on your own PC. Speech recognition and his voice run there too: **what you say never leaves your PC.**
- GP asks its server every hour whether there is a new version.
- **Sharing laps is your choice.** Only after you click *Join* does GP share your fastest laps with the name you pick, fast laps of opponents without a name, and the height of the track. You get the leaderboard and faster reference laps in return.
- *Stop sharing* removes everything you sent.

## Questions and problems

<details>
<summary>I hear nothing</summary>

Check the speaker icon at the top of GP and your sound settings under Options › Sound.
</details>

<details>
<summary>The overlay does not show</summary>

Set the game to Borderless and switch the overlay on under Options › Overlay.
</details>

<details>
<summary>Can I use CrewChief at the same time?</summary>

Close CrewChief while driving, otherwise two people talk at once. If CrewChief is installed, GP can use the voices from your own installation. They are not included with GP.
</details>

<details>
<summary>GP does not understand me</summary>

Under Options › GP and your voice you choose the languages he listens to. If you say it again in other words, he remembers it.
</details>

Something else? Open an [issue](https://github.com/Nickinatorz/gp-race-engineer/issues) and tell what you did, what you expected and what happened.

## Support GP

GP is a hobby project. If it makes you faster, a donation is very welcome: **[Donate with PayPal](https://www.paypal.com/donate/?hosted_button_id=BPNRKXN9J9W6U)**

## About

The screenshots come from the built-in demo. The source code is not public. GP uses parts made by others, see [LICENSES.txt](LICENSES.txt).

GP is not made or endorsed by Studio 397 or Motorsport Games. Le Mans Ultimate is a trademark of its owner.

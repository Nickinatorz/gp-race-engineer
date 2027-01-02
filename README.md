<p align="center"><img src="docs/images/hero.png" alt="You drive. GP does the rest. Your own race engineer for Le Mans Ultimate."></p>

<p align="center"><a href="https://github.com/Nickinatorz/gp-race-engineer/releases/latest/download/GP-Setup.exe"><img src="docs/images/download-en.png" alt="Download GP for Windows" width="400"></a><br>
<sub>GP 0.9.10 beta · about 1 GB · 64-bit</sub></p>

<p align="center"><a href="https://gpraceengineer.com"><b>Website: gpraceengineer.com</b></a> · <a href="https://discord.gg/cbfCE4XCHq"><b>Join our Discord</b></a> · <a href="README.nl.md">Nederlands</a> · <a href="#install">Install</a> · <a href="#he-coaches-you-through-every-corner">Coaching</a> · <a href="#he-sets-up-your-car">Setup</a> · <a href="#he-runs-your-pit-stop-and-your-strategy">Pit stops</a> · <a href="#your-own-race-dashboard">Dashboards</a> · <a href="#just-talk-to-him">Talk to GP</a> · <a href="https://www.paypal.com/donate/?hosted_button_id=BPNRKXN9J9W6U">Donate</a></p>

A real driver does not work out his own fuel, guess at his own setup or wonder where he loses time. He has an engineer for that. **Now you have one too.**

GP watches everything your car does, compares it with fast laps and tells you out loud what matters, while you drive. He does not wait for you to ask. **And he learns: from the track, from your car, and most of all from you.**

> [!NOTE]
> **GP is a beta.** Things can still go wrong or change. Found something? [Tell us here](https://github.com/Nickinatorz/gp-race-engineer/issues/new/choose) or [on Discord](https://discord.gg/cbfCE4XCHq).

## What GP does by himself

| What happens | What GP does |
| --- | --- |
| 🔧 Your car has the same problem lap after lap | Calls you in, **changes the setup** in the garage, and checks after three laps whether it really helped. If not, he puts it back. |
| 🛞 You are making a pit stop | **Fills in the pit menu:** fuel, energy, tyres and repairs. He keeps updating it until you stand in your box. |
| ⏱️ Are new tyres worth it? | Measures the wear of every wheel and what it costs per lap. New tyres only go on when they gain more time than they take, or when they have to. |
| 💥 You have damage in a race | Measures what it costs you per lap and does the maths: **repair, or keep driving.** |
| ⛽ Saving fuel would skip a stop | Works out if it is faster, then tells you in every corner when to lift. |
| 🎯 You overshoot a corner | **Lets you brake earlier** on the next lap, and a little later again when you get it right. |
| 🎓 You know a corner by heart | Takes the beeps away there in practice, so you really drive it yourself. |
| ⚔️ You are stuck behind someone | Finds the corner where you get closest, and tells you where to attack. |
| 🚫 Your lap is invalid | Tells you where you left the track and on which side, and warns you there on the next laps. |

You can switch off each of these. You always have the last word.

## He coaches you through every corner

![One corner with GP: the gear, the countdown, the brake tone, turning in, the apex, and what GP learns for the next lap](docs/images/corner.png)

This is the heart of GP. Not a list of tips after your session, but help **at the exact spot where you need it**, on every lap.

**Your example is a lap that can really be driven.** GP takes the best pieces of the fastest laps he knows and joins them only where the cars drive the same line at the same speed. He gets those laps from your own replays, so you learn from the drivers you race against.

**And then he adapts to you.** After every corner he looks at your brake, throttle, steering, line and grip:

- **Your own braking points.** Too fast into the corner? Next lap GP lets you brake earlier. Going well? Then a little later each time, towards the fast lap. Cold tyres and a slipstream count too.
- **The right gear.** Only when another gear is proven faster than the one you use now.
- **Your line.** "Lesmo 1: get 1 metre closer to the apex." Only when you do it nearly every lap and it costs time.
- **Your hands and feet.** Where you turn in, how calmly you steer, how hard you brake, and whether you lift where you do not have to.
- **Your car.** With ABS or without: in an LMP or Hypercar the tone tells you how far to come off the brake, so your wheels do not lock.

GP even knows the difference between **a worn tyre, a bad setup and your driving style**, and gives you the answer that fits.

<p align="center"><img src="docs/images/braking.png" alt="How fast drivers bleed off the brake, in GT3 and in LMP2" width="780"></p>

## He teaches you a track, and then steps back

![The training screen](docs/images/training.png)

Want to drive without the racing line? GP builds it up like a real coach:

1. **The shape.** Like a co-driver: "straight, then chicane, right, left".
2. **The braking points.** Where you brake, and what you can see there.
3. **The tips.** Only then does he tell you what can be faster.
4. **Without help.** Drive a corner well often enough and first the countdown disappears, then the beep. Make mistakes again, and the help comes back.

- **"Talk me through this track."** GP explains the track corner by corner.
- **One corner at a time.** GP picks the corner where you gain the most and stays on it until you get it right three times in a row.
- **Training against the clock.** Say "start a 20 minute training": a warm-up lap, your weakest corners, and a final lap with a score.
- **The exam lap.** One lap without any help, then a mark for every corner.
- **A week plan.** Choose your race and GP takes you there step by step: the track, your weak corners, the exam, race pace and fuel.
- **Rain.** Never driven here in the wet? He estimates how much earlier to brake, and measures it as soon as you have a wet lap.

## A new track or car: GP needs an example lap first

GP learns from real laps. If he does not know a track yet, there are **no braking points, beeps, corner tips, racing line or map** at first. That can happen on a track that no GP driver has driven yet, or with a new class of car on a track you already know.

**One full, valid lap is enough to start.** It can come from:

- **You.** Your own first valid lap.
- **Someone in your session.** GP follows the other cars while you are on the server. As soon as a driver in your class finishes a valid lap, he can use it.
- **Your replays.** GP reads the laps of the drivers you raced against.
- **Other GP drivers.** GP fetches their fast laps by himself.

**After that he always aims for the fastest.** When someone in your session is faster, that lap becomes part of your example, and your braking points move along after your lap. GP saves those laps on your PC, so the next time you drive there, he can help you from the first corner.

**Track and car belong together.** GP prefers laps in your own car. If nobody was faster in it yet, he uses the fastest cars from the same class, because they brake at almost the same place. A Hypercar lap is never the example for a GT3.

| What is known | What you get |
| --- | --- |
| Nothing for this track and class | Help starts after the first valid lap, from you or someone in your session |
| Laps from other cars in your class | Help right away, and more exact once there are fast laps in your car |
| Fast laps in your own car | Full help right away |

> **Tip:** on a new track, join a busy practice session. The more fast drivers there are, the better your example.

## He sets up your car

```mermaid
flowchart LR
    A[You drive] --> B[GP measures<br>every corner]
    B --> C{Same problem in<br>3 of 4 laps?}
    C -- no --> A
    C -- yes --> D["Box, box"]
    D --> E[GP changes<br>one setting]
    E --> F[You drive<br>3 laps]
    F --> G{Better?}
    G -- yes --> H[Keep it]
    G -- no --> I[Put it back]
```

GP feels understeer, oversteer, locking wheels, wheelspin and too little top speed in your data. In practice and qualifying he calls you in, makes **one change** in the garage of the game, and lets you drive. Then he is honest about it: did it make you faster or not?

> **GP:** "Box, box. You keep getting understeer in fast corners. Go back to the garage and I'll set a softer front anti-roll bar, by 1 click."

Do you feel something yourself? Just say it: **"the rear steps out in turn 4"**. He checks it in your data and tells you whether it is the car, the tyres or your driving. If it is the car, he says what to change and by how many clicks.

- He sets the right **fuel ratio**, so that your fuel and Virtual Energy run out at the same moment.
- Say "set the fuel for qualifying" in practice, and it is ready when you get there.
- **Every setting of your car**, from wing and dampers to brake ducts: see it on one page with a short explanation, and change it in the garage on screen or by voice: "set my rear wing two clicks higher". You can undo every change.
- **Your fastest setups:** GP remembers which setup you drove and can put it back.
- Fixed setup? Then he only advises what you can change while driving, such as brake bias and traction control.
- **Learn from each other's setups:** see which changes really made other drivers in your car faster, once at least three others tried the same. Sharing yours is off until you turn it on, and your name is never with it.

<table>
<tr>
<td width="50%"><img src="docs/images/setup.png" alt="Setup engineer"><br><b>Setup.</b> Click what you feel and see what helps.</td>
<td width="50%"><img src="docs/images/fuel.png" alt="Fuel calculator"><br><b>Fuel.</b> What to take at the start, from your own laps.</td>
</tr>
</table>

## He runs your pit stop and your strategy

You say **"box in two laps"**. GP does the rest:

1. He reminds you at the start of the right lap and requests the stop.
2. He fills in fuel, energy, tyres and repairs in the pit menu.
3. He counts you down to your box: "box in 3, 2, 1".
4. He tells you when you can go, and whether the track is clear.

Want something else? Say "no new tyres", "only fronts", "add twenty litres" or "don't repair". Your wish always wins.

**Damage: repair or stay out?** After a hit GP measures your sector times. He compares what the damage costs until the finish with the whole stop:

> **GP:** "The damage costs 1.2 seconds a lap. Pit for repairs, that gains 14 seconds by the end."
>
> **GP:** "The damage costs 0.4 seconds a lap. Stay out, repairs cost 20 seconds more than they gain."

**Strategy, worked out again every lap:** flat out, saving a stop, or an extra stop for fresh tyres. With your own pace, fuel and wear, and with what your rivals do. If saving is faster, he starts lift and coast with you and adjusts it every lap.

**Plan A, B and C.** GP keeps other plans ready and tells you when one becomes better. Ask how much fuel you need, and he offers to set it for you.

**Running low or a puncture?** He calls you in before you have to ask.

## He is with you all race long

![The live screen: gap to the reference, the next braking point, the map, and the chat with GP](docs/images/live.png)

- **Before the start:** a short briefing with your grid position, fuel, chance of rain and what to look out for.
- **First lap:** earlier braking points, because it is busy and your tyres are cold.
- **Next to you:** car left, car right, clear.
- **Around you:** gaps, rivals who pit, faster classes, yellow flags with the sector, and how far away a stopped car is.
- **Attack and defend:** where you can pass, and where you have to protect your line.
- **Qualifying:** whether your tyres are ready, how many fast laps still fit, and per sector whether you are improving.
- **Your car:** tyres and brakes too hot, oil and water, and whether it is clear after a spin.
- **Your head:** lap times suddenly all over the place? He tells you to take a breath.

Too much talk? Choose little, normal or a lot. Or just say "be quiet".

## Your own race dashboard

![Dashboards on a tablet and two phones: the Driver and Engineer dashboards, the countdown in yellow and braking in red](docs/images/dashboards.png)

Put your **phone, tablet or second screen** next to your wheel. Open Options › Dashboard, scan the QR code and it runs, with nothing to install. Your phone only has to be on the same Wi-Fi as your PC.

- **Six ready-made dashboards:** Driver, Race wheel, Rally, Calm, Engineer and Standings. Swipe from one to the next, and every screen remembers its own.
- **Countdown and braking:** the whole screen counts you down to your braking point and changes colour when you have to brake. You pick the colours.
- **The corner ahead:** direction, distance, gear and how far to steer, like a co-driver's notes.
- **Every car on track:** position, gaps, sector times, last and best lap, and pit stops. Handy for a friend who wants to be your engineer.

### Build it yourself

![Building a dashboard: blocks with a corner to make them bigger or smaller](docs/images/builder.png)

Choose from 37 blocks, put them where you want and make them bigger or smaller. You can save up to 20 dashboards.

### Let someone watch

Under Options › Dashboard you can make a link for a friend or coach. They follow your dashboard from anywhere, about two seconds later, and cannot change anything. Only people with the link can watch, and a new link switches off the old one.

## Just talk to him

Say **"GP"** or press a button on your wheel. He understands and speaks English, Dutch, German, French and Spanish, and remembers what you were talking about.

| You say | GP |
| --- | --- |
| "Where am I losing time?" | names your weakest corners and what to do there |
| "How was my line in the last corner?" | looks at that one corner |
| "Where is P1 faster than me?" | gives the sectors and corners |
| "Am I going to catch him?" | works it out from both your lap times |
| "What is the best strategy?" | compares the options |
| "Which tyres should I use?" | looks at the track, the forecast and your wear |
| "I hit the wall" | checks the damage and tells you what to do |
| "Would you change anything on the setup?" | makes a proposal, or says it is fine |

That is only a small part. The **Phrases** page in GP shows more than 200 things you can say, and you can add your own.

**Choose how he sounds.** The spoken language is separate from the language on screen: an English screen with a German voice, for example. GP and the spotter can each have their own voice, with or without radio sound and radio beeps. You also choose which speakers or headset he uses. Engine too loud? The volume goes up to **200%**, or just say "speak louder".

Does he not understand you? Say it in other words, and **he learns your words too**.

## After your session

### Race your own ghost

<p align="center"><img src="docs/images/ghost.webp" alt="Moving 3D review: your car in blue and the ghost in orange, with brake, throttle and steering"></p>

Your lap in 3D next to the fastest lap GP knows, your own best, or the theoretical fastest. You see when the ghost brakes, steers and goes back on the throttle. Look around, zoom in, or watch it in slow motion.

![Your lap in 3D at Spa: your blue car behind the orange ghost, with the grandstand and the climb ahead](docs/images/spa-3d.jpg)

On **14 tracks**, including Le Mans, Spa and Monza, you drive past the real grandstands, buildings, bridges and woods (map data © OpenStreetMap contributors).

**Share it as a video:** you against your ghost, a whole lap or one corner, in landscape, portrait or square. Your PC makes the video itself.

### Know what to practise next

![The report with the three corners to practise next time](docs/images/report.png)

After every session you get a report: what got better, where your time is and what to practise next. After a race also where you won and lost places, and what your stops cost. You also get a picture of your result to share, and the season page shows all your races.

<details>
<summary><b>More pictures</b></summary>

**Start:** the corners where your time is, on the map

![Start screen](docs/images/start.png)

**Every lap, corner by corner**

![Laps](docs/images/laps.png)

**The overlay**

![Overlay settings](docs/images/overlay.png)

</details>

## On top of the game

GP can show separate boxes over the game: braking point, map, pedals, steering and more. In practice he also draws **a racing line in the style of the game** that follows the reference lap, changes colour with your speed, and fades in the corners you know.

Set the game to **Borderless** for this. It does not work in Fullscreen or VR, but everything GP says does.

## Faster together

GP drivers help each other. You get **fast laps of other GP drivers as your example right away**, and your fast laps help them. This is on by default and anonymous. Want to be on the **leaderboard**? Pick a name. The more people drive with GP, the better he gets for everyone.

### Weekly challenge

One track and one car every week, with its own leaderboard. Every valid lap on a dry track counts, in practice, qualifying and races. Ask GP: "How am I doing in the weekly challenge?"

## What stays with you

- GP never drives. You steer, brake and accelerate.
- You decide when you pit. He prepares it and does the maths.
- To let him press **Pit Request** for you, give it a keyboard key in the controls of the game.
- He measures instead of guessing. If he does not have enough laps yet, he says so.

## Install

1. Download [**GP-Setup.exe**](https://github.com/Nickinatorz/gp-race-engineer/releases/latest/download/GP-Setup.exe) and open it.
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
8417aa173ac44ae8383dedd3c01c664cb028fd472b67f9b30db13e6c2e938731
```

</details>

## Your data

- GP runs on your own PC. Speech recognition and his voice run there too: **what you say never leaves your PC.**
- GP asks its server every hour whether there is a new version.
- **Sharing laps is on by default, without your name.** GP tells you so on screen first, and sends nothing in the first minute unless you click *Fine*. He shares your fastest laps (time, track, car, throttle, brake, steering and line) and the height of the track. For now, the fastest laps of opponents in your session are always shared, without a name. That is temporary, to fill the database quickly: more tracks then have a good reference, and new users benefit right away.
- **Your name is only shown if you choose one**, for the leaderboard and the weekly challenge. With a name, your best time of the week is sent for the challenge too. You can go back to anonymous.
- **Setup changes are only shared if you turn that on:** the track, car, class, part, direction and how much it helped. No name and no setup values. Turn it off and everything you shared is removed.
- **Letting someone watch is off until you turn it on.** Your dashboard then goes through GP's server, only while someone is watching. It is not stored, and the names of other drivers are not sent.
- **Do not want to share your own laps?** Click *Do not share my laps* in that message, or *Stop sharing my laps* later under Analysis › Leaderboard. Your laps and name are then removed from the server. After that nothing of your own is sent, only the fastest laps of opponents in your session, without a name. You still get laps of other GP drivers.

## Questions and problems

<details>
<summary>I hear nothing</summary>

Check the speaker icon at the top of GP and your sound settings under Options › Sound. If the engine drowns him out, set the volume above 100%.
</details>

<details>
<summary>I get no braking points or tips on this track</summary>

GP probably has no example lap for this track and class yet. Drive one valid lap, or wait until someone in your session does. See [A new track or car](#a-new-track-or-car-gp-needs-an-example-lap-first).
</details>

<details>
<summary>The overlay does not show</summary>

Set the game to Borderless and switch the overlay on under Options › Overlay.
</details>

<details>
<summary>GP does not change my setup</summary>

He only does that in practice and qualifying, in the garage, and not with a fixed setup. Check Options › Pit stop and fuel: *Setup in practice and qualifying* must be on *Call in and apply*. He needs at least three laps with the same problem.
</details>

<details>
<summary>Can I use CrewChief at the same time?</summary>

Close CrewChief while driving, otherwise two people talk at once. If CrewChief is installed, GP can use the voices from your own installation. They are not included with GP.
</details>

<details>
<summary>GP does not understand me</summary>

Under Options › GP and your voice you choose the languages he listens to. If you say it again in other words, he remembers it.
</details>

Something else? [Ask on Discord](https://discord.gg/cbfCE4XCHq) or [tell us what happened](https://github.com/Nickinatorz/gp-race-engineer/issues/new/choose).

## Roadmap

This is what we want to build. There are no dates yet, and the order can still change.

**First**

- **See your progress.** Your first laps next to your latest ones, corner by corner, with goals and achievements.

**Later**

- **Other sims.** First we make GP really good in Le Mans Ultimate, then we look at other sims.

Missing something? Share it [on Discord](https://discord.gg/cbfCE4XCHq) or [tell us your idea](https://github.com/Nickinatorz/gp-race-engineer/issues/new/choose).

## Support GP

GP is a hobby project and it is free. If it makes you faster, a donation is very welcome: **[Donate with PayPal](https://www.paypal.com/donate/?hosted_button_id=BPNRKXN9J9W6U)**

## About

The screenshots come from the built-in demo. The source code is not public. GP uses parts made by others, see [LICENSES.txt](LICENSES.txt).

GP is not made or endorsed by Studio 397 or Motorsport Games. Le Mans Ultimate is a trademark of its owner.

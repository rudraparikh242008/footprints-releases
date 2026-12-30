# Footprints

Explore the Moon alone, on foot and by rover.

![The home screen: an astronaut on the Moon at night, under the Earth](home.png)

**This is version 2.4.0.** You can explore the Moon freely, on foot and by rover, and walk through your own Moon base. Your suit has limited oxygen, the rover has a battery, and the nights are cold. The story and the rest of the survival parts are still being made.

**[Download it here](https://github.com/rudraparikh242008/footprints-releases/releases)**

## What is in it

- A large piece of the Moon, with mountains shaped from real Moon height data
- A whole day and night in 60 minutes, with the Sun, the Earth and the stars
- An astronaut you see through the visor or from behind, with low gravity and footprints that stay
- A rover to drive, with headlights and wheel tracks
- A Moon base with a covered garage, rooms to walk through, lifts, two landing pads, a nuclear power unit and roads

![An astronaut walking towards a mountain on the Moon](moon.png)

![The rover on the Moon](rover.png)

![The Moon base by day](base.png)

## What is new in 2.4.0

- The rover has a battery, good for about 60 minutes of driving. At night it empties faster, because the cabin must stay warm.
- A beep at 25 % and an alarm at 10 % warn you. When it is empty, the rover rolls to a stop, and its lamps and heating go off.
- The garage charges it in less than a minute. Sunlight charges it slowly while it stands.
- In the dark, frost grows in from the edges of your visor. Heavy frost makes you use more oxygen. The rover, the base and sunlight melt it.

## What was new in 2.3.0

- Your suit holds oxygen for 30 minutes of walking. Running uses it twice as fast.
- You are warned in time: a beep at 25 %, then an alarm, a red light and heavy breathing at 10 %. If you run out, you wake up inside the base.
- The airlock fills your suit while the air comes in. The rover can fill it about 3 times, once its door is shut. Park the rover in the garage to fill its own tanks.
- These are the first sounds in the game. You can change how loud they are in the settings.

## What was new in 2.2.0

- You open and close the airlock's heavy doors by hand. Hold **E** to turn the wheel and push the door. Shut it behind you, wait a moment for the air, then open the next one.
- The doors stay solid while they move, no longer swing through their frames, and wait when you are in the way

## What was new in 2.1.3

- The long curved desks, benches and cupboards in the base are smooth. Before, dark patches flickered along their curves.

## What was new in 2.1.2

- Two strange thin walls of soil behind the base are gone

## What was new in 2.1.1

- Walking and running look natural. The feet slow down before they land, touch the ground heel first and roll off the toes, and the knees bend and stretch smoothly.
- The boots bend at the toes

## What was new in 2.1.0

- The ground, hills, mountains and rocks have real depth, with small stones, dents and rough slopes
- The world is solid. Walls, ceilings, furniture, lamps, road posts and big rocks stop you and the rover, and the tyres roll over small stones.
- You take your spacesuit off inside the base and put it on again before you go out. Inside, you see through your own eyes only.
- The living room is now a crew room with exercise machines like the ones astronauts need in low gravity
- The hands hold the bars when you get in and out of the rover
- The download for Windows is about a third smaller

![The crew room with its exercise machines](inside.png)

## What is not in it yet

- Food and water, the map, the story, music and most sounds
- Working things in the base: the computers, beds, kitchen and other equipment are only there to look at for now.
- Saving. Every start is a new start. Only your settings are kept.

## Keys

| Key | What it does |
| --- | --- |
| Arrow keys and Enter, or the mouse | Choose on the home screen |
| Mouse | Look around |
| W A S D | Walk, or drive |
| Shift | Run |
| Space | Jump, or brake |
| E | Get in or out of the rover, take a lift, put your suit on |
| E (hold) | Open or close an airlock door |
| Q | Take a lift down |
| L | Rover headlights |
| V | See from inside or outside |
| N (hold) | Make time run fast. This is for testing. |
| F11 | Full screen |
| Esc | Settings, credits, home screen, quit |

## Windows (64-bit)

1. Download the `.exe` file and open it. There is nothing to install.
2. Windows may show "Windows protected your PC", because the game has no paid signature. Press **More info**, then **Run anyway**.

The game needs a graphics card or chip that supports Vulkan. If it runs slowly, press **Esc** and choose **Low**.

## Mac

**Version 0.1.0 worked on a Mac. Version 2.4.0 has not been tried on one yet.** If it does not work, the older versions are still on the download page.

1. Download the `.zip` file and open it, then drag Footprints into Applications.
2. Open Footprints. Your Mac says that it cannot check the app, because it has no paid Apple signature. Close that message.
3. Open **System Settings > Privacy & Security**, scroll down and press **Open Anyway**.

## Credits

Made with [Godot Engine](https://godotengine.org/license). Code, 3D models, sounds, the home and loading screens, and writing were made with AI (Claude, by Anthropic).

**Earth**  
NASA Earth Observatory, Blue Marble Next Generation (April 2004).  
Clouds: NASA's Goddard Space Flight Center, Scientific Visualization Studio.  
https://science.nasa.gov/earth/earth-observatory/blue-marble-next-generation/base-topography/  
https://svs.gsfc.nasa.gov/3615  
Changed: made smaller and combined.

**Stars and Milky Way**  
NASA's Goddard Space Flight Center Scientific Visualization Studio, Deep Star  
Maps 2020, by Ernie Wright. https://svs.gsfc.nasa.gov/4851  
The map uses star lists from ESA's Hipparcos and Tycho-2 (Credit: ESA) and  
from Gaia Data Release 2 (ESA/Gaia/DPAC), with help from the Yale Bright Star  
Catalog and UCAC3.  
ESA shares the Hipparcos and Tycho catalogues under CC BY-NC 3.0 IGO:  
https://creativecommons.org/licenses/by-nc/3.0/igo/  
Changed: the brightest stars were picked out and the Milky Way was softened.

**Shape of the mountains**  
SLDEM2015, from the Lunar Orbiter Laser Altimeter team (NASA's Lunar  
Reconnaissance Orbiter) and the Kaguya (SELENE) team (JAXA).  
Barker, M. K., and others (2016), Icarus 273, 346-355.  
https://imbrium.mit.edu/DATA/SLDEM2015/  
Changed: cut out, softened, enlarged and given small craters and rougher slopes.

**Letters on the signs of the base**  
Inter, by The Inter Project Authors. https://rsms.me/inter/  
Licence: SIL Open Font License 1.1. https://openfontlicense.org  
Changed: turned into shapes.

**How the astronaut walks**  
Helwig, N. and Hsiao-Wecksler, E. (2016). Multivariate Gait Data.  
UCI Machine Learning Repository. https://doi.org/10.24432/C5861T  
Licence: CC BY 4.0, https://creativecommons.org/licenses/by/4.0/  
Changed: averaged over 10 people and turned into paths for the feet.

NASA, ESA and JAXA do not endorse this game and had no part in making it.

The full list of credits and licences is in the game: press **Esc**, then **Credits and licences**.

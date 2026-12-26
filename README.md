# Break It, Fix It

Free, open-source simulations to play in a browser. Every machine works perfectly, until you play with it.

![The home page](preview.png)

| Simulation | What goes wrong | What it teaches |
|---|---|---|
| [Lost on Mars](sims/lost-on-mars/index.html) | The rover's wheels slip in the sand and it loses track of where it is | Kalman filters |
| [The Delayed Controller](sims/delayed-controller/index.html) | The drone reacts too late and flips | Feedback and stability |
| [The Uncontrollable Satellite](sims/uncontrollable-satellite/index.html) | The wheels that turn the satellite reach their top speed | Angular momentum |
| [The Dancing Bridge](sims/dancing-bridge/index.html) | A small push at the right rhythm shakes a whole bridge | Resonance and vibration modes |
| [The Blind Robot](sims/blind-robot/index.html) | Small errors bend the robot's map of the cave | Mapping and positioning together (SLAM) |
| [The Broken Robot Arm](sims/broken-robot-arm/index.html) | A healthy arm reaches a position where it cannot move one way | Jacobians and singularities |
| [The Angry Pendulum](sims/angry-pendulum/index.html) | A controller made for small angles meets a big push | Nonlinear motion and LQR control |
| [The Impossible Rotation](sims/impossible-rotation/index.html) | Three rings line up and one direction of rotation disappears | Gimbal lock and quaternions |
| [The Invisible Signal](sims/invisible-signal/index.html) | A signal hides in the noise | Fourier transforms |
| [Chasing a Satellite](sims/chasing-a-satellite/index.html) | Speeding up makes you fall behind | Orbital mechanics |

## Run it

Open `index.html` in a browser. There is nothing to install, and it works offline.

## Publish it with GitHub Pages

1. Create a new public repository on GitHub and add these files to it.
2. Open **Settings**, then **Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then **main** and **/ (root)**.
4. Save. The site appears at `https://<user>.github.io/<repository>/` after a minute or two.

The "See the code on GitHub" link appears by itself once the site is on GitHub Pages.

## Add a simulation

1. Put it in its own folder, as `sims/<name>/index.html`.
2. Add two pictures to `images/`: a background, and the machine on a transparent background.
3. In `index.html`, copy one `<a class="card">` block. Change its link, pictures, title, text and button.
4. In `style.css`, give the card its colors, the way `.valley` does, and give the machine a size and position, the way `.drone` does.

New cards fill the grid by themselves. Add the class `wide` to make a card a two-column poster on large screens. Two of the ten cards are wide so that every row is full.

## Light and dark

The switch on the home page sets light or dark, and the browser remembers it. Eight simulations have both looks and follow it. Lost on Mars and The Uncontrollable Satellite are always dark.

To make a new simulation follow the switch, add `data-follows-theme` to its card. The home page then adds `#theme=light` or `#theme=dark` to its link. The start of `sims/delayed-controller/index.html` shows how to read it.

## How it was made

The concept and specifications for each simulation are the author's. Most of the code was written by AI coding agents under the author's direction.

## License

The home page is under MIT No Attribution (MIT-0), see `LICENSE`. The simulations are also MIT-0, except The Delayed Controller, which is 0BSD. The card pictures come from the simulations' own artwork. The Rubik typeface is under the SIL Open Font License, see `fonts/OFL.txt`.

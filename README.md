# 3d-animation-maker

A Claude skill that turns a description into a 3D animation. You get one HTML file that plays in the browser, rotates when you drag it and exports to video.

No 3D software needed: models are built in code with [Three.js](https://threejs.org).

## Example

[`examples/rocket-orbit.html`](examples/rocket-orbit.html) shows a rocket circling a low-poly planet in a seamless 10-second loop. Download it and open it in a browser.

## Installation

**Claude app or claude.ai:** download [`3d-animation-maker.skill`](https://github.com/kryzento13/3d-animation-maker/raw/main/3d-animation-maker.skill) and upload it where you manage your skills. Your account must allow custom skills.

**Claude Code:** copy `SKILL.md`, `assets` and `examples` to `~/.claude/skills/3d-animation-maker/`.

## Usage

Describe what you want to see, for example:

- "Make a 3D loop of a coffee cup with steam, clay style"
- "Animate a gift box opening, vertical for Instagram"
- "Crea un'animazione 3D del sistema solare"

In the finished page, drag to rotate, double-click to reset the view, and press **Save video** to export one loop.

## Good to know

- The page needs the internet to load Three.js.
- Video is MP4 or WebM depending on the browser, without sound.
- It works best for stylized scenes, not realistic people or animals.

# ORRERY

### A Living Model of Everything

ORRERY is a 3D interactive website that takes you from the solar system to Earth and explores the connection between space, our planet, life, and time.

I wanted to make something that feels different from a normal website. Instead of using the usual sections, cards, and menus, the main navigation is based around scrolling through a 3D environment.

The idea was to make the user feel like they are moving through space and gradually getting closer to Earth.

## What is included

* A 3D solar system with planets and orbital paths
* Interactive planets that can be clicked to view information
* A procedural Earth created using GLSL shaders
* Animated clouds and an atmospheric effect around Earth
* A visual representation of biodiversity hotspots
* A timeline from 1980 to 2026
* A "What If?" section with different temperature scenarios
* Pilot Mode for exploring the 3D scene
* An interactive "Ask Orrery" section
* Field Notes and a few hidden discoveries

## How it works

The website is divided into different stages of the journey:

1. **Cosmic** – Start in the solar system
2. **Home** – Move closer to Earth
3. **Life** – Explore biodiversity
4. **Time** – Move through different years
5. **What If?** – Experiment with different scenarios
6. **Reflection** – Return to the larger cosmic view

The camera movement and transitions are controlled using JavaScript and Three.js.

## Technologies Used

* HTML
* CSS
* JavaScript
* Three.js
* WebGL
* GLSL shaders

Three.js is used for the 3D scene, planets, camera, lighting and interactions. Custom GLSL shaders are used for the Earth, clouds and atmosphere.

## Running the project

The project is a single HTML file, so there is no complicated setup.

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/orrery.git
```

Open the project folder and run `index.html` in a browser.

Using a local server such as VS Code Live Server is recommended.

## Live Website

[Open ORRERY](https://chinmayi278.github.io/orrery/  )

## About the Project

I built ORRERY for the 3D Websites Hackathon.

The main goal was not to build a website with a lot of information, but to experiment with how much of a story could be created through 3D visuals, camera movement, scrolling and interaction.

Some of the biodiversity and climate visualizations are intentionally stylized and are meant to communicate an idea rather than represent live scientific data.

## Credits

Three.js was used as the 3D rendering library.

Fonts used:

* Fraunces
* Inter

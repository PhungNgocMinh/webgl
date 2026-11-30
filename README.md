# WebGL Showcase

Static web page source for the **WebGL** showcase page (`phungngocminh.github.io/webgl`) of my personal website, built with HTML, CSS, Bootstrap 5, WebGL/Three.js, Prism.js, and Vanta.js.

<img width="1260" height="700" alt="image" src="https://github.com/user-attachments/assets/6a1a7723-02b8-47e1-8c8e-627126a98728" />

## Overview
An educational showcase page presenting third-party WebGL demos alongside their source code blocks for coursework reference. It combines Bootstrap layout and accordion components with an animated Vanta.NET background, custom CSS styling, and syntax-highlighted code previews.

## Features & Structure
- **Interactive Demos & Code Blocks:** Collapsible Bootstrap accordion panels featuring four demos with accompanying Prism.js code listings:
  - **Interactive Rotatable Cube:** Drag-rotatable WebGL cube with custom vertex/fragment shaders and lighting (credit: Edward)[cite: 9].
  - **Dream Workspace:** Three.js `GLTFLoader` diorama with `OrbitControls` and baked texture loading (credit: Ricardo Oliva Alonso)[cite: 9].
  - **Happy Canvas:** Animated fragment-shader canvas rendered over a full-viewport quad (credit: Greggman)[cite: 9].
  - **Bouncy Spinning Square:** WebGL2 spinning, bouncing color-interpolated quad using a transformation matrix (credit: Scott Smitelli)[cite: 9].
- **Visual & UI Styling:** Vanta.NET background on `#background`, fixed top Bootstrap navbar (`Home`, `Aquarium`, `Career ladder`, and `Stuff`), frosted `.blur` surfaces, and `mojangles` webfont styling[cite: 8, 9].

## Local Preview
To run and inspect the page locally:
1. Clone the repository:
   ```bash
   git clone [https://github.com/PhungNgocMinh/webgl.git](https://github.com/PhungNgocMinh/webgl.git)

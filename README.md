# Nadav's Cube · Rubik's Cube Solving Guide

A step-by-step Rubik's cube guide for Nadav, in Hebrew. It follows the 7-stage beginner's method, broken into 15 small steps so every step feels doable.

▶ [Play it live](https://dzreut.github.io/nadav-cube/) on a phone, tablet or computer.

## Features

- **Seven stages, fifteen small steps:** white cross (daisy first), white corners, middle layer, yellow cross, yellow edges, placing the yellow corners, twisting the yellow corners
- **Read first, then look:** each step opens with short written instructions. A button reveals a 3D picture of how the cube should look, with the important stickers highlighted
- **Self-check:** "Yes, keep going" or "Not yet, I need help". The help button opens a fix-it tip and a word of encouragement
- **Moves explained in plain Hebrew:** every algorithm is shown as move chips (R U R' U'…), with a one-line explanation of each move
- **Photos of all six faces:** at the start, Nadav photographs each face of the scrambled cube into a cube-net layout (top, bottom, front, back, left, right). At the end the six photos appear next to a photo of the solved cube. A photo can also be taken at any step to compare with the picture
- **Confidence milestones:** celebrations after the first layer, the second layer and the final solve
- Progress is saved on the device

## How it's built

- Plain HTML, CSS and JavaScript in a single page, with no frameworks or build step
- Cube pictures drawn as inline SVG (isometric 3D view and flat face view)
- Camera through a standard file input (`capture="environment"`)
- localStorage for saving progress
- Hosted on GitHub Pages
- Built with AI-assisted development (Claude)

# Sword Generation and Rendering Pipeline

This document details the complete process of how a unique sword is generated, processed, and rendered into the 3D scene for the player to use. The pipeline involves AI image generation, client-side image processing, and integration into the Three.js scene graph.

## 1. Initiating Sword Generation

The sword creation process is initiated in two primary ways:

1.  **Initial Load:** When the application first starts, the `generateNewSword` function is called automatically to provide the player with their first weapon.
2.  **Player-Driven:** The player can trigger `generateNewSword` at any time from the inventory menu by clicking the "Generate New Sword" button.

In both cases, a loading screen is displayed to inform the player that the AI is working.

## 2. AI-Powered Sword Image Creation

The core of the unique sword design comes from a call to an AI image generation model.

### The Prompt

A highly specific and detailed prompt is sent to the `websim.imageGen` service. The goal is not just to create a cool-looking sword, but to create an image that is easy for our code to process automatically.

Here is the prompt used:


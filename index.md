# AI Learns to Hide Objects from Sound by Arranging Tiny Cylinders

<p align="center">
Austin Oo, Tharun Vaithya Devaraj, Sathish Kumar Arumugam, Sophia Thein, Suriya
Shanmugam, Shreyas Ramanna, Feruza Amirkulova
</p>

<p align="center">
Mechanical Engineering Department, San José State University, USA
</p>

<p align="center">
Email Address: feruza.amirkulova@sjsu.edu
</p>

---

## Details

Sonar finds submarines the way a flashlight finds a mirror: sound bounces off the object and returns to the listener. Engineers at San José State University have trained artificial intelligence (AI) to design an "acoustic cloak" that steers sound around an object, so in simulations the object scatters far less sound than it would on its own.
The cloak is a ring of small cylinders placed in water around the object. Sound bounces between the cylinders as well as off the object, so moving or resizing one cylinder changes the scattering from all of them. Trying every arrangement by hand is impossible.
The team used reinforcement learning, a type of AI that learns by practice, much like a person learning a video game. The AI adjusts the position and size of each cylinder, then receives a score based on how much sound the arrangement scatters. The researchers compared three learning methods with a traditional optimizer.

<img src="static/images/animation.gif" alt="Description" style="display: block; margin: 0 auto; width: 500px; height: auto;">

To handle more cylinders, the team is taking two steps. First, they are developing a way to give the AI the exact formulas the traditional optimizer already uses, so it no longer has to estimate them by trial and error. Second, they plan to tune the AI's neural network, the layered system of simple calculating units that makes its decisions, by testing how many layers and how many units per layer work best. The approach could later extend to three dimensions and to other devices, such as lenses that focus sound, sound diffusers, and vibration absorbers.
This work was supported by the National Science Foundation (award 2430291).


<video width="640" height="360" controls>
  <source src="static/videos/video1.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

---



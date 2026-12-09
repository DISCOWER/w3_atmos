---
title: ATMOS in the Wild
author: Pedro Roque
date: 2022-02-04
order_no: 0
category: Jekyll
layout: post
---
<style>
.logo-track-wrap {
  overflow: hidden;
  width: 100%;
  margin: 0 0 30px;
  /* fade edges */
  -webkit-mask-image: linear-gradient(to right, transparent 0%, black 8%, black 92%, transparent 100%);
  mask-image: linear-gradient(to right, transparent 0%, black 8%, black 92%, transparent 100%);
}

.logo-track {
  display: flex;
  width: max-content;
  animation: logo-scroll 20s linear infinite;
}

.logo-track:hover {
  animation-play-state: paused;
}

@keyframes logo-scroll {
  0%   { transform: translateX(0); }
  100% { transform: translateX(-50%); }
}

.logo-item {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 80px;
  width: 160px;
  padding: 10px 20px;
  flex-shrink: 0;
}

.logo-item img {
  max-height: 60px;
  max-width: 120px;
  width: auto;
  height: auto;
  object-fit: contain;
  /* opacity: 0.7; */
  transition: opacity 0.2s;
}

.logo-item img:hover {
  opacity: 1;
}
</style>

<!--
  Items are duplicated so the loop is seamless.
  animation translates by -50% (one full set), then snaps back to 0.
-->
<div class="logo-track-wrap">
  <div class="logo-track">
    <!-- original set -->
    <div class="logo-item"><img src="/assets/universities/ist-ul.png" alt="IST"></div>
    <div class="logo-item"><img src="/assets/universities/ulux.png"  alt="ULUX"></div>
    <div class="logo-item"><img src="/assets/universities/kth.png"   alt="KTH"></div>
    <div class="logo-item"><img src="/assets/universities/usc.png"   alt="USC"></div>
    <div class="logo-item"><img src="/assets/universities/nyu.png"   alt="NYU"></div>
    <div class="logo-item"><img src="/assets/universities/mit.png"   alt="MIT"></div>
    <div class="logo-item"><img src="/assets/universities/uiuc.webp" alt="UIUC"></div>
    <div class="logo-item"><img src="/assets/universities/icarus.svg" alt="Icarus"></div>
    <!-- duplicate set for seamless loop -->
    <div class="logo-item"><img src="/assets/universities/ist-ul.png" alt="IST"></div>
    <div class="logo-item"><img src="/assets/universities/ulux.png"  alt="ULUX"></div>
    <div class="logo-item"><img src="/assets/universities/kth.png"   alt="KTH"></div>
    <div class="logo-item"><img src="/assets/universities/usc.png"   alt="USC"></div>
    <div class="logo-item"><img src="/assets/universities/nyu.png"   alt="NYU"></div>
    <div class="logo-item"><img src="/assets/universities/mit.png"   alt="MIT"></div>
    <div class="logo-item"><img src="/assets/universities/uiuc.webp" alt="UIUC"></div>
    <div class="logo-item"><img src="/assets/universities/icarus.svg" alt="Icarus"></div>
  </div>
</div>

<div style="height: 30px;"></div>

This page showcases research groups and projects using ATMOS or PX4Space, along with examples of the platforms they use or are developing.

## KTH Royal Institute of Technology
At the [KTH Space Robotics Laboratory](https://www.kth.se/en/sci/centra/rymdcenter/rymdteknik/rymdrobotiklabbet-1.1387635), ATMOS is used for ground-based space robotics and spacecraft autonomy research. ATMOS was developed here through the [DISCOWER](https://discower.io) project.

<script type="module" src="https://unpkg.com/@google/model-viewer/dist/model-viewer.min.js"></script>
<style>
.kth-platform-showcase {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
  gap: 16px;
  align-items: center;
  margin: 16px 0 30px;
}

.kth-platform-showcase figure {
  margin: 0;
}

.kth-platform-showcase img {
  display: block;
  width: 100%;
  height: 350px;
  object-fit: cover;
}

.kth-platform-showcase model-viewer {
  display: block;
  width: 100%;
  height: 350px;
  background-color: var(--background-color, #ffffff);
}

@media (max-width: 760px) {
  .kth-platform-showcase {
    grid-template-columns: 1fr;
  }

  .kth-platform-showcase img {
    height: auto;
    aspect-ratio: 4 / 3;
    object-fit: contain;
  }

  .kth-platform-showcase model-viewer {
    height: auto;
    aspect-ratio: 4 / 3;
  }
}
</style>

<div class="kth-platform-showcase">
  <figure>
    <img src="/assets/images/Three_ATMOS_at_SRL.jpg" alt="Three ATMOS free-flyers at the KTH Space Robotics Laboratory" loading="lazy">
  </figure>
  <model-viewer src="/3D/full_assy_pegboard_wild.glb"
                alt="Interactive 3D model of an ATMOS free-flyer"
                ar
                auto-rotate
                camera-controls
                shadow-intensity="1">
  </model-viewer>
</div>

## University of Southern California
The Laboratory for Autonomous Systems in Exploration and Robotics (LASER) at USC, led by [Keenan Albee](https://albee.github.io), plans to use ATMOS for multi-agent control research.

<script type="module" src="https://unpkg.com/@google/model-viewer/dist/model-viewer.min.js"></script>
<model-viewer src="/3D/full_assy.glb" 
              alt="A 3D model" 
              ar 
              auto-rotate 
              camera-controls 
              shadow-intensity="1">
</model-viewer>

<style>
model-viewer { width: 100%; height: 350px; background-color: var(background-color, #ffffff); }
</style>

## New York University
The Riviere Robot Lab (RRL) at NYU, led by [Ben Riviere](https://sites.google.com/view/riviere-robot-lab/home), plans to use ATMOS for research on multi-agent control and artificial intelligence.

<script type="module" src="https://unpkg.com/@google/model-viewer/dist/model-viewer.min.js"></script>
<model-viewer src="/3D/full_assy.glb" 
              alt="A 3D model" 
              ar 
              auto-rotate 
              camera-controls 
              shadow-intensity="1">
</model-viewer>

<style>
model-viewer { width: 100%; height: 350px; background-color: var(background-color, #ffffff); }
</style>

## Massachusetts Institute of Technology
MIT's [Astrodynamics, Space Robotics, and Controls Lab (ARCLab)](https://aeroastro.mit.edu/arclab/), led by [Richard Linares](https://aeroastro.mit.edu/people/richard-linares/), plans to use ATMOS for astrodynamics and control research.

<script type="module" src="https://unpkg.com/@google/model-viewer/dist/model-viewer.min.js"></script>
<model-viewer src="/3D/full_assy.glb" 
              alt="A 3D model" 
              ar 
              auto-rotate 
              camera-controls 
              shadow-intensity="1">
</model-viewer>

<style>
model-viewer { width: 100%; height: 350px; background-color: var(background-color, #ffffff); }
</style>

## University of Illinois Urbana-Champaign
The [Space Sustainability and Autonomy Lab (SSA Lab)](https://lab.minduliw.com) at UIUC, led by [Minduli Wijayatunga](https://www.minduliw.com/), plans to use ATMOS to develop intelligent and safe autonomy for space operations.

<script type="module" src="https://unpkg.com/@google/model-viewer/dist/model-viewer.min.js"></script>
<model-viewer src="/3D/full_assy.glb" 
              alt="A 3D model" 
              ar 
              auto-rotate 
              camera-controls 
              shadow-intensity="1">
</model-viewer>

<style>
model-viewer { width: 100%; height: 350px; background-color: var(background-color, #ffffff); }
</style>


## Icarus Robotics
At [Icarus Robotics](https://www.icarusrobotics.com/), the ATMOS base serves as a test platform for microgravity robotics, helping simulate the dynamics of the Icarus free-flyer. The model below shows the platform used by Icarus.

<script type="module" src="https://unpkg.com/@google/model-viewer/dist/model-viewer.min.js"></script>
<model-viewer src="/assets/universities/icarus.glb" 
              alt="A 3D model" 
              ar 
              auto-rotate 
              camera-controls 
              shadow-intensity="1">
</model-viewer>

<style>
model-viewer { width: 100%; height: 350px; background-color: var(background-color, #ffffff); }
</style>

## Instituto Superior Técnico - University of Lisbon
At the Institute for Systems and Robotics at Instituto Superior Técnico, the Space Cobot team, led by [Rodrigo Ventura](https://wp.isr.tecnico.ulisboa.pt/rventura/), uses PX4Space on its [Space Cobot](https://space-cobot.isr.tecnico.ulisboa.pt/) free-flyer.

<script type="module" src="https://unpkg.com/@google/model-viewer/dist/model-viewer.min.js"></script>
<model-viewer src="/assets/universities/Space Cobot.glb" 
              alt="A 3D model" 
              ar 
              auto-rotate 
              camera-controls
              camera-orbit="45deg 30deg 4m"
              shadow-intensity="1">
</model-viewer>

<style>
model-viewer { width: 100%; height: 350px; background-color: var(background-color, #ffffff); }
</style>

## University of Luxembourg
At the University of Luxembourg's Interdisciplinary Centre for Security, Reliability and Trust (SnT), the [SpaceR group](https://wwwen.uni.lu/snt/research/space_research_group), led by [Miguel Olivares Mendez](https://www.uni.lu/snt-en/people/miguel-angel-olivares-mendez/), is using modified ATMOS free-flyers for microgravity research.

<script type="module" src="https://unpkg.com/@google/model-viewer/dist/model-viewer.min.js"></script>
<model-viewer src="/assets/universities/ULXv2.glb" 
              alt="University of Luxembourg Platform" 
              ar 
              auto-rotate 
              camera-controls
              camera-orbit="10deg 60deg 2m"
              shadow-intensity="1">
</model-viewer>

<style>
model-viewer { width: 100%; height: 350px; background-color: var(background-color, #ffffff); }
</style>

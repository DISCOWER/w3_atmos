---
layout: home
title: ATMOS
permalink: /
---

Welcome to the ATMOS documentation page. 

ATMOS (Autonomy Testbed for Multi-purpose Orbiting Systems) is a free-flyer platform developed at the KTH Space Robotics Laboratory by [DISCOWER](https://discower.io) for ground-based research and testing in space robotics. It combines an air-bearing support system for frictionless motion, a modular actuation plate, and a payload support system for experiments.


<html>
<script type="module" src="https://unpkg.com/@google/model-viewer/dist/model-viewer.min.js"></script>
<model-viewer src="/3D/full_assy_pegboard.glb" 
              alt="A 3D model" 
              ar 
              auto-rotate 
              camera-controls 
              shadow-intensity="1">
</model-viewer>
<style>
    model-viewer {
        width: 100%;
        height: 500px;
        background-color: var(background-color, #ffffff);
    }
</style>
</html>

The model above shows the default ATMOS platform. This site provides assembly and setup guides for the free-flyer, including its modular actuation plates and payload bays.

ATMOS is an open-source project that aims to make developing and testing space autonomy more affordable, faster, and easier. If you have built an ATMOS-based platform or developed a modification or addition, we encourage you to share it with the community. See [Contribute](/misc_pages/contribute/) to find out how.

<!-- > ##### ATMOS in Augmented Reality
>
> Visualizing this website on Android allows you to see ATMOS in Augmented Reality. Just click the AR button on the 3D model above!
{: .block-tip } -->

### Latest update

{% assign changelog_entries = site.data.changelog | sort: "date" | reverse %}
{% assign latest_changelog_entry = changelog_entries | first %}
<ul>
{% include changelog-entry.html entry=latest_changelog_entry %}
</ul>

[See the full changelog](/misc_pages/changelog/).

## Citing this work

The work is published in [IEEE Transactions on Field Robotics](https://ieeexplore.ieee.org/document/11245595). A preprint is also available on [arXiv](https://arxiv.org/abs/2501.16973). If you use ATMOS in your research, please consider citing:

```bibtex
@ARTICLE{11245595,
  author={Roque, Pedro and Phodapol, Sujet and Krantz, Elias and Lim, Jaeyoung and Verhagen, Joris and Jiang, Frank J. and Dörner, David and Mao, Huina and Tibert, Gunnar and Siegwart, Roland and Stenius, Ivan and Tumova, Jana and Fuglesang, Christer and Dimarogonas, Dimos V.},
  journal={IEEE Transactions on Field Robotics}, 
  title={Toward Open-Source and Modular Space Systems With {ATMOS}}, 
  year={2026},
  volume={3},
  number={},
  pages={141-161},
  keywords={Space vehicles;Robots;Hardware;Floors;Testing;Aerospace electronics;Attitude control;Orbits;MATLAB;Propulsion;Multirobot systems;orbital robotics},
  doi={10.1109/TFR.2025.3632772}}
```
<html>
<iframe src="https://drive.google.com/file/d/1IQ3zcbxwNgNY_v_4YbrNEkiCZEV_he8L/preview" width="100%" height="435" allow="autoplay"></iframe>
</html>
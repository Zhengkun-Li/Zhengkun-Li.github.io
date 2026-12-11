---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<span class='anchor' id='about-me'></span>

# Physical AI for Field Autonomy, Perception, and Sensing

<span class='anchor' id='interests'></span>

<div class="tag-row">
  <span class="tag">Autonomy</span>
  <span class="tag">Perception</span>
  <span class="tag">Sensing</span>
  <span class="tag">Real2Sim</span>
  <span class="tag">Closed-loop simulation</span>
  <span class="tag">Imitation learning</span>
</div>

I am a founding robotic engineer at <a href='https://www.tricrobotics.com/'>TRIC Robotics</a>, focused on autonomy, perception, and sensing for a production field-robot fleet, and on international supply chain and manufacturing. The same software is tested in simulation before it goes back to the vehicle. The fleet is 15 robots on 1,500+ acres. The safety monitor owns the stop. A learned policy does not replace it.

Before that, with <a href='https://scholar.google.com/citations?user=3A9RLWwAAAAJ&hl=en'>Dr. Changying Li</a> in the <a href='https://uflbsail.net/'>BSAIL Research Group</a>, I focused on agricultural robotics, automation, and deep-learning perception.

<span class='anchor' id='education'></span>

# 📖 Educations
- *2024.12* — M.S., Agricultural and Biological Engineering, University of Florida, Gainesville, USA
- *2023.01 – 2024.12* — Ph.D. Student, Agricultural and Biological Engineering, University of Florida, Gainesville, USA
- *2021.08 – 2022.12* — Ph.D. Student, Electrical and Computer Engineering, University of Georgia, Athens, USA
- *2016.09 – 2020.06* — B.Eng., Mechanical Engineering, Northwest A&F University, Yangling, China

<span class='anchor' id='news'></span>

# 🔥 News

- *2025.07* 🎉 <a href='https://www.tricrobotics.com/'>TRIC Robotics</a> raised a $5.5M seed round led by Version One Ventures.
- *2025.07* 🎉 New publication <a href='https://www.sciencedirect.com/science/article/pii/S2772375525003867'>"Plot-scale peanut yield estimation using a phenotyping robot and transformer-based image analysis"</a> published in *Smart Agricultural Technology*.
- *2025.03* 🎉 New publication <a href='https://www.sciencedirect.com/science/article/pii/S2772375525001431'>"Visual navigation and crop mapping of a phenotyping robot MARS-PhenoBot in simulation"</a> published in *Smart Agricultural Technology*.
- *2025.02* 🎉 New publication <a href='https://www.sciencedirect.com/science/article/pii/S0168169925001632'>"Robotic blueberry phenotyping using customized BerryNet"</a> published in *Computers and Electronics in Agriculture*.
- *2025.01* 👨‍💻 Joined <a href='https://www.tricrobotics.com/'>TRIC Robotics</a> as robotic engineer for robotic pest and disease control.

<span class='anchor' id='projects'></span>

# Recent Projects

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">2025–Present</div><a href="/project/commercial-autonomy/"><img src="/project/commercial_autonomy/images/title.jpg" alt="Commercial Robotic Autonomy: night field robot, perception, and a field digital twin"></a></div></div>
<div class='paper-box-text' markdown="1">

[Commercial Robotic Autonomy](/project/commercial-autonomy/)

**Zhengkun Li**, TRIC Robotics

<div class="tag-row">
  <span class="tag">15 robots</span>
  <span class="tag">1,500+ acres</span>
</div>

- **Production autonomy.** Perception, navigation, and mission execution on robots that already run commercial nights.
- **Fleet.** 15 robots, unattended, from Santa Maria to Oxnard.
- **Scale.** 1,500+ acres. The job, the zone, and the path are the operating contract.
- **Validation.** The build on the vehicle is the build exercised in the field digital twin.

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">2026</div><a href="/project/field-simulation/"><img src="/project/field_simulation/images/title.jpg" alt="Physical AI for Field Autonomy: Real2Sim and Sim2Real between the field robot and Isaac Sim"></a></div></div>
<div class='paper-box-text' markdown="1">

[Physical AI for Field Autonomy](/project/field-simulation/)

**Zhengkun Li**, TRIC Robotics

<div class="tag-row">
  <span class="tag">Real2Sim</span>
  <span class="tag">Isaac Sim</span>
  <span class="tag">ROS 2</span>
  <span class="tag">Replicator</span>
  <span class="tag">Cosmos Transfer</span>
</div>

- **Real2Sim.** A drone surface model and orthophoto become a locked scene. Furrow-floor height drives the wheels. The canopy is visual.
- **Isaac Sim · ROS 2.** The production navigation stack stays in the loop. Scene geometry is held fixed, so a regression stays comparable.
- **Replicator.** Synthetic RGB, depth, and labels are generated on that same scene.
- **Cosmos Transfer.** Appearance transfer is running. A frame is kept only when it matches depth and masks. The held-out vehicle check is next.

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">2026</div><a href="/project/xlerobot/"><img src="/project/xlerobot/images/cover.jpg" alt="Home robotics lab and a close view of the XLeRobot SO-101 arms"></a></div></div>
<div class='paper-box-text' markdown="1">

[XLeRobot \| Robot Learning for Manipulation](/project/xlerobot/)

**Zhengkun Li** · Independent robotics project

<div class="tag-row">
  <span class="tag">Imitation Learning</span>
  <span class="tag">Policy Training</span>
  <span class="tag">Sim-to-Real</span>
</div>

- **Hardware evaluation.** Imitation-learning policies from teleoperated demonstrations, tested on physical SO-101 arms: picking different fruit, and harvesting strawberries.
- **Demonstration collection.** LeRobot leader–follower. Joint states and wrist and overhead RGB are recorded on one timestep.
- **NVIDIA Isaac.** Reference workflow for the LeRobot dataset, the imitation-learning model, and the policy, before and alongside the real hardware.

</div>
</div>

# Academic Research

Papers stay on the page. They are no longer the first thing a visitor sees.

{% include academic_projects.md %}

<span class='anchor' id='skills'></span>

# Technical Skills

- **Real2Sim:** drone surface models, orthophotos, furrow-floor ground, locked field geometry
- **Closed-loop simulation:** Isaac Sim, ROS 2 navigation in the loop, fixed-geometry regression
- **Synthetic perception:** Replicator, RGB-D, semantic labels, automatic annotation
- **Appearance transfer:** Cosmos Transfer, alignment against depth and masks, held-out vehicle check
- **Field autonomy:** navigation, mission execution, safety monitoring, system integration
- **Software:** Python, Linux, robot bring-up and field debugging
- **Manipulation learning:** LeRobot, SO-101 leader–follower, imitation learning, NVIDIA Isaac sim-to-real

{% include record.md %}

---
layout: page
title: Robotic Chicken
description: Bio-inspired bipedal robot exploring ankle stiffness and running speed
img: assets/img/robotic_chicken/robot_chicken.jpg
importance: 5
category: work
---

Bio-Inspired Robotics - MIT 2.740

<div class="row justify-content-center">
    <div class="col-sm-12 mt-3 mt-md-0 text-center">
        <!-- YouTube video embed -->
        <iframe width="560" height="315" style="max-width: 100%;"
                src="https://www.youtube.com/embed/9anURmOikMo"
                title="Robotic Chicken Demo"
                frameborder="0"
                allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
                allowfullscreen>
        </iframe>
    </div>
</div>

The robotic chicken was designed to emulate bipedal walking and explore how ankle stiffness impacts gait.

<div class="row justify-content-center">
    <div class="col-sm-10 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/robotic_chicken/hero.jpg" title="Robotic Chicken" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Robotic chicken mounted on a linear rail with a counterweight
</div>

The robot is attached to a metal arm that slides along an overhead rail and pivots so the robot can bounce up and down as it runs. A counterweight is attached on the other end of the arm to balance its weight, allowing the legs to step and push off freely.

This project was completed for MIT Mechanical Engineering class 2.740 Bio-Inspired Robotics, taught by Professor Sangbae Kim.

Team: Jadal Williams, Erik Ballesteros, and Roberto Bolli Jr.

Animals walk in different ways. Animals such as birds and cats walk on their toes. This method is called digitigrade locomotion, which lets them move fast but makes the animal less stable. Humans on the other hand walk with plantigrade locomotion moving heel to toe, which is more stable but slower. Our goal for this project was to see how ankle stiffness affects how fast a pair of 3-DOF robotic legs can run. We used rubber bands as tunable ankle springs and an impedance controller running on Mbed motor controllers.

We first modeled and simulated the legs following a circular foot path, with the two legs 180° out of phase. Then we swept various ankle stiffness values to see how it changed the gait.

<div class="row justify-content-center">
    <div class="col-sm-10 mt-3 mt-md-0">
        <video autoplay loop muted playsinline aria-label="Robotic chicken gait simulation" class="img-fluid rounded z-depth-1" style="display: block; width: 100%;">
            <source src="{{ '/assets/video/robotic_chicken/sim.mp4' | relative_url }}" type="video/mp4">
        </video>
    </div>
</div>
<div class="caption">
    Simulated gait with passive spring-damper ankles
</div>

We then built the physical robot and ran it on a rail fixture, changing the number of rubber bands, where they attached on the foot (height of rubber band connection), and the foot trajectory.

<div class="row justify-content-center">
    <div class="col-sm-8 mt-3 mt-md-0">
        <video autoplay loop muted playsinline aria-label="Robotic chicken running" class="img-fluid rounded z-depth-1" style="display: block; width: 100%;">
            <source src="{{ '/assets/video/robotic_chicken/run1.mp4' | relative_url }}" type="video/mp4">
        </video>
    </div>
</div>

<div class="row justify-content-center">
    <div class="col-sm-8 mt-3">
        <video autoplay loop muted playsinline aria-label="Robotic chicken running on the rail" class="img-fluid rounded z-depth-1" style="display: block; width: 100%;">
            <source src="{{ '/assets/video/robotic_chicken/run2.mp4' | relative_url }}" type="video/mp4">
        </video>
    </div>
</div>
<div class="caption">
    Robotic chicken running on the test rail
</div>

We found that the best ankle stiffness depends heavily on the gait parameters. Adding rubber bands to the ankle made the robot faster than the fixed-foot control, which topped out at about 0.14 m/s. With rubber bands, the robot ran at speeds upwards of 0.2 m/s, with a best of about 0.26 m/s.

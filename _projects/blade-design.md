---
layout: project
title: "Blade Design Project"
semester: "Fall 2026"
course: "MAE 4272"
description: "Design and wind-tunnel testing of a small fixed-speed wind turbine rotor."
image: "/assets/images/blade-design/blade-cad.png"
imagealt: "Two CAD views of the tapered turbine blade showing a 5.982-inch blade length and 1.343-inch axial depth."
image_caption: "Final blade CAD. The 5.982-inch blade length and 1.343-inch axial depth met the course limits."
---

## Project overview

Our team designed, 3D-printed, and tested a three-blade wind turbine rotor for Cornell’s Big Blue wind tunnel. The goal was to maximize average shaft power at a fixed **1,250 rpm** across a prescribed wind-speed distribution. The blades had to fit a shared hub and meet dimensional, speed, and brake-torque limits.

## Design process

We sized the taper and twist of a NACA 6409 airfoil and used a blade-element momentum model to predict rotor performance. Across three CAD iterations, we thickened the trailing edge so it could be printed, increased the root’s contact area with the hub, and added a fillet to reduce stress at the joint.

## Wind-tunnel testing and results

At each wind speed, we stepped up the load on a magnetic particle brake and used measured rotor speed and calibrated brake torque to calculate shaft power. The rotor met the hardware limits and delivered **0.85 W at 5.21 m/s**, compared with **2.2 W predicted**. We estimated **0.54–0.66 W** across the prescribed wind distribution, below the **1.49 W** model target. Reduced lift at low Reynolds numbers was our leading explanation. For the next iteration, we would select an airfoil using data at the blade’s operating scale and repeat the tests with a consistent setup.

<figure class="figure d-block" style="margin: 1.5rem 0;">
  <img
    src="{{ '/assets/images/blade-design/wind-tunnel-test.jpg' | relative_url }}"
    alt="The spinning rotor and its support stand inside the wind tunnel’s transparent test section."
    width="512"
    height="910"
    style="width: 100%; max-width: 300px; height: auto;"
  />
  <figcaption class="figure-caption">The assembled rotor running in Cornell’s Big Blue wind tunnel. Still from the test video.</figcaption>
</figure>

<figure class="figure d-block" style="margin: 1.5rem 0;">
  <img
    src="{{ '/assets/images/blade-design/shaft-power.png' | relative_url }}"
    alt="Plot of shaft power versus wind speed at 1,250 rpm. At the design wind speed, the measured point is 0.85 W and the model prediction is 2.2 W."
    width="1800"
    height="1080"
    style="max-width: 100%; height: auto;"
  />
  <figcaption class="figure-caption">Shaft power at 1,250 rpm. Markers show measurements and the model prediction. The dashed line interpolates between the first session’s measurements and extrapolates above 5.5 m/s.</figcaption>
</figure>

## My contribution

I co-authored our team’s final report, which documents the blade design, the wind-tunnel tests, and the difference between predicted and measured power.

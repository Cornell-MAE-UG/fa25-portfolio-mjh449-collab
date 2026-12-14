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

For MAE 4272, our team was asked to design and 3D-print three blades for a small wind turbine, then test the assembled rotor in Cornell’s Big Blue wind tunnel. The assignment modeled a turbine that holds one rotor speed as the wind changes. Our goal was to maximize the average mechanical power delivered to the shaft at 1,250 rpm, weighted by how often each wind speed occurs in the specified wind distribution. Each blade had to fit a shared hub, stay within a 6-inch length limit and 2-inch axial clearance, and keep the rig within its speed and brake-torque limits.

## Design process

We used a NACA 6409 airfoil and varied the blade width and twist from root to tip to suit the airflow at each section. We used a blade-element momentum model to predict shaft power. Across three CAD iterations, we thickened the trailing edge for 3D printing, increased the root’s contact area with the hub, and rounded the inside corner at the joint to reduce stress.

## Wind-tunnel testing and results

In two wind-tunnel sessions, we increased the current to a magnetic particle brake in steps at each wind speed. We recorded wind speed, rotor speed, and brake current, then used the brake calibration to convert current to torque and calculate shaft power. We interpolated power at 1,250 rpm and weighted it across the specified wind distribution. The rotor met the hardware limits and delivered 0.85 W at 5.21 m/s, compared with 2.2 W predicted. Estimated average power was 0.54–0.66 W versus 1.49 W predicted. Reduced lift at the blades’ low Reynolds numbers was our leading explanation.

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

I worked on the aerodynamic theory behind our blade design and helped develop the wind-tunnel test procedure. I also ran tests on the blades and recorded the data our team used to evaluate rotor performance.

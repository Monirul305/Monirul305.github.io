---
layout: page
title: Autonomous Bin Robot
description: >
  A compact, fully autonomous robot that takes a household's wheelie bin to the kerb
  the evening before collection, and brings it back afterwards. Lidar map
  localisation fused with RTK GNSS; ROS 2 autonomy stack being developed in Gazebo
  simulation. Design complete; manufacturing in progress (2026).
img: assets/img/projects/bin_robot/hero.jpg
importance: 2.5
category: professional
---

{% include figure.liquid path=page.img class="project-hero-img rounded z-depth-1" alt="A compact white robot with a dark lower body, a lidar and antenna on top, and a steered front wheel." %}
<p class="text-center mt-1"><small class="text-muted">Renders of the completed design; manufacturing is in progress.</small></p>

**A compact autonomous robot that takes a household's wheelie bin to the kerb the evening before collection, and brings it back afterwards.**

### The problem

Taking the bins out is a small chore that becomes a real problem for many people: older or less mobile residents, people who are away, long driveways, and bad weather. A full 96-gallon cart is heavy and awkward. It has to go out on the right evening every week, in any weather, and come back after collection.

The robot has to:

- take the cart out the evening before collection, following the local placement rules;
- use a primary kerb spot, or a backup spot if the primary one is blocked;
- return to a dock in the garage (garage-door integration is planned);
- bring the cart back after collection;
- detect obstacles, show lights and send alerts, stop safely, and allow manual recovery;
- work in wet and freezing weather, over trips of up to about 30 m (100 ft) each way;
- handle standard 64- to 96-gallon wheeled carts.

### How it works

<div class="row mt-3 mb-2 justify-content-center">
  <div class="col-sm-10">
    {% include figure.liquid path="assets/img/projects/bin_robot/carry.jpg" class="img-fluid rounded z-depth-1" alt="The robot towing a green 96-gallon wheeled cart that leans back onto its rear cradle, with the straddle legs swung out beside it." %}
    <p class="text-center mt-1"><small class="text-muted">Towing a standard 96-gallon cart: the cart tips back onto the robot and rolls on its own wheels.</small></p>
  </div>
</div>

1. **Line up.** The robot backs up to the cart's handle side.
2. **Lift the mast.** A mast hinged at the robot's rear swings up.
3. **Hook the handle.** A gripper slides up the mast to the handle. As a deliberate safety sequence, it only moves once the mast has lifted past a set angle.
4. **Tip and straddle.** The cart tips back about 40° and rests on a padded cradle. Two straddle legs, folded flat along the robot's sides while driving, swing back about 180°. They spread a little outward and rest on the ground on either side of the cart.
5. **Tow.** The robot drives off with the cart rolling on its own wheels. It tows the cart rather than lifting it.
6. **Set down.** At the kerb the sequence runs in reverse: the legs fold, the cart stands upright, and the mast stows under its lid.

<div class="row mt-3 mb-2 justify-content-center">
  <div class="col-sm-12">
    {% include figure.liquid path="assets/img/projects/bin_robot/mechanism.png" class="img-fluid rounded z-depth-1" alt="Labelled side view: the gripper on the mast hooks the handle, the cart is tipped back about 40 degrees onto a padded cradle, the front wheels drive and steer, the cart rolls on its own wheels, and the straddle legs swing back on either side." %}
    <p class="text-center mt-1"><small class="text-muted">How it carries a cart: mast and gripper, padded cradle, straddle legs, and the cart on its own wheels.</small></p>
  </div>
</div>

**Drive and chassis**

- Front-wheel drive: two driven front wheels, each with its own motor and worm gearbox.
- Both front wheels steer, through one steering actuator and links.
- A welded steel frame of square tube, prepared for tube-laser cutting.
- About 0.8 m long and 0.6 m wide. The deck is about 0.3 m high, and the sensors top out under 0.4 m.

### The autonomy stack

<div class="row mt-3 mb-2 justify-content-center">
  <div class="col-sm-12">
    {% include figure.liquid path="assets/img/projects/bin_robot/anatomy.png" class="img-fluid rounded z-depth-1" alt="Labelled view of the robot: 3D lidar, RTK GNSS antenna, e-stop, front camera, setup panel under a flap, mast bay lid, folded straddle leg, steered drive wheel." %}
    <p class="text-center mt-1"><small class="text-muted">What is where: sensors, controls and mechanism.</small></p>
  </div>
</div>

<div class="row mt-3 mb-2 justify-content-center">
  <div class="col-sm-12">
    <div style="background:#ffffff; border-radius:6px; padding:6px;">
      {% include figure.liquid path="assets/img/projects/bin_robot/system.png" class="img-fluid rounded" alt="Sensing (3D lidar, RTK GNSS, wheel encoders and IMU, front and rear cameras, flap sensor) feeds an onboard autonomy computer running localisation, perception, mission planning, motion control, safety supervision and setup. It drives the wheels, steering, mast, gripper and legs. A setup panel, phone app, power controller and hardware e-stop sit underneath." %}
    </div>
    <p class="text-center mt-1"><small class="text-muted">System overview: what senses, what decides, what moves.</small></p>
  </div>
</div>

An onboard **autonomy computer** runs the software.

| Sensor | Where | What it is for |
| --- | --- | --- |
| 360° 3D lidar | Nose, on the centre line, tilted 10° down | The main localisation sensor: its scans are matched against a map of the property. It also sees obstacles and the ground close in front, which is why it is tilted. It sits on a metal plate that also works as its heatsink. |
| RTK GNSS receiver and helical antenna | On top, on the centre line | Precise outdoor position on the driveway and at the kerb. Needs open sky, so it has no precise fix in the garage or close to the house; the lidar carries the position there. |
| Front camera (global shutter, mono) | Behind a small window in the nose, level | Finds the cart on the way to it, and looks ahead |
| Rear camera (global shutter, mono) | In the tail, level | Guides the final approach as the robot backs up to the cart's handle. The cart covers it once tipped on. |
| Wheel encoders and IMU | Drive motors; on board | Wheel odometry and turn rate, which carry the position between lidar and GNSS updates |
| Flap sensor | Under the setup flap | Tells the software when the setup panel is open |

**Sensor placement was optimised, not guessed.** The lidar and the antenna compete for the same few centimetres at the front of a robot that has to stay under a fixed height. The lidar wants a low, tilted view of the ground close in. The antenna wants clear sky, even with a tipped cart over the robot's back. Their positions were chosen together by searching thousands of lidar set-ups against about a thousand antenna spots. Each pair was scored on the lidar's coverage against the antenna's sky view with the cart on.

**What the software does:**

- **Localisation:** works out where the robot is by fusing the lidar matched against a map of the property, RTK GNSS (used only when it has a precise fix), wheel odometry and the IMU. RTK alone would fail in the garage and next to the house, where the sky is blocked.
- **Mapping:** builds the map of the property's permanent structure from a first drive, and keeps it up to date as things change. Parked cars, bins and people are kept out of it.
- **Perception:** finds obstacles and the cart (lidar, cameras).
- **Mission planner:** holds the saved home, kerb and dock spots, and the schedules.
- **Motion control:** runs the drive, steering, mast, gripper and legs.
- **Safety supervisor:** enforces the interlocks and the safe stop.
- **Setup service:** handles Wi-Fi, phone pairing and the saved spots.

**People and setup**

- **Phone app:** shows status, trips and schedules.
- **Setup panel:** a small board with a 2.8-inch screen and four buttons, under a weather flap on the deck. It handles Wi-Fi, phone pairing by QR code, saving the cart's home spot, choosing the bin, and shutting down. It talks to the onboard computer over a single USB cable.

<div class="row mt-3 mb-2 justify-content-center">
  <div class="col-sm-5">
    {% include figure.liquid path="assets/img/projects/bin_robot/setup_panel.png" class="img-fluid" alt="Setup screen mock-up showing a menu (Pair phone, Wi-Fi, Save home spot, Choose bin, Shut down) above four buttons." %}
    <p class="text-center mt-1"><small class="text-muted">The setup panel: a small screen and four buttons under a weather flap.</small></p>
  </div>
</div>

**Power and safety**

- **Power:** a latching power controller. A long press starts a clean shutdown handshake with the computer.
- **Hardware e-stop:** a red mushroom button on top, always within reach.
- **Interlock:** while the setup flap is open, the robot will not drive, and the mast and legs will not move.
- **Mast sequencing:** the gripper moves only after the mast has lifted.
- **Safe stop:** the robot slows down or stops for obstacles.
- **Planned:** an auto-dock with charging contacts, and a status light.

### Status

The design is complete and manufacturing is in progress (2026). The software stack is being developed in a Gazebo simulation.

- **Frame:** the second-generation steel frame design is complete, and the frame is being manufactured.
- **Shell:** the design is complete after 12 review rounds.
- **Setup panel:** the hardware is chosen and the screen is designed.
- **Autonomy software:** a ROS 2 stack being developed and tested in a Gazebo simulation of the robot, its sensors and a driveway. It covers localisation, mapping, finding the cart and the hitching sequence. It has not run on hardware yet.
- **Next:** finishing manufacturing and assembly, moving the software onto the robot's onboard computer, the auto-dock and status light, then field testing.

### Tools and methods

- **CAD:** Autodesk Fusion for the frame and mechanism, and as the shell's hand-off; STEP and STL exchange.
- **Code-driven design:** Python with signed-distance modelling, meshing, a small custom renderer, and automated geometry checks.
- **Optimisation:** a brute-force search for the sensor layout (lidar coverage against GNSS sky view).
- **Fabrication prep:** cut lists for a tube laser; 3D-printed shell panels for the prototype.
- **Embedded and interface:** a microcontroller setup panel with screen mock-ups.
- **Robot software:** ROS 2 in Python and C++, developed in a Gazebo simulation; sensor fusion with a Kalman filter; lidar localisation against a prior map; a neural-network cart detector trained on rendered images; everything tested in simulation before hardware.
- **Look development:** concept images to set the form and colour direction, rebuilt as real geometry.

---
layout: page
title: Production-Deployed 3-Robot AGV Fleet (ROS 2, AprilTag EKF, Distributed Path Planning)
description: >
  Production-deployed autonomous guided vehicle fleet navigating a live
  garment factory alongside hundreds of workers. ROS 2, AprilTag EKF,
  distributed path planning, FleetCore coordinator.
img: assets/img/projects/agv-fleet-in-operation.jpg
importance: 2
category: professional
related_publications: true
---

{% include figure.liquid path=page.img class="project-hero-img rounded z-depth-1" alt="Two AGVs of the fleet running a carton-transport cycle on the live factory floor among workers." %}

<p class="text-center"><em>The fleet in production — a loaded robot running a delivery leg while an empty peer returns, sharing the aisle with workers and with each other, no barriers and no floor marshal. An AprilTag localization column stands at the right edge of the aisle.</em></p>

<div class="row">
  <div class="col-sm-12">
    <div class="alert alert-success" role="alert">
      <strong>Live in production</strong> — 3 robots operating continuously at
      The Urmi Group (RMG manufacturing facility), Dhaka, Bangladesh.
    </div>
  </div>
</div>

### The Problem

Large garment factories rely on manual labour for internal carton transport — physically demanding, repetitive, and a workflow bottleneck during peak production. The objective: replace this manual transport with a fleet of intelligent, human-safe autonomous robots capable of operating reliably in a dense, dynamic, human-occupied environment with **no physical barriers**.

---

### My Role

**Lead Engineer — end-to-end.** I owned the system architecture, hardware selection and integration, the FleetCore coordinator and the distributed path planner, field commissioning, production handover, and ongoing support. Team members Mainul Islam and Emon Hasan Saumik built the motor-control library and the LiDAR safety system; localization, including the EKF, was joint work.

---

### See It Move

<div class="card mt-3 mb-4 p-3">
  <div class="row">
    <div class="col-md-6">
      <div class="embed-responsive embed-responsive-16by9">
      <iframe class="embed-responsive-item"
        src="https://www.youtube.com/embed/ooK1592gYgM?start=4"
        allowfullscreen></iframe>
    </div>
      <p class="text-center mt-2"><small class="text-muted"><strong>Zero Collisions: How 3 Autonomous Robots Share a Busy Garment Factory Floor.</strong> Cybernetics Hi-Tech (May 2026).</small></p>
    </div>
    <div class="col-md-6 mt-3 mt-md-0">
      <div class="embed-responsive embed-responsive-16by9">
      <iframe class="embed-responsive-item"
        src="https://www.youtube.com/embed/L_Uprap0PQ4"
        allowfullscreen></iframe>
    </div>
      <p class="text-center mt-2"><small class="text-muted"><strong>Precise Robot Path Following Using ArUco Marker Localization and PID Waypoint Control.</strong> Early single-robot validation: camera + wheel-encoder sensor fusion driving a PID waypoint tracker through pivot, straight-line and goal-stop segments. The marker scheme later evolved from ArUco to AprilTag for the production fleet, but the sensor-fusion-plus-PID skeleton is the one running today.</small></p>
    </div>
  </div>
</div>

---

### System Architecture

The system spans **3 AGVs plus a central fleet-management laptop**, in two layers: a **centralised fleet coordinator (FleetCore)** — running on the laptop — manages logistics and job dispatch, while an **independent full navigation stack** runs onboard each robot. The split is deliberately hybrid: path planning is **decentralised** (each robot plans for itself and publishes its plan as reservations the others honour), while job dispatch, mutual exclusion, and deadlock recovery are **centralised** on the laptop.

#### FleetCore — Fleet Coordinator

A ROS 2 dispatcher that turns operator button-presses at calling stations into AGV missions and runs them through pickup → unload → return cycles. Architected to **fail closed** at every layer.

- **FIFO job queue** fed by physical call-station button presses; rising-edge detection prevents duplicate enqueues.
- **Per-robot FSMs** track each robot's `IDLE` / `WORKING` / `RECOVERING` / `INACTIVE` state from heartbeats and availability messages — using sequence counters rather than single messages, so transient comms glitches don't flip the FSM.
- **Mutual exclusion** on shared unload stations: the lift and inbound scanner are single-occupant resources; robots blocked on a busy station queue in dedicated staging bays.
- **Layered timeouts** for accept, arrival, and pickup / unload gates — each timeout releases shared resources, mints a fresh job ID, and sends the robot back to its waiting station to retry.
- **Deadlock recovery**: when several robots stall on simultaneous obstacle flags, FleetCore issues staggered re-dispatches with fresh job IDs so each robot's nav stack treats the next leg as a new goal.
- **Heartbeat / directory / failsafe substrate**: every robot must continuously broadcast a liveness heartbeat to stay in the active-robot directory; top-level `home` / `reset` / `failsafe` switches give the operator a single-button override of the whole fleet.

<div class="row mt-3 mb-2 justify-content-center">
  <div class="col-sm-8">
    {% include figure.liquid path="assets/img/projects/agv_fleet.jpg" class="img-fluid rounded z-depth-1" alt="AGVs holding station at the designated robot-parking area beside an AprilTag column." %}
    <p class="text-center mt-1"><small class="text-muted">Robots holding station at the designated parking area — where a robot blocked on a busy unload station waits out its turn, and where a timed-out job sends it back to retry.</small></p>
  </div>
</div>

#### Per-Robot Navigation Stack

**Localization — Custom 5-State EKF with Two Operating Modes**
Per-robot pose `(x, y, θ)` is published at **50 Hz**, fusing wheel-encoder odometry with absolute pose fixes from two side-mounted USB cameras detecting AprilTag fiducials.

- The EKF state is **5-dimensional** — pose plus learned linear and angular velocity biases that absorb systematic encoder errors (wheel-radius miscalibration, slip) over the long corridor.
- **Camera-latency compensation** — every camera update is applied at its true measurement timestamp via a rewind-and-replay step on a bounded encoder history buffer, not at the time the measurement arrived.
- **Mode switching** — while moving, the EKF is the source of truth; while parked, a complementary filter blends nearby-tag readings into a drift-free parked pose. Returning to motion snaps the EKF to the refined parked pose so the robot starts driving from a clean fix.
- **Gating** — each camera reading is checked for freshness, distance, and bearing before it enters the filter.

<div class="row project-photo-row mt-3 mb-2">
  <div class="col-sm-4">
    {% include figure.liquid path="assets/img/projects/agv-marker-placement.jpeg" class="img-fluid rounded z-depth-1" alt="In-situ AprilTag placement along the factory corridor." %}
    <p class="text-center mt-1"><small class="text-muted">Placing AprilTag fiducials along the corridor — fix density tuned to the EKF's drift envelope.</small></p>
  </div>
  <div class="col-sm-4">
    {% include figure.liquid path="assets/img/projects/agv-localization-bench-front.jpeg" class="img-fluid rounded z-depth-1" alt="AGV localization test bench — front view." %}
    <p class="text-center mt-1"><small class="text-muted">Localization test bench — front view. AprilTag layout in front of the cameras for the EKF tuning rig.</small></p>
  </div>
  <div class="col-sm-4">
    {% include figure.liquid path="assets/img/projects/agv-localization-bench-side.jpeg" class="img-fluid rounded z-depth-1" alt="AGV localization test bench — side view." %}
    <p class="text-center mt-1"><small class="text-muted">Same bench, side view — the two USB cameras and encoder-equipped drive used to capture ground-truth fixes.</small></p>
  </div>
</div>

**Path Planning — Distributed A\* with Peer-Aware Reservations**
Each robot runs an A* planner over a shared **63 × 171 occupancy grid at 0.4 m / cell** (≈ 25 m × 68 m) of the facility. Plans are not centrally coordinated; instead, each robot continuously **publishes its current planned path** as a sequence of timestamped grid waypoints, and every other robot subscribes.

- The planner enforces three peer-conflict rules: **node conflict** (spatial–temporal overlap with a peer waypoint), **edge swap** (head-on conflict on the same edge), and **final-cell occupation** (no plan terminates inside another robot's planned end cell).
- A **planner / manager split** keeps the A* search stateless and on-demand, while a per-robot manager handles when to re-plan, how to react to obstacles, and how to keep the published timestamps fresh.
- **Continuous timestamp maintenance** — the plan is computed once but its waypoint timestamps are rigidly shifted on every publish so peers always see realistic ETAs, not stale ones. This is what makes the spatiotemporal conflict checks actually work in practice.
- **Obstacle handling without dropping the path** — when an obstacle persists, the old plan keeps publishing with shifted timestamps so peers stay committed to a coherent fleet picture; only when a clean replacement plan is found does it swap in.

**Where this sits in the multi-agent planning literature.**
This is a **decentralised variant of prioritised multi-agent path-finding (MAPF)** with a peer-published reservation table — closest in spirit to cooperative A\* (Silver, 2005) and prioritised planning, and a deliberately different design point from optimal centralised solvers like CBS / ECBS or coupled lifelong methods like PIBT. The three peer-conflict rules above map directly onto the standard MAPF conflict taxonomy: **vertex conflict** (single-cell occupancy at time *t*), **swap conflict** (two robots exchanging cells across a single edge), and **target conflict** (one plan terminating inside another robot's goal cell). Trade-offs are the usual ones for prioritised schemes: incomplete in the general case (priority cycles can deadlock — handled here by the FleetCore deadlock-recovery layer described above), and per-robot priorities are inherited from job-dispatch order rather than searched. In exchange we get a fully decentralised planner that scales linearly in robots and recovers gracefully from intermittent network drops — the right point on the curve for a 3-robot factory deployment, and the right baseline to grow from before reaching for centralised optimal solvers.

**Motion Control — Closed-Loop PID over RS-485 Modbus RTU**
A PID controller translates planned paths into differential-drive wheel velocity commands at high frequency, issued over **RS-485 Modbus RTU** to the motor drives {% cite tanvir2024rs485 %}.

**Safety — Three Layers**

| Layer | Mechanism | Trigger |
|---|---|---|
| 1 — Immediate | Forward-facing LiDAR safety zone | Emergency motor stop on obstacle |
| 2 — Readiness | Subsystem health gating | No motion until every subsystem reports healthy |
| 3 — Planning | Peer-aware conflict avoidance | Robots never plan into each other's space |

Layered above all three: the FleetCore heartbeat / directory / failsafe substrate halts motion fleet-wide on a single operator button.

---

### Hardware

| Component | Details |
|---|---|
| Fleet coordinator | Central fleet-management laptop running FleetCore (ROS 2) |
| Onboard compute | Raspberry Pi — one per robot (×3) |
| Drive | 2× DC motors, gearbox, high-resolution encoders |
| Motor interface | RS-485 Modbus RTU |
| Cameras | 2× USB cameras (AprilTag localization) |
| Range sensor | 2D LiDAR (obstacle detection + safety) |
| Status | RGB LED tower (GPIO) |
| Middleware | ROS 2 (Python) |
| Clock sync | NTP across all nodes |

{% include figure.liquid path="assets/img/projects/agv-wiring.jpeg" class="project-hero-img rounded z-depth-1" alt="Hand-built per-robot wiring loom — Raspberry Pi, motor drives, LiDAR, USB camera fan-out." %}

<p class="text-center"><em>Final per-robot wiring — Raspberry Pi, motor drives, LiDAR, and the dual-camera fan-out laced and routed by hand.</em></p>

---

### Key Engineering Challenges

**Robust localization in a repetitive corridor**
The factory corridor offers few distinguishing visual features, making pure odometry unreliable over long runs. Solved via dual-camera AprilTag detection with ceiling-mounted markers distributed along the full 68-metre corridor, fused into an EKF with bias estimation and outlier rejection.

**3-robot coordination without a central traffic controller**
Centralising all path requests would create a bottleneck. Instead: each robot incorporates its peers' planned routes as time-stamped reservations in its own path search. The lower-priority robot automatically replans around its peer.

**Guaranteed job delivery over a noisy factory network**
Standard pub-sub messaging can drop commands under load. For job dispatch — where a missed message leaves a robot idle indefinitely — I implemented a delivery mechanism that confirms receipt through observable state transitions, without dedicated ACK messages.

**Human-safe operation on a live factory floor**
Continuous operation alongside hundreds of workers with no physical barriers. Safety is layered as in the table above, with the LiDAR stop zone built by teammates. The system kept navigating **during a full facility power outage**.

**Fleet-wide time consistency**
Distributed path planning requires all robots to share a consistent view of time. Integrated NTP monitoring with automatic resync and a hard gate preventing robot operation until clock sync is confirmed across the fleet.

---

### Supporting Infrastructure

- **Custom station hardware** — OLED displays for tactile unload/scan triggers, integrated into the FleetCore job queue
- **Web-based fleet dashboard** — real-time robot status, job queues, live diagnostics

---

### Outcome & Impact

The AGV fleet is live and operational across active production shifts. Three robots autonomously handle carton transport between production lines and unload stations, reducing physical burden on workers and improving logistics throughput — without human supervision.

Productised by Cybernetics as **CyberFleet** — marketed as the first-ever AGV solution in Bangladesh, with payload variants from 50 kg to 1,000 kg for garments, warehousing, pharma, and smart factory deployments.

---

### Tech Stack

`ROS 2 (Python)` · `AprilTag` · `Extended Kalman Filter` · `LiDAR` · `RS-485 Modbus RTU` · `Raspberry Pi` · `Differential-drive PID` · `Fleet scheduling` · `Web dashboard`

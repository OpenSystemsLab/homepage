---
title: "Why I'm building AICU"
date: 2026-12-06
draft: true
description: "Forty years of wiring controllers, two attacks on industrial control systems, and an open controller platform built to be trusted. Also the text of the LinkedIn launch post."
tags: ["AICU", "ICS", "OT security", "PLC", "open source"]
---

I've been wiring controllers for forty years.

My first PLC job was at NASA Johnson Space Center in the '80s, bringing up one of the first GE Series One PLCs to run the A6 panel controls for the Shuttle's V-guide retention system in the MD-9 simulation facility. After that: a GM water treatment plant in Carrollton, Texas, with Johnson Controls. Security systems for Pinellas County, Florida, on Computrol modules driven from a PDP-11. Oxygen distribution for hyperbaric chambers for the US Air Force in Ohio. Then subsea drilling: valves, switches, sensors and PID loops, all networked, on offshore projects like Waru in Brazil.

In all that time the controllers got faster and the networks got bigger. The security mostly stayed where it was in 1985. A PLC still trusts whatever talks to it.

In October that caught up with us again. Someone got into the refrigeration controllers of hundreds of French supermarkets and switched the cold rooms to heat. No zero-day. The management pages were open to the internet, a lot of them on default passwords. CERT-FR has the write-up.

Stuxnet taught the same lesson in 2010, the expensive way. Rewrite the PLC logic, replay normal readings to the operators, and let the centrifuges tear themselves apart while the screen says everything is fine.

A rig today has hundreds of these controllers on a network. So does a refinery. So does a water plant.

So I'm building a controller I would trust. It's called AICU. It's built on the standard IEC 61131-3 function blocks every controls engineer knows. A reading that's missing or stale shows up as missing, not as a quiet zero. Each unit runs as a small container, and the next step is running a fleet of hundreds of simulated units on Kubernetes, so you can test your control logic, and attack it, before it goes near a rig.

The part I'm most looking forward to: you describe the control system you need, and an AI agent working through an MCP server, with the prompts and skills we provide, builds the PLC logic from those same standard blocks. You review it, run it against the simulated fleet, and nothing goes live until a person signs off.

It's early, and I'll be straight about where it is. The control blocks work, and a simulated unit already runs readings through them end to end. The agent and the Kubernetes fleet aren't built for AICU yet, but they aren't new ground: we've built MCP servers and run agent platforms on EKS before. Authentication isn't built yet either. It comes first, and the code doesn't go public until it's done, because this industry doesn't need one more controller with the door open.

The core will be open source under Apache-2.0, with a commercial edition for operators who need advanced control and support.

If you've spent time on a plant floor, a rig or in a control room and want to tell me what I've got wrong, I'd like to hear it. opensystemslab.com

#ICS #OTsecurity #PLC #OpenSource

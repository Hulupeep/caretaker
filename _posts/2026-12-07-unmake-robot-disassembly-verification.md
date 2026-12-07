---
layout: post
title: "UNMAKE shows how a repair robot can check its own disassembly work"
description: "A new two-arm robotics study tests disassembly with verified feedback. What UNMAKE's results suggest for Caretaker's first supervised repair experiment."
---

The screw turns. The screwdriver lifts. Now the robot reaches for the cover.

But did the screw actually come out?

For a workshop that looks after old machines, that question matters as much as choosing the next tool. A useful robot needs a record of what physically happened so it can decide whether to continue, try again or ask for help. A new research system called UNMAKE offers a concrete experiment in that direction.

Adip Ranjan Das, David Neilan and Maria Koskinopoulou at Heriot-Watt University submitted the UNMAKE preprint on 30 November 2026. A language agent selects from three programmed skills while perception supplies the current state and checks action outcomes. One arm holds and extracts components while the other handles screws. Across 45 physical comparison trials on a hard drive, mini PC and laptop, the authors report device-averaged autonomous target-step completion rising from 58.1% with scripted sequencing to 89.7% with UNMAKE. These are laboratory disassembly results. Repair, reassembly and a working appliance require further evidence. [Read the preprint](https://arxiv.org/abs/2611.41012)

The authors' public results audit provides a crucial second view. Eight of the 30 UNMAKE comparison runs completed every target autonomously. The larger percentage above measures completion of target steps across the devices. Repeated trials also used the same three physical units. A separate set of ten trials tested one additional hard drive. That leaves considerable work to establish performance across worn, modified and unfamiliar equipment. [Results audit and trial denominators](https://github.com/arm-2-lab/language_agent_disassembly_project/blob/main/docs/results-audit-T_ASE_2026.md)

What can builders borrow now? The public project repository explains the system and links visual datasets. It also labels its animated planning walkthrough as illustrative, and says paper/code download buttons remain disabled pending release. Treat the website as research material to study. Check the availability and licences of each resource before incorporating it. [Project repository and resource status](https://github.com/arm-2-lab/language_agent_disassembly_project)

For Caretaker, the promising design is a record that keeps an attempted action separate from its observed result. A proposed entry might contain the object, intended operation, before-and-after images, observed movement, uncertainty and the next permitted action. A motor reporting that it finished rotating would be one observation. A clear view of the removed screw in the tray would be another.

That gives a repair agent something concrete to review. It could explain why a cover is still held in place, suggest another inspection or stop a repeated attempt. The physical controller would enforce the limits of the permitted task. This is a proposed Caretaker experiment, and its performance needs measuring on real objects.

There is already a commercial setting for this kind of work. In 2024, Sims Lifecycle Services described an installed MOLG robotic system for harvesting components from retired servers. *E-Scrap News* independently reported the installation and the attraction of starting with a predictable stream of data-centre equipment. Those deployments establish an existing use for robotic disassembly. Their economics and results belong to those systems. [Sims' account](https://www.simslifecycle.com/blog/2024/year-in-review/) · [Independent reporting](https://dev.resource-recycling.com/e-scrap/2024/02/15/sims-rolls-out-robotic-disassembly-system/)

Ireland has an electronics recovery sector to learn from too. Sims' Kilbeggan facility lists resale preparation and handling of computers among its services. A possible first buyer for a Caretaker experiment is a refurbisher processing repeated examples of one device family. Their alternatives include technicians using jigs and conventional automation. Whether better outcome records justify a purchase remains a question for a paid trial. [Kilbeggan facility](https://www.simslifecycle.com/locations/kilbeggan-ie/)

Start smaller than a whole laptop. Ask a repairer to choose a detached, unpowered casing with a single accessible fastener and no battery or stored-energy hazard. Record a person performing the operation and label whether the fastener was removed, remained seated or was obscured. Use those observations to test a verifier offline, counting false success reports as well as correct decisions.

Only then try the operation in a supervised robot fixture, with a guarded work area, independent stop and predetermined force and travel limits. Assisted guidance leaves the action to the person. Teleoperation lets a person command it remotely. Bounded autonomy lets the system choose and execute within the verified task. Each step needs its own test.

Measure setup time, successful removals, damage, interventions and how often the system wrongly declares success. Compare with the repairer's existing method. If fixture preparation takes longer than the work it saves, that is a result worth sharing. A useful first commercial signal would be a repairer paying to repeat the test on their next batch.

**Bring one fastener, one fixture and the evidence of what happened.** A contribution could be a labelled image set, a small outcome-verification tool or a documented failed attempt. Add it to Caretaker's supervised-workshop experiments and help build towards a machine that earns the next operation by checking the last one. [Caretaker's workshop roadmap](https://github.com/Hulupeep/caretaker/blob/main/docs/roadmap.md) · [Propose an experiment](https://github.com/Hulupeep/caretaker/issues/new?template=experiment.yml)

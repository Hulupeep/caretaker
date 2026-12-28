---
layout: post
title: "Give an old digger a sense of depth"
description: "External sensors, Irish retrofit demonstrations and open-source Pi software suggest a practical Caretaker starting point for older excavators and backhoes."
---

Imagine the JCB you already own could tell you where its bucket teeth are relative to the drain you are digging. The engine stays, the familiar controls stay, and a screen helps you avoid taking out soil that will have to go back in.

That capability already exists commercially. The interesting opening for Caretaker is to connect it to something an older machine rarely has: a portable record of its geometry, checks, repairs and measured behaviour.

A [September 2026 retrofit guide from Survey Tech](https://survey-tech.co.uk/blogs/news/guide-to-machine-control-retrofitting) makes the useful distinction. Guidance shows an operator where the attachment is against a target. Automatic control also acts on the hydraulics. A mechanically sound older machine can be a retrofit candidate, but its condition and workload determine whether the investment makes sense.

For a first experiment, guidance offers a tractable question. Can we measure this particular machine well enough to help its owner keep using it?

The commercial baseline is concrete. French manufacturer [iDig's TOUCH 2D](https://www.idig-system.com/touch-2d-guidance/) combines wireless angle sensors, a chassis sensor, an angle/laser sensor, a control box and an LED indicator. Its [UK explanation](https://www.idig-system.co.uk/) describes sensors on the boom, dipper and bucket, with the calculated position shown in the cab. The operator still makes the movements.

A local reference is enough for some work. According to [iDig's FAQ](https://www.idig-system.com/faq/), the bucket can touch a benchmark and the operator can enter the required depth from it. The company also lists backhoe-loader compatibility. That is a manufacturer's compatibility claim, so an older JCB's exact configuration still belongs in a dealer assessment.

There is an accessible Irish route to finding out. [Easytrack's current listing](https://easytracksurvey.ie/product/machine-control/idig-2d-kit-xd611) offers sales and hire with installation and training, and demonstrations using magnetic mounts on a customer's machine or its demonstration excavator in Ferbane. A demonstration is an opportunity to measure suitability before buying equipment.

Evidence of use predates this year's retrofit discussion. In a [2020 TradeEarthmovers product feature](https://www.tradeearthmovers.com.au/product-focus-idig-2d-grade-control/), Greg Molan of Molan Plumbing & Civil described using iDig on three sizes of CAT excavator for drainage and site work. He reported less need for someone to check levels. This is a named customer's account in trade media, rather than a controlled productivity study. It establishes a real workflow without establishing savings for an Irish contractor.

Builders also have something open to inspect. The [mfkiwl OpenExcavator repository](https://github.com/mfkiwl/openexcavator) adapts an existing project for generic GPS receivers and inertial sensors. Its README describes Raspberry Pi operation and a browser interface for a phone, tablet or laptop. The code includes sensor acquisition modules, configuration storage and live data delivery. Its MIT licence credits Ionut Ticus.

This is older groundwork, with repository activity last pushed in August 2022. Setup documentation still contains unfinished steps. We found no published accuracy trial there that would justify treating it as a commissioned system for a particular JCB. Its reusable lesson is the local architecture: sensors feed a small computer, which serves an interface beside the machine.

Caretaker could build around that pattern. A proposed machine record would connect three kinds of information:

| Record | What it would preserve |
| --- | --- |
| Machine and attachment | Model, serial-specific manual references, bucket and coupler identity, measured geometry |
| Observation | Timestamped sensor readings, sensor locations, mounting photographs and data-quality flags |
| Verification | Independently measured bucket positions, configuration version, errors and subsequent changes |

An agent could then retrieve the matching configuration, replay a session and suggest what to check when measurements disagree. A Rust implementation could provide acquisition and replay components once the interfaces are understood. The useful asset would be the reproducible evidence shared between owners.

That evidence matters on old iron. Survey Tech identifies worn pins, attachment play and inconsistent hydraulics as potential limits on repeatability. A discrepancy could also come from a shifted sensor or the wrong bucket configuration. A screen alone cannot tell those causes apart.

For JCBs, [the manufacturer's publications service](https://www.jcbpublications.com/FAQ) provides a route to operator and service information, including hydraulic and electrical schematics. It recommends searching by VIN or serial number. Caretaker should preserve publication references and owners' permitted measurements, while respecting the manuals' distribution terms.

The first potential buyer to test is an owner-operator doing drainage or small groundworks with an older excavator. Their existing alternatives include conventional level checks and supported commercial guidance. The commercial hypothesis is that a setup-and-verification service, coupled with a durable machine history, could remove recurring uncertainty. There is no demonstrated demand for that Caretaker service yet.

Start with one owner, one inspected machine and one bucket. Agree a task-specific error limit with the operator and installer. In a controlled area, compare displayed positions with independent survey measurements across the working range, repeat after remounting, and preserve failures alongside successful readings. Record setup time and the cost of the existing checking method. Stop expanding the prototype if it cannot repeat within the agreed limit or offers no useful advantage over the existing option.

Keep the trained operator in control, maintain the site's exclusion arrangements and service-location procedures, and keep people clear during movement. Guidance supplies information. Remote operation would move the controls from elsewhere. Full autonomy would add perception, planning and execution, each requiring further engineering and verification.

Bring a machine profile, a recorded session or a repeatable comparison to [Caretaker](https://github.com/Hulupeep/caretaker) through a pull request. The invitation is to help an old digger gain a new capability, then leave enough evidence for the next owner and builder to build on it.

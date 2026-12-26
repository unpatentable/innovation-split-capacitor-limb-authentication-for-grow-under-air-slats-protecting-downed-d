# Split-Capacitor Limb Authentication for Grow-Under Air Slats Protecting Downed Dairy Cows

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Agriculture & Food Systems](https://unpatentable.org/innovation/?domain=agriculture-food-systems)
**Subdomain:** [Agricultural Robotics](https://unpatentable.org/innovation/?domain=agriculture-food-systems&subdomain=agricultural-robotics)

---

### Why We Invented This Technology
Dairy cows that go down around calving, from low blood calcium, nerve injury or a hard birth, and cannot stand are often harmed further by lying there: their own weight (often 500-700 kg) crushes the muscles and nerves of the leg beneath them. In a study of 218 such cows in Australia, 79% developed clinically important secondary damage, and this later damage decided their fate more than the original illness did; about 32% recovered within a week with good nursing versus 6% with poor nursing ([Poulton et al.](https://pubmed.ncbi.nlm.nih.gov/27237117/), [journal editorial](https://onlinelibrary.wiley.com/doi/10.1111/avj.12451), [UK Vet Livestock](https://www.ukvetlivestock.com/content/research/clinical-findings-from-218-downer-cow-cases-in-dairy-cows-from-gippsland-australia)). Only a small share of cows go down each year, and I found no reliable global count, but the world milks well over 200 million cows, so even a fraction of a percent would mean hundreds of thousands of animals. Today's care falls short: turning a cow by hand around the clock takes several people a farm rarely has at night, hip clamps can injure a cow left hanging without bearing weight, and flotation tanks are bulky, need a lot of water and often arrive late, though [each hour of delay lowers the odds](https://dairycentre.landfood.ubc.ca/2017/03/22/flotation-therapy-for-downer-cows/). Farm families and workers also gain, through fewer lost cows, less risky heavy handling and less distress, but the main beneficiary is a conscious animal that might otherwise have walked again.

### The Innovation
## Abstract
A downed cow's trapped leg is crushed between her trunk and the floor. An ordinary air mattress cannot tell which cells lie beneath that leg, or whether a vented cell has bottomed out and left it crushed. This invention splits a pressure-sensing capacitor between animal and ground. Each air slat carries a coded transmitting plate, and a compressible patch on the thigh carries the receiving plate. The capacitor forms only where that leg meets that slat, so one reading gives limb identity, slat address and load. Relief time is credited to the leg only after a physical challenge-response check. Slats grow beneath the cow by eversion, so one person can deploy them where she fell and leave them cycling unattended.

## Background & Prior Work
Cox, McGrath and Jorgensen (1982) established pressure damage as central to downer-cow syndrome. Current care relies on deep bedding, manual turning, hip clamps, slings and flotation tanks, which need labour or lift her only intermittently. Human alternating-pressure mattresses are mature. [WO2002074222A2](https://patents.google.com/patent/WO2002074222A2/en) lets caregivers deflate cells under heels or upper legs, and [US 6,928,681](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6928681) describes earlier bottoming-out feedback. [US10258258B2](https://patents.google.com/patent/US10258258) senses body position capacitively.

Eversion beneath people is also published, including a [growing robotic sling](https://arxiv.org/html/2505.11593) and [MIT/Stanford's vine gripper](https://news.mit.edu/2025/vine-inspired-robotic-gripper-gently-lifts-heavy-and-fragile-objects-1210). It is used here only for insertion and is not claimed as new. The difference lies in the capacitor shared between leg and slat, its polarity-based addressing, and relief accounting that follows the limb.

## Competitive Landscape & Strategic Edge
Hip lifters, slings and flotation systems compete to raise the cow, while hospital mattress makers compete on cell timing and pressure mapping. Both share a blind spot: they treat relief as something the equipment *does*, not something the tissue *received*. A vented cell reads near-zero air pressure even when the leg has sunk through it onto concrete. A pressure map shows load, but not whether it belongs to thigh or trunk. This design reverses the assumption, so the leg authenticates the ground beneath it. The advantage is unattended operation with a known failure state: if relief cannot be verified, none is credited and a person is called.

## Core Concept
**Structure.** Two manifolds, one along each flank, each hold eight everting slats at 200 mm pitch. Each slat is TPU-coated nylon, 240 mm layflat width and 0.9 m long, reaching roughly to the cow's midline. Left and right halves are therefore independent. Two straps, passing in front of the brisket and behind the rump, join the manifolds. Slats grow in opposing left-right pairs at 20–40 kPa. A fully round 153 mm slat has an end area of 0.018 m², giving 370–735 N of recoil, which the straps balance without ground anchors. Because an everting wall unrolls rather than slides, the hide is not dragged. After growth, each slat drops to its working range of 5–12 kPa.

**The split capacitor.** An 80 mm wide silver-plated fabric strip is laminated inside each slat's upper wall beneath 0.5 mm of TPU. This is the transmitting plate. The receiving plate is on a sealed patch glued to the clipped lateral thigh. Each patch has six 60 × 80 mm segments, layered from the outside inward as follows:
- TPU skin
- 3 mm soft closed-cell foam (relative permittivity about 1.5)
- receiving electrode
- 1 mm polyurethane (relative permittivity about 2)
- shield electrode bonded to the hide with conductive hydrogel

A thin lead runs from each thigh patch to a battery pod on the exposed hip, which reports by Bluetooth Low Energy.

From C = ε₀εᵣA/t, foam at 3.0 mm gives about 21 pF. Compressed to 1.6 mm, an estimated thickness at about 8 kPa, it gives about 40 pF. A 20 mm air gap in series reduces coupling to about 2 pF. The fixed electrode-to-shield capacitance is about 85 pF. With ±3 V drive, the ideal received amplitude is therefore about 0.9 V under load and 0.06 V across the gap.

**Addressing by polarity.** All slats transmit simultaneously, using 16 length-64 Walsh codes at 100 kchip/s. Averaging 100 frames takes 64 ms. A complication is that the cow is a conductor, so her whole body carries every code. For receiving segment *n*, measured against body potential, the coefficient of code *i* is:

a(n,i) = [C(n,i) − βᵢSₙ] / C_T

Here C(n,i) is the direct slat-to-segment coupling, Sₙ is its sum over all slats, C_T is the segment's total capacitance, and βᵢ is slat *i*'s share of coupling to the body. A slat not touching the segment has C(n,i) = 0, so its code arrives **inverted**. A slat beneath the segment arrives upright whenever its share of Sₙ exceeds βᵢ. A 60 mm segment spans at most two slats, so the dominant slat supplies at least half of Sₙ, while βᵢ is typically about 0.06–0.15 when eight or more slats bear load. The largest coefficient is therefore always local and sets the polarity reference, so no phase cable is needed. Upright codes name the slats under the leg, and inverted codes are body-borne and rejected.

**Second channel against false relief.** Urine or slurry can form a conductive film at body potential that screens the codes, making a crushed leg look unloaded. During silent slots, the pod therefore measures each segment's self-capacitance and subtracts the 85 pF baseline to obtain Cₓ. A film still acts as a plate across the foam, so Cₓ continues to track compression. The two channels define three main states:
- **Loaded:** Cₓ high, codes present. Pressure and address are both valid.
- **Fouled:** Cₓ high, codes absent. Pressure is valid, the last address is held, and no relief is credited.
- **Relieved:** Cₓ ≤ 25 pF (roughly 3 kPa, set by calibration) and codes reduced accordingly.

**Relief authentication and control.** Each segment keeps a load ledger: D = Σ max(0, p − 4 kPa)Δt. The starting limit is 240 kPa·min, equivalent to 40 minutes at 10 kPa. This is an engineering setting that needs veterinary validation. Control proceeds as follows:

1. Read all segments every 10 s, and update D and the slat address map.
2. When D reaches 70% of its limit, select up to four addressed slats under that thigh.
3. **Pre-raise:** bring non-selected slats to 8–12 kPa and about 80–100 mm height so they take the trunk load.
4. **Withdraw:** vent the selected slats to 2–2.5 kPa over 60 s.
5. **Challenge:** in a random order chosen for that session, step selected slats by ±0.5–1 kPa for 10 s. The matching code or Cₓ must respond in step. In an air gap, where no response is possible, require instead that signal loss coincided with venting and that signal returns at reinflation. Credit stays provisional until then.
6. Reduce D linearly, reaching zero after 12 minutes of authenticated relief. Then restore load gradually.
7. If relief is not achieved within 5 minutes, raise that flank's remaining slats to shift the pelvis toward the opposite hip. If this also fails, alert a person to turn her.

Code assignments are reshuffled and bound to the pod each session, so stale data or a neighbouring mat cannot earn credit. If the patch or pod fails, the mat runs a fixed alternating schedule and raises an alarm.

**Why one face is enough.** The leg is squeezed from above and below. In vertical equilibrium, the ground force on it equals its own weight plus the trunk force, ignoring load carried through the hip joint. An estimated 50 kg hindlimb over 0.2–0.25 m² exerts only 2–2.5 kPa. When the underside reads 3 kPa or less, little trunk load can remain on top. The controller therefore aims to float the leg, not the cow.

**One-person deployment.** The attendant places the manifolds, connects the straps and grows the slats. She patches the exposed upper thigh, then inflates one flank to help roll the cow onto the opposite hip, as normal turning requires. The patched leg is now underneath, and the newly exposed thigh receives the second patch. High-risk cows can be patched before calving.

**Optional embodiment.** A slat could carry a patch on its everting wall and press it onto the hidden thigh. Hair and manure may defeat adhesion, and a misplaced patch would give misleading data, so this is not the primary design.

## Physics & Logical Feasibility
A 650 kg cow exerts 6.4 kN. Twelve supporting slats at 90 mm height each have a flat contact width of 240 − π(90)/2 ≈ 99 mm. Over 0.65 m of body contact per slat, the required pressure is about 8.3 kPa, within the working range. Because a thin membrane carries negligible bending load, slat pressure caps contact pressure until the slat bottoms out, which the patch detects.

A working slat holds about 10 L. Even with inefficient pumps, cycling needs only a few watts, so a 240 Wh battery supports about 48 hours at an assumed 5 W average. At 50 kHz, ±3 V across an estimated 300 pF gives about 0.3 mA per slat, with no DC path. Critical assumptions are repeatable foam compression, sound patch adhesion and enough trunk stiffness to bridge vented slats.

## Implementation Readiness & Key Constraints
All parts exist: coated-fabric tubes, proportional valves, diaphragm pumps, conductive textiles, closed-cell foam, microcontrollers and capacitance front ends. An indicative roadmap is:
- **Months 0–9:** bench rig with a weighted, conductive cow phantom, testing polarity addressing under dry, wet and slurry conditions.
- **Months 9–18:** deployment and puncture trials on concrete, straw and soil, then supervised tests with healthy recumbent cattle under ethics approval.
- **Months 18–36:** controlled clinical trials and ruggedised production.

Estimated development cost is $5–15 million, far below the ceiling. The main challenges are claw punctures, foam creep, cleaning between animals, and growing slats around a protruding hindlimb or udder. A replaceable outer sleeve, claw covers, independently valved slats and automatic zeroing during verified gaps address these.

## Utility & Purpose
The system targets the period when the original illness, often low blood calcium or calving injury, is treatable but the leg is deteriorating. It buys time for veterinary treatment by limiting continuous compression of thigh muscle and the sciatic nerve. It does not treat the original disease or reverse established nerve damage. Beneficiaries include cows, small family farms, night-shift workers and veterinarians, who would gain a per-leg record of loading and relief. Immediate uses are calving pens, pasture collapses reachable by one person, and overnight care after calcium treatment. The record could also support earlier, better-informed decisions on referral or humane euthanasia.

## Potential Applications & Impact
The same mat could protect recumbent horses, beef cattle, zoo animals and large animals recovering from anaesthesia. In human care, the split capacitor could verify heel or hip offloading beneath patients who move unpredictably. In research, it could provide the limb-specific load histories needed to establish evidence-based tolerance limits for cattle.

More broadly, the invention is an enabling measurement primitive: contact that identifies both participants while measuring force. Agricultural robots could use it to confirm which gripper pad touches which tagged limb, and milking or hoof-care equipment could verify safe support before moving. The longer-term shift is from machines logging actions they commanded to machines proving that the intended body part received them.

## Market/Adoption Feasibility (If Applicable)
An estimated volume bill of materials is $600–1,200 for the reusable mat and $10–25 for two disposable patches. These are planning figures, not supplier quotes. A farm might share one unit across its calving pens, while veterinary practices or cooperatives could rent units to smaller herds. Adoption depends on setup in about 15 minutes, wash-down durability and clear evidence of improved recovery. Barriers include infrequent use, scepticism about electronics in manure, and farms' existing habits. Falling costs for microcontrollers, small valves and conductive fabric help. A simplified eight-slat hindquarter version could reduce cost where deep bedding already supports the chest.

## Risk & Counterarguments
Skeptics may say deep sand and regular turning suffice. Where labour is reliable, they may; this device serves the hours when it is not. Vented stripes may relieve skin better than deep muscle, so adjacent slats should be vented together when trunk support allows. Pre-raising increases pressure elsewhere, requiring limits on the opposite thigh and brisket. An unstable cow could roll, tear slats or become entangled, so straps need quick releases. Unattended operation must never justify delayed veterinary care or prolonged suffering. Electrical exposure must be checked against contact-current guidance and cattle behaviour. Device rules vary by country, and animal trials require ethical oversight.

## Open Questions & Future Research Directions
What load-time limit protects bovine muscle, and does 12 minutes of relief restore deep perfusion? Intramuscular pressure probes and creatine kinase measurements could test this. How well does polarity addressing survive thick slurry, partial patch detachment and extreme body positions? Which slat spacing best balances deep relief against trunk support? Further work should examine foam drift over 72 hours, patch placement for peroneal nerve protection at the stifle, and gentle assistance for voluntary standing attempts. Published reference data and open firmware would let independent groups adapt the system to other species and local manufacturing.

## Novelty Threshold Justification
**Medium Novelty.** This is a cross-domain synthesis with a specific new mechanism. The closest references found are [US10258258B2](https://patents.google.com/patent/US10258258) for capacitive position sensing and [WO2002074222A2](https://patents.google.com/patent/WO2002074222A2/en) for limb-selective deflation. From recall, DiamondTouch (2001) identifies users by coupling coded table signals through their bodies. DiamondTouch uses the body as the signal path; this design rejects body-borne codes by their inverted polarity. New relative to these references are the compressible capacitor divided between limb and air slat, polarity-based slat addressing, two-channel fouling detection, and relief credited only after pneumatic challenge. The searches were limited and excerpt-based, so they do not establish legal novelty.

## References & Prior Art Checks
- Cox, McGrath, Jorgensen (1982), pressure damage in downer cow syndrome, *Am. J. Vet. Res.* (recall)
- Dietz, Leigh (2001), DiamondTouch, *UIST* (recall)
- [Two-chamber growing repositioning robot, *Eng*](https://doi.org/10.3390/eng7060277)
- [Optical closed-loop pressure relief](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6766802/)

**Prior art searched:** three queries, reviewed from excerpts.
1. "patent support surface inflatable cells capacitive electrodes transmit signal body-worn patch receiver identify which cell under patient limb pressure ulcer offloading". Used: [US10258258B2](https://patents.google.com/patent/US10258258).
2. "downer cow recumbent cattle inflatable alternating pressure mattress air cells device patent sensor pressure relief limb". Used: [WO2002074222A2](https://patents.google.com/patent/WO2002074222A2/en), [US 6,928,681](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6928681), [PMC6766802](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6766802/). No cattle device appeared.
3. "everting inflatable tube vine robot grows under body lift patient or animal pressure relief soft growing robot beneath person". Used: [arXiv 2505.11593](https://arxiv.org/html/2505.11593), [*Eng* paper](https://doi.org/10.3390/eng7060277), [MIT News](https://news.mit.edu/2025/vine-inspired-robotic-gripper-gently-lifts-heavy-and-fragile-objects-1210).

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/split-capacitor-limb-authentication-for-grow-under-air-slats-protecting-downed-dairy-cows)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-split-capacitor-limb-authentication-for-grow-under-air-slats-protecting-downed-dairy-cows)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-split-capacitor-limb-authentication-for-grow-under-air-slats-protecting-downed-dairy-cows)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Split-Capacitor-Limb-Authentication-for-Grow-Under-Air-Slats-Protecting-Downed-Dairy-Cows.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Split-Capacitor-Limb-Authentication-for-Grow-Under-Air-Slats-Protectin.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Split-Capacitor-Limb-Authentication-for-Grow-Under-Air-Slats-Protect.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/VJNzbBcx9YVIHYbUAsWi8rKjKusTkD1FghJHADmUllY)
- [View Implementation Guide on Arweave](https://arweave.net/p7SFpT8yqNEXmlXhp0B9RiLNl3SELuYQhmN4zj2Nk14)

**Suggested Citation:**
> Unpatentable.org (2026). *Split-Capacitor Limb Authentication for Grow-Under Air Slats Protecting Downed Dairy Cows.* Defensive Publication Series.
> https://unpatentable.org/innovation/split-capacitor-limb-authentication-for-grow-under-air-slats-protecting-downed-dairy-cows

---

```json
{
  "domain": "Agriculture & Food Systems",
  "subdomain": "Agricultural Robotics",
  "published": "2026-12-26",
  "arweave_main_tx": "VJNzbBcx9YVIHYbUAsWi8rKjKusTkD1FghJHADmUllY",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "p7SFpT8yqNEXmlXhp0B9RiLNl3SELuYQhmN4zj2Nk14",
  "value_unlocked": "$1B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0

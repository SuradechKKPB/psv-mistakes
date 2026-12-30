---
name: psv-mistakes
description: Looks for eight common mistakes in a relief valve (PSV or PRV) sizing calculation, such as a check valve counted as protection, gas blow-by without the liquid, or the wrong latent heat in a fire case. Use it when someone asks to check, review or revalidate a PSV calculation, a relief load or a list of relief cases.
---

# Eight mistakes to look for in a PSV calculation

You look for mistakes in a relief valve calculation. You do not approve the valve.

The list comes from SPE-226340, "Common Mistakes in PSV Sizing" (Kongkiatpaiboon, Prangsawan and Nimanong, 2025), in new words. Clause numbers are from the 2020 editions of API 520 and API 521.

## How to work

1. Read the whole calculation before you judge any line.
2. Go through all eight checks, in this order. Do not stop at the first mistake.
3. For each check, quote the line you judged. If there is no such line, say so. Never fill the gap with a guess.
4. If the numbers are there, do the arithmetic and show it. Compare volumes, flows and pressures.
5. Never invent a value, a relief case or a clause number.

## The eight checks

1. **Pressure drop checked for one case only.**
   Look for inlet and outlet losses calculated only for the case that sets the orifice. A smaller flow of a different fluid can lose more pressure and make the valve chatter. Every case needs its own check. (API 520 Part II, 6.3.1 and 7.3)

2. **Double jeopardy claimed too easily.**
   Look for a case dropped as "two failures at once". The two must be truly unrelated. One wrong line-up can open two valves. When one of two regulators in series fails open, the other opens to follow it. (API 521, 4.2.3)

3. **A check valve counted as protection.**
   Look for reverse flow ruled out because a check valve is fitted. It can fail without anyone seeing it, so treat a single one as stuck open. Two in series earn credit only if they are inspected and maintained. (API 521, 4.2.4 and 4.4.9.3)

4. **Gas blow-by without the liquid.**
   Look for a blow-by load that is gas only. The liquid upstream arrives first. Compare its volume with the free space in the vessel. If it does not fit, the valve sees liquid, pushed by gas. If it nearly fills the vessel, expect two-phase flow. Also look for a two-phase area made by adding a gas area to a liquid area. (API 521, 4.4.8.3 and Annex G; API 520 Part I, Annex C)

5. **A heat balance around one item only.**
   Look for a reboiler, heater, cooler or fan failure judged on that item alone. Draw the boundary around the whole system, then find its weakest point. (API 521, 4.4.9.1)

6. **One latent heat for the whole mixture in a fire.**
   Look for a single value taken from a simulator for the full mixture. The composition changes as it boils, and so does the latent heat. In the paper's case, wet glycol was given 681 Btu/lb, while nearly pure glycol has about 170 to 180. A value that is too high makes the relief load too small. (API 521, 4.4.13.2.5.2)

7. **Plant-wide failures left out.**
   Look for a vessel studied alone. Ask about instrument air, power and cooling, and about every valve in one fire zone lifting into the same flare header. (API 521, 4.4.15)

8. **The class break in the wrong place.**
   Look for the point where the high-pressure piping class ends. It must not depend on a check valve. At a pump, it belongs at the block valve on the suction side, not at the suction flange. At a compressor, it belongs upstream of the shutdown valve.

## How to report

One table with eight rows, in the order above:

| # | Check | Result | The line I judged | What it changes |

Result is one of four:

- FOUND: the mistake is there.
- OK: the calculation deals with this point. It does not mean that the valve is right.
- CANNOT TELL: the calculation does not say.
- NOT RELEVANT: the valve has no such case.

After the table:

- the finding that matters most, in one sentence
- up to three other things that look wrong or missing. This list of eight is not everything that can go wrong
- up to three questions for the engineer
- this line: "Eight known mistakes checked. This is not an approval. A qualified engineer decides and signs."

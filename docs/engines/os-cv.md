# O.S. MAX CV and CV-R Engines

The main O.S. guide in this collection: the **12CV, 15CV and 18CV** families, including every **CV-R**
version found. All figures come from O.S. manuals unless marked otherwise.

- [Settings](#factory-settings) · [Tuning](#tuning) · [Break-in](#break-in) · [Plugs and fuel](#glow-plugs-and-fuel) · [Problems](#common-problems)
- [Full parts lists](../parts/os-cv-parts.md)

## What the letters mean

Worked out by comparing the O.S. parts lists and drawings:

| Code | Meaning |
|---|---|
| CV | The basic engine, for easy sport running |
| CV-**R** | Higher-performance version: more power, more rpm |
| **X** (CV-X, CV-RX) | Recoil (pull) starter |
| **(P)** | Longer crankshaft with a ¼-28 UNF thread, and no drive hub or propeller nut |
| **(S)** | A different crankshaft, supplied without a drive hub |
| **-T** | Two-piece head for **turbo** plugs |
| Hyper | Fitted with a lighter head |

Engines without an X need a starter box or electric starter. Non-(P) engines have an M5 x 0.8 shaft
thread. **Match the clutch and flywheel to your crankshaft.**

## Specifications

| Engine | Capacity | Bore x stroke | Claimed power | Practical rpm | Weight |
|---|---|---|---|---|---|
| 12CV | 2.11 cc | 14.0 x 13.7 mm | 0.56 bhp at 29,000 | 3,000–30,000 | 211 g |
| 12CV-X | 2.11 cc | 14.0 x 13.7 mm | 0.56 bhp at 29,000 | 3,000–30,000 | 269 g |
| 12CV-R | 2.11 cc | 14.0 x 13.7 mm | 1.0 ps at 31,000 | 4,000–36,000 | 200 g |
| 12CV-RX | 2.11 cc | 14.0 x 13.7 mm | 1.0 ps at 31,000 | 4,000–36,000 | 258 g |
| 12CV-R(P) | 2.11 cc | 14.0 x 13.7 mm | 1.0 ps at 31,000 | 4,000–36,000 | 198 g |
| 12CV-R(P)-T | 2.11 cc | 14.0 x 13.7 mm | 1.15 ps at 31,000 | 4,000–36,000 | 200 g |
| 15CV | 2.49 cc | 15.2 x 13.7 mm | 0.68 bhp at 29,000 | 3,000–30,000 | 208 g |
| 15CV-X | 2.49 cc | 15.2 x 13.7 mm | 0.68 bhp at 29,000 | 3,000–30,000 | 266 g |
| 15CV-R | 2.49 cc | 15.2 x 13.7 mm | 1.2 bhp at 31,000 | 4,000–36,000 | 195 g |
| 15CV-RX | 2.49 cc | 15.2 x 13.7 mm | 1.2 bhp at 31,000 | 4,000–36,000 | 253 g |
| 15CV-R(P) | 2.49 cc | 15.2 x 13.7 mm | 1.2 bhp at 31,000 | 4,000–36,000 | 193.2 g |
| 18CV-R(P), 11G | 3.0 cc | 16.0 x 15.0 mm | 1.35 ps at 28,000 | 3,000–32,000 | 235 g |
| 18CV-R, 11J | 3.0 cc | 16.0 x 15.0 mm | 1.35 ps at 28,000 | 3,000–32,000 | 237 g |
| 18CV-RX, 11J | 3.0 cc | 16.0 x 15.0 mm | 1.35 ps at 28,000 | 3,000–32,000 | 295 g |
| 18CV-RX, 11G | 3.0 cc | 16.0 x 15.0 mm | 1.35 ps at 28,000 | 3,000–32,000 | 295.5 g |

Hyper versions of the 12CV and 15CV weigh 190 g, or 248 g with the recoil starter. All versions have
mounting holes 31.4 mm apart across the engine.

**Tamiya link:** Tamiya sold TGX kit 44017 with an O.S. **15CV-X**, and O.S. lists a manifold made for
the TGX. See the [tamiya-tgx](https://github.com/drak42/tamiya-tgx) guides.

## Factory settings

![Factory settings](../images/os-cv-settings.svg)

First find out which carburettor you have. A **lever** on the side means rotary. A **ball link** that
pulls in and out, with a rubber boot, means slide.

| Setting | 10E-R rotary (.12, .15) | 10C slide (.12, .15) | 11J rotary (.18) | 11G slide (.18) |
|---|---|---|---|---|
| Needle valve, open | **2 turns** | **2 turns** | **2 turns** | **2 turns** |
| Mixture control, in from flush | **½ turn** | **2½ turns** | **½ turn** | **1½ turns** (0.8 mm) |
| Gap at idle | About 1.0 mm | 0.3–0.5 mm | About 1.0 mm | 0.3–0.5 mm |

- Count the needle from **gently** closed. Forcing it damages the needle and seat.
- "Flush" means the slotted head is level with the carburettor body. On a rotary carburettor this is
  the screw in the middle of the throttle lever.
- **Will not start?** The later Japanese 15CV-X manual suggests about **1½ turns** on the needle, no
  less, and a gap of about 1.5 mm.
- Use the same figures for the CV and the CV-R. O.S. gives no separate CV-R setting.

These are starting points. The final setting depends on your fuel, plug, pipe and weather.

## Tuning

Tune with the engine warm and the car **driving**. O.S. warns that settings made with no load are wrong
and can wreck the engine.

### 1. Needle valve: top speed

1. Make a full-throttle run on the longest straight you have.
2. Close the needle **30°** and repeat. Use smaller steps as you get close.
3. Stop when the car no longer gets faster.
4. If smoke fades and the car slows, it is too lean. **Throttle down at once, stop, and reopen the
   needle 30°.**

### 2. Mixture control: idle and pick-up

Let it idle for about five seconds, then open the throttle fully.

| What happens | Mixture | Turn the mixture control |
|---|---|---|
| Lots of smoke, slow and rough pick-up | Rich | Clockwise 45–90° |
| Speeds up for a moment, then cuts out | Lean | Anticlockwise 45–90° |
| Quick, smooth pick-up with light smoke | Good | Leave it |

The 15CV-X manual says to stay within **one turn** either side of standard. If you lose your place, go
back to flush and start again.

### 3. Throttle stop: idle speed

If it idles too fast, turn the throttle stop screw anticlockwise. A better mixture often raises the
idle, so check this last.

Finish with both settings **very slightly rich**, as O.S. advises. The best needle setting closes a
little as the engine loosens up.

## Break-in

O.S. gives this for fuel with up to 30% nitro and its tuned silencer.

1. Set the [factory settings](#factory-settings) and use the fuel you will keep using.
2. Start it. Make short runs with the wheels off the ground and the plug still connected. Expect thick
   smoke. Keep the revs low: there is no load.
3. Disconnect the plug and drive on the track, as rich as it will run. If it stalls because it is too
   rich, close the needle **30°**.
4. Use one full tank. Close the needle **30°** and run another.
5. Repeat several times, adding short bursts of full throttle.
6. If it stops at medium speed, close the mixture control **45–90°**.

Do not pull the recoil starter beyond **40 cm**. Repeat the break-in after changing fuel or major parts.

## Glow plugs and fuel

| Engine | Listed with | Others O.S. recommends |
|---|---|---|
| 12CV, 12CV-X, 15CV, 15CV-X | A3 | A5, No.8 |
| 12CV-R, 12CV-RX, 12CV-R(P) | No.8 | A5, A3 |
| 12CV-R(P)-T | **P6 (turbo, hot)** | **P7 (turbo, medium)** |
| 15CV-R, 15CV-RX, 15CV-R(P) | No.8 | A5, A3 |
| 18CV-R, 18CV-RX, 18CV-R(P) | No.8 | A5, R5 |

- **Only the 12CV-R(P)-T takes turbo plugs.** The rest take standard plugs. Never mix them.
- O.S. now sells the A3 as **No.6** and the A5 as **No.10**.
- O.S. lists the 15CV-X with a No.8 on its current product page, but its manuals list the A3.

| Fuel | .12 and .15 | .18 |
|---|---|---|
| Starting nitro | 10–20% | 20% |
| Range | Up to 40% for the 12CV | 10–30% |
| Oil | At least 18% | Not stated in the pages used; 18% is a sensible minimum |

### Head gaskets

The 12CV-R(P)-T and the 18CV-R series have a **0.1 mm** and a **0.2 mm** head gasket.

| Situation | Fit |
|---|---|
| Early break-in, plugs failing, or high nitro | Both gaskets, or the 0.2 mm alone |
| Low nitro | The 0.1 mm alone |

**The English 18CV-R manual differs:** for low nitro it says to remove the 0.1 mm gasket. The table
follows the Japanese 18CV-R manual and the English 12CV-R manual, which agree with each other. A
thinner gasket raises compression, which suits low nitro. After any change, turn the engine over by
hand to check that nothing touches.

## Fitting and care

- **Carburettor:** push it fully down on its seal. Tighten the retainer nut gently until it stops, then
  a further **60–90°**. More than that damages it.
- **Mounting:** use a flat, level mount. A twisted mount bends the crankcase.
- **Pipe:** O.S. names the T-1020 for the 12CV and 15CV families, the T-1030 for the 12CV-R and the
  T-1040 for the 18CV-R.
- **Air filter:** O.S. suggests a new element after each **hour** of running for the type 203 cleaner
  on the 18CV-R. Never run without a filter.
- **After running:** burn off the fuel, then put after-run oil in the engine and turn it over. Do not
  put it in the carburettor: O.S. says it can damage the O-rings.
- **Rear bearing:** it has a plastic cage. If you heat the crankcase to remove it, stay **below 120 °C**.
- **Recoil starter:** never take apart the spring housing. The spring can fly out.

## Common problems

| Problem | Check first |
|---|---|
| Will not start | Plug glows? Fuel reaching the carburettor? Flooded? |
| Recoil starter will not pull | Flooded. Remove the plug and clear the fuel. **Never force it** |
| Unstable idle | Plug type, very high nitro or low oil, very light flywheel, loose silencer |
| Slow to reach full rpm | Not broken in or warmed up, leaking manifold, split fuel tube |
| Poor pick-up | Worn plug, mixture control setting, transmitter exponential |
| Slow to drop to idle | Throttle gap too wide, carburettor not seated |
| Mixture control has no effect | Lost its position: go back to flush, then in by the factory figure |

More in [Troubleshooting](../troubleshooting.md).

## Buying a used one

- Check the family first: **CV and CV-R parts differ** even where they look the same. See
  [the comparison](../parts/os-cv-parts.md#parts-that-differ-between-cv-and-cv-r).
- Turn it over by hand with the plug in. It should be tight at the top of the stroke when cold (general
  practice).
- Rock the crankshaft to feel for bearing play, and look for rust through the exhaust port.
- Confirm that piston sets are available before you buy. Several are discontinued.

## Sources

- O.S. manuals: [12CV and 12CV-X](https://www.os-engines.co.jp/english/line_up/engine/car/manual/12cv_series.pdf), [12CV-R series](https://www.os-engines.co.jp/english/line_up/engine/car/manual/12cv-r_series.pdf), [15CV and 15CV-X](https://www.os-engines.co.jp/english/line_up/engine/car/manual/15cv_series.pdf), [18CV-R series](https://www.os-engines.co.jp/english/line_up/engine/car/manual/18cvr_bh.pdf)
- O.S. 15CV-R manual, hosted by a shop: [15CV-R and 15CV-RX](https://notices.patrickmodelisme.com/telecharger/OS_Engine/OS_Max_15cv-r-cv-rx-manual.pdf)
- O.S. manuals in Japanese: [15CV-X](https://www.os-engines.co.jp/line_up/engine/car/manual/2014/15CV-X_IM.pdf), [18CV-R series](https://www.os-engines.co.jp/line_up/engine/car/manual/2014/18CV-Rseries_IM.pdf)
- O.S. Japan product pages: [15CV-X](https://www.os-engines.co.jp/line_up/engine/car/catalog/11523.htm), [18CV-RX](https://www.os-engines.co.jp/line_up/engine/car/catalog/11880.htm)

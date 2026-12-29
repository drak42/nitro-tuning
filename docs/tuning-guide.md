# Tuning Guide

Aim for the **slightly rich side** of best performance. Fuel carries the oil and much of the cooling,
so a lean engine loses both at once.

![Reading the mixture](images/mixture-guide.svg)

## How the engine works

![Two-stroke cycle](media/two-stroke-cycle.gif)

There is no ignition timing to set. The battery heats the glow plug to start the engine, then
combustion keeps it hot. Mixture, plug, compression and temperature all change when the fuel lights.

The cylinder is slightly tapered, so a good engine feels **tight at the top of the stroke when cold**.
O.S. says this is normal: the correct clearance only appears at running temperature.

## The adjusters

![Carburettor adjusters](images/carburettor-adjusters.svg)

| Adjuster | Also called | Controls |
|---|---|---|
| Needle valve | High-speed needle, HSN, main | Mixture at full throttle |
| Metering needle | Low-speed needle, LSN | Idle and pick-up |
| Mixture control valve | Mid-range needle | Mid-range feel, on some carburettors only |
| Throttle stop screw | Idle screw | How far the throttle closes |

Rotary carburettors, such as the one on the Tamiya FS-15LT, work the same way at full throttle. Their
low-speed adjustment differs, so follow the manual.

### Finding the standard position again

For the O.S. CV and CV-R range, use the [CV factory settings](engines/os-cv.md#factory-settings). On many
other O.S. slide carburettors:

- **Metering needle:** slotted head flush with the ball link body.
- **Throttle gap at idle:** about 0.5 mm. O.S. suggests about 1 mm for the first start.
- **Mixture control valve:** turned in from flush by 1 turn on the 21RG and ½ turn on the 21TM. On the
  CV range it is ½, 1½ or 2½ turns, depending on the carburettor.

## Before you touch a needle

1. Use fresh fuel, a good plug and a clean, oiled air filter.
2. Check for air leaks: fuel tube, tank lid, carburettor seat, manifold and backplate.
3. Check the pressure line from the pipe to the tank.
4. Check the throttle closes and opens fully without binding.
5. Write down the current settings.
6. Warm the engine up by driving. Settings made cold will be wrong when hot.

## Tuning order

![Tuning order](images/tuning-order.svg)

### 1. High speed

1. Make a full-throttle pass on the longest safe straight.
2. Close the needle valve **15°** and repeat.
3. Continue until speed stops improving.
4. If smoke fades and the car slows, it is **too lean**. Slow down and stop at once, then open the
   needle. O.S. says 15° for the 12TG, 30° for the CV range and 30–45° for the
   Speed B21.

### 2. Low speed

Let it idle for about five seconds, then open the throttle fully.

| Response | Mixture | Metering needle |
|---|---|---|
| Lots of smoke, slow or stumbling pick-up | Rich | Close 15° |
| Surges for a moment, then cuts out | Lean | Open 15° |
| Clean, quick pick-up | Good | Leave it |

O.S. allows 15–30° steps on the B21. Recheck the high-speed setting afterwards.

### 3. Idle speed

Use the throttle stop screw to get the lowest steady idle without the clutch dragging. Do not hide a
bad low-speed mixture by raising the idle.

### The pinch test

With the engine hot and idling, pinch the fuel line near the carburettor. This is a common check, not
an O.S. or Tamiya procedure.

| Result | Suggests |
|---|---|
| Runs 2–3 seconds, speeds up slightly, stops | About right (the figure Traxxas gives for one of its engines) |
| Runs on for longer | Low speed rich |
| Stops almost at once | Low speed lean |

Experienced tuners disagree about this test, so trust the pick-up test above first.

## Temperature

Published guides commonly give **about 93–121 °C (200–250 °F)** at the head. The O.S. and Tamiya
manuals used here give **no target temperature**.

Use temperature to spot changes, not as a target:

- Measure the same spot, by the glow plug, straight after a hard run.
- Record it with the weather, fuel and needle settings.
- A sudden rise with less smoke means lean. Stop and open the needle.
- Do not lean an engine just to reach a number. In cold weather, cover part of the head instead.

## Weather, altitude and fuel

![Weather and fuel](images/weather-and-fuel.svg)

Many online charts contradict each other here. The rule is simple: **less oxygen needs less fuel**.
Make changes of 15° or less, and always start a cold day richer than the last warm one.

## Exhaust

![How a tuned pipe works](media/tuned-pipe.gif)

A tuned pipe reflects a pressure wave that pushes escaping mixture back into the cylinder.

- **Shorter** manifold and pipe length: more top end.
- **Longer:** more low and mid-range torque.
- Change length a few millimetres at a time and retune, because the mixture will change too.

## Carburettor reducer

Many .21 engines accept different reducers. For the Speed B21 Adam Drake, O.S. suggests **6.5 mm for
buggy** and **8.0 mm for truggy**. Smaller is smoother and more economical; larger gives more top-end.

## Sources

- [O.S. 12TG Ver.3 manual](https://www.os-engines.co.jp/english/line_up/engine/car/manual/2020/12TGVer.3_EG.pdf)
- [O.S. Speed B21 Adam Drake manual](https://horizonhobby.com/on/demandware.static/-/Sites-horizon-master/default/dw46c9c287/Manuals/OSMG2066-Manual-EN.pdf)
- [O.S. 12CV manual](https://www.os-engines.co.jp/english/line_up/engine/car/manual/12cv_series.pdf) and [21RG manual](https://www.os-engines.co.jp/english/line_up/engine/car/manual/21rg_series.pdf)
- [Traxxas Nitro 4-Tec manual](https://www.manualslib.com/manual/757329/Traxxas-4810.html?page=35): pinch test
- [RCU: nitro engine operating temperatures](https://www.rcuniverse.com/forum/rc-car-general-discussions-179/11625965-nitro-engine-operating-temps-etc.html) and [Radio Control Tips: tuning a nitro engine](https://www.radiocontroltips.com/tuning-a-nitro-engine/)
- Pipe length, idle and weather advice: general two-stroke practice

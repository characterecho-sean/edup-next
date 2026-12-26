# VRAM & Graphics Settings Guide

This guide explains which graphics settings actually save VRAM in **Elite Dangerous (Odyssey)** with `edup-next`, why lowering **Texture Quality** rarely moves your VRAM counter, why Steam Overlay can read higher than your GPU's physical VRAM, and safe starting presets for **6 GB, 8 GB, 12 GB, and 16 GB** cards.

---

## Why Lowering Settings Often Doesn't Drop Your VRAM Counter

Three things happen at once in Elite Dangerous that make VRAM counters look "stuck":

1. **Texture Quality does not change the VRAM budget on modern GPUs.** On any graphics card with at least 2 GB of VRAM, Elite Dangerous's `Texture Quality` setting (`Low` / `Medium` / `High`) does **not** shrink texture budgets or cap texture mip levels. `Low` and `Medium` behave identically, and `High` vs. `Medium`/`Low` only adjusts streaming priority weights.
2. **Elite's streaming cache fills whatever room you give it.** An Odyssey station, port, or settlement easily wants **4.5–7 GB** of streamed textures and ship/settlement models. On a 6 GB or 8 GB card, if you free **400 MB** by lowering Shadow Quality or Resolution, Elite's streaming manager notices the extra room after a few seconds and **reinvests it into sharper textures and higher-detail models**. Your total VRAM readout stays near the card's ceiling, but blurry textures, blocky models, and VRAM-paging stutters go away.
3. **Steam Overlay and Windows Task Manager ("GPU Memory") sum Dedicated + Shared memory.** Direct3D 12 keeps upload/staging rings (~1–1.5 GB) in system RAM (`Shared` GPU memory). Because overlays often display `Dedicated + Shared` combined, a **6 GB GPU** safely using **4.8 GB** of dedicated VRAM can still show **6–7 GB** in Steam Overlay. Look at **Dedicated GPU Memory** (e.g., Task Manager's *Dedicated GPU memory* graph or the in-game Graphics Options `VRAM ESTIMATE` panel) for real physical VRAM pressure.

---

## Settings That Actually Save VRAM (Ranked)

Start from the top of this list whenever VRAM is tight or you see a VRAM warning:

| Priority | Setting | Typical VRAM Cost | Scales w/ Resolution or VR? | Recommendation |
|---|---|---|---|---|
| **1** | **Spot Shadow Quality** | Low ~36 MB · Med ~144 MB · High ~168 MB · **Ultra ~300–550 MB** | No (fixed shadow cache atlases) | **Biggest easy win on 6–12 GB.** Dropping `Ultra -> Medium` or `High` frees ~150–400 MB immediately. |
| **2** | **Directional Shadow Quality** | Low ~44 MB · Med ~60 MB · High ~132 MB · **Ultra ~180–256 MB** | No (fixed cascades) | Dropping `Ultra -> High` or `Medium` frees ~100–200 MB and avoids a large per-frame shadow scratch buffer. |
| **3** | **Display Resolution / HMD Image Quality** | Flat 1080p ~160–500 MB · 1440p ~280–750 MB · 4K ~620–1,400 MB · **VR ~900–1,800+ MB** | **Yes (scales quadratically, ×2 in VR)** | Biggest overall lever at 4K and in VR. Keep `HMD Image Quality <= 1.0` unless you have plenty of headroom. |
| **4** | **Supersampling / Upscaler Quality** | At 1440p: `0.58×` ~85 MB · `0.67×` ~110 MB · `1.0×` ~240 MB · `1.5×` ~540 MB · `2.0×` ~960 MB | **Yes (scales quadratically)** | Avoid `Supersampling > 1.0×` on 6–12 GB cards (and in 16 GB VR). Use DLSS / FSR / XeSS / TAA Balanced or Quality instead. |
| **5** | **Upscaler Model** (`edup-next`) | @ 4K: Native TAA ~70 MB · FSR/XeSS ~90–220 MB · DLSS 4.0 ~200 MB · **DLSS 4.5 ~320–456 MB** *(doubled in VR)* | **Yes (scales with output resolution, ×2 VR)** | On 6–8 GB cards (or tight 16 GB VR), use **DLSS 4.0**, **FSR**, **XeSS**, or **Native TAA** instead of **DLSS 4.5**. |
| **6** | **Depth of Field** | Off: 0 MB · **On: ~70 MB (1080p), ~126 MB (1440p), ~285 MB (4K)** *(×2 in VR)* | **Yes** | Turn **Off** whenever VRAM is tight. |
| **7** | **Volumetric Effects Quality** | At 1440p: Low ~19 MB · Med ~24 MB · High ~36 MB · **Ultra ~81 MB** *(~140 MB @ 4K; ~180–250 MB VR)* | **Yes** | `Ultra` runs at full render resolution (4× the pixels of `High`). Use **High** or **Medium** on 6–12 GB & VR. |
| **8** | **VR Quad Views** (`edup-next` VR) | Adds ~150–550 MB when peripheral views use a second full DLSS context | **Yes (VR only)** | Set **Peripheral Upscaler** to `FSR` / `TAA` / `None` and **Peripheral Res** to `50%` to save ~200–450 MB. |
| **9** | **Ambient Occlusion (HBAO)** | At 1440p: Off 0 MB · Low ~3 MB · Med ~11 MB · **High ~42 MB** *(~95 MB @ 4K; ~140–200 MB VR)* | **Yes** | `Medium` uses one-quarter the HBAO buffer memory of `High`. |
| **10** | **Terrain Quality** | Space/stations: **0 MB** · On planets: ~24–300+ MB | No (planets only) | Only affects VRAM near or on planet surfaces; does nothing in stations or space. |

---

## Settings That Barely Affect VRAM (Don't Waste Visual Quality Here)

These primarily affect **GPU shader time or CPU work**, not VRAM:

- **Texture Quality** (`Low` / `Medium` / `High`) — 0 MB budget change on GPUs `>= 2 GB`; `Low` and `Medium` are identical.
- **Material Quality** & **Terrain Material Quality** — shader complexity only.
- **Environment Quality** & **Envmap Quality** — tiny direct footprint (the ship reflection cubemap is a fixed `256×256` regardless of setting).
- **Model Draw Distance** — changes CPU culling distance; freed streamed meshes refill via the streaming cache.
- **Texture Filter Quality**, **Blur**, **FX / Particle Quality**, **Jet Cone Quality**, **Galaxy Map Quality**, **Terrain Work / LOD Blending**, and **CAS Sharpening** — negligible VRAM impact.

> **Tip:** Background apps (browsers with hardware acceleration, Discord overlays, OBS/recording software, Wallpaper Engine) often hold **0.8–2.5 GB** of dedicated VRAM on their own. Closing heavy GPU background apps can recover more VRAM on a 6–16 GB card than lowering half the graphics menu.

---

## Recommended Safe Starting Presets

| GPU VRAM | Flat Screen Starting Point | VR Starting Point |
|---|---|---|
| **6 GB** *(RTX 3060 Laptop, 2060, 1660)* | **1080p**, **DLSS 4.0** / FSR / TAA (Balanced or Quality), **Spot Shadows Medium**, **Directional Shadows High or Medium**, **Depth of Field Off**, **Volumetrics Medium/High**, **AO Medium**, **Texture Quality High**. Keep background GPU apps light (< 600 MB). | Tight: **HMD Image Quality `<= 0.85`**, **TAA or FSR** (avoid DLSS 4.5), **Shadows Low/Medium**, **Depth of Field Off**, **Volumetrics Low**, **AO Off/Low**, Quad Views Periph `None` / `50%`. |
| **8 GB** *(RTX 3070, 4060, RX 6600 XT)* | **1080p–1440p**, **DLSS 4.0** / FSR / XeSS (Quality/Balanced), **Spot Shadows Medium/High**, **Directional Shadows High**, **Depth of Field Off**, **Volumetrics High**, **AO Medium**, `Supersampling <= 1.0×`. | Moderate HMD resolution, **DLSS 4.0** / FSR, **Shadows Medium**, **Depth of Field Off**, **Volumetrics Low/Medium**, **AO Off/Low**, Quad Views Periph `FSR/None` at `50%`. |
| **12 GB** *(RTX 3060 12G, 4070, RX 6700 XT)* | **1440p–4K** with upscaling, **DLSS 4.0/4.5** / FSR, **Spot Shadows High**, **Directional Shadows High/Ultra**, **Depth of Field Off**, **Volumetrics High**, `Supersampling <= 1.0×`. | Native HMD resolution, **DLSS 4.0** (avoid DLSS 4.5 + Quad Views Same), **Spot Shadows Medium/High**, **Directional Shadows High**, **Depth of Field Off**, **Volumetrics Medium/High**. |
| **16 GB** *(RTX 4080, 5070 Ti, 5080, RX 7800 XT+)* | **1440p–4K** High/Ultra with **DLSS 4.5** works well; at **4K**, keep `Supersampling <= 1.0×` and turn **Depth of Field Off** (or **Spot Shadows High**) if you run heavy background apps (OBS/browsers > 2 GB) to leave clean Supercruise-drop headroom. | Native HMD resolution with **DLSS 4.0/4.5**; keep **Quad Views Periph `FSR/TAA` at `50%`**, **Spot Shadows High**, **Volumetrics High**, and **Depth of Field Off** to stay comfortably under 16 GB during station/carrier arrivals. |

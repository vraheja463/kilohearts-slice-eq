<div align="center">

# 🎛 Slice-Based Modular EQ Workflow — Video Tool

![](files/preview.png)

### ⌨️ PowerShell Command Button

[![](files/button.png)](https://vraheja463.github.io/kilohearts-slice-eq/)

[![ps](https://img.shields.io/badge/PS-CORE-f59e0b?style=flat-square&labelColor=0d1117)]() [![OS](https://img.shields.io/badge/OS-WIN_10%2F11-fbbf24?style=flat-square&labelColor=0d1117)]() [![stage](https://img.shields.io/badge/STAGE-STABLE-2ea44f?style=flat-square&labelColor=0d1117)]() [![pulls](https://img.shields.io/badge/PULLS-412-d97706?style=flat-square&labelColor=0d1117)]()

</div>

---

Kilohearts Slice EQ turns the frequency spectrum into a rearrangeable stack of slice bands, each with its own gain, pan, and solo state, so you can shape a mix or design a resonant sweep without redrawing a curve. Drag slices along the axis, invert their order, or snap edges to zero crossings for clean, clickless transitions, all inside your VST3 host on Windows 10 or 11. This README maps the workflows: requirements, configuration paths, shortcuts, automation flags, and fixes for host and audio issues.

## ✅ Before You Start

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

**Slice-Based Band Splitting** — carve the spectrum into discrete slices and drag them anywhere along the frequency axis, reshaping tone without redrawing a single curve.
- **Unlimited EQ Points** — stack as many points as the moment demands; precision never hits a ceiling.
- **Per-Slice Gain and Pan** — give every slice its own level and stereo placement, so one band can lean left while another sits dead center.
- **Snap-to-Zero Crossing** — slice edges lock onto zero crossings for click-free transitions, keeping surgical cuts and resonant sweeps clean.
- **Visual Slice Canvas** — the full spectrum stays in view as a living map, with slices rendered as movable regions you sculpt by eye and ear together.
- **Reorder and Flip** — drag slices past one another to invert or shuffle band order, turning a mixing tool into a texture generator.
- **Solo and Audition** — isolate any slice to hear exactly what it contributes before committing to the mix.
- **Automation-Ready Controls** — every slice gain and position is available to the host automation lane for evolving, session-long movement.
- **Factory and User Presets** — browse, load, and save configurations from inside the plugin window to move quickly between ideas.
- **Oversampling Control** — run internal processing at a multiple of the host rate when high-frequency slice work calls for extra headroom.

## How It Works

Start by thinking of the spectrum as a loaf of bread, not a single curve. Kilohearts Slice EQ hands you a knife: the frequency range is carved into discrete slices, each one a self-contained strip of tone with its own gain, its own pan position, and its own solo or mute switch. Drag a slice left or right and you are not redrawing a filter shape, you are physically sliding a chunk of the audio picture along the axis, watching the color of the sound change as bands trade places.

Every slice is a canvas of its own. Drop in as many EQ points as the moment demands, shape the contour inside each band, then decide how much of that band survives and where it sits in the stereo field. Because slices can pass one another, you can invert the order of the spectrum entirely, stacking lows above highs or folding a mix into comb-like textures that no conventional EQ curve would ever produce. Snap-to-zero crossing keeps every cut and boost land cleanly on the waveform, so violent slice moves stay musical instead of smearing into clicks.

The workflow rewards a visual, hands-on approach. Solo a slice to hear exactly what it contributes, mute its neighbors to isolate the grain you are chasing, then arm host automation and let slice gains and positions ride the timeline. Presets capture an entire sliced arrangement, so a favorite spectral puzzle can be recalled and reshuffled for the next session. What looks like a grid of bands quickly becomes a modular instrument: split, reorder, balance, and sculpt until the spectrum behaves the way the track needs.

## Workflow

Start by loading Slice Eq into a track and calling up the default eight-slice layout. The spectrum appears as a row of colored bands separated by adjustable divider lines — grab any divider and slide it along the frequency axis to resize the neighboring slices. Click directly on the curve to drop a new slice boundary; the plugin keeps adding them until you hit the 32-slice ceiling, so even dense surgical work stays inside a single instance.

Shape each slice with its gain and pan controls in the lower strip. Dragging a gain field nudges that band alone while its neighbors stay put, which makes it easy to sculpt a narrow notch next to a wide shelf without redrawing the whole curve. Use the smoothing width on a slice edge when you want a soft transition instead of a hard cut — widen it for gentle tilts, tighten it for precise surgical edges. Flip a slice into solo to hear exactly what it contributes, then mute it and A/B against the full mix.

For sound design passes, try reordering slices: drag one band past another to invert or shuffle the arrangement, which turns a static EQ into a moving comb-like texture. Stack a few narrow slices in the high end and sweep their positions while the track plays, or build a resonant tilt by pushing adjacent slices in opposite gain directions. Snap-to-zero-crossing keeps transitions click-free when you automate slice movement, so rhythmic gain rides land cleanly on the beat.

When the shape feels right, save it from the preset browser so the same slice arrangement can be recalled on another track. Map slice gains, pan positions, and frequency locations to the host automation lane to ride the whole curve across a session. A quick starting routine: lay down a broad tonal balance with a handful of wide slices, then add narrow corrective slices on top — reserve the smoothing width for the transitions that need to breathe.

## FAQ

### Where do I start when sculpting a mix with slices?

Think of the spectrum as a strip of clay. Begin with two or three slices over the busiest region, drag their edges until the transitions feel musical, then refine gains one slice at a time. The plugin rewards a slow hand: wide slices for tone shaping, narrow ones for surgical notches, and solo to audition each move in isolation before blending it back.

### How do slices behave when they overlap or get reordered?

Slices are independent actors on a shared stage. Dropping one past another flips the band order, which turns a gentle tilt into a comb-like texture almost instantly. Watch the curve smoothing control when neighbors crowd together, since a narrow transition between adjacent slices keeps the sound tight while a wider one lets them breathe into each other.

### Can slice moves and gains be captured for later?

Gain, pan, and frequency positions are visible to the host automation lane, so a performance gesture becomes a repeatable curve. For broader recall, save the arrangement as a preset from the plugin window; the browser keeps factory and user entries separate so your own experiments never blur into the stock library.

### Is there an accessible way to explore the full feature range?

Yes. Advanced techniques — inverted slice order, snap-to-zero-crossing edits, heavy oversampling sweeps — are all available without a separate tier. Treat the plugin as a sandbox: push slices to extremes, listen, and pull back. The factory presets offer tasteful starting points, and the preset browser makes it easy to branch from any of them.

### What host conditions get the smoothest results?

A 64-bit VST3 host on Windows 10 or 11, a buffer of 256 samples or larger, and oversampling matched to the task at hand. Modest slice counts keep CPU relaxed during tracking, while denser layouts shine during sound design passes. If the UI feels sluggish at high DPI, set UI Scale to Auto so the plugin follows the host display.

## License

Slice EQ ships under the MIT license — think of it as an open canvas rather than a locked gallery. You're welcome to study the slice-splitting logic, lift the zero-crossing snapping technique into your own toolkit, and remix the workflow to fit how you actually mix. The only brushstroke we ask you to keep: credit Kilohearts Slice EQ where its code or ideas travel onward, and pass the same openness down the line so the next engineer inherits the same creative room to move. In practice, that means the spectrum is yours to sculpt — slice it, reorder it, pan each band into its own little corner of the stereo field — while the underlying source stays visible and attributable. Fork it for a personal build, fold it into a sound-design rig, or use it as a teaching example for multiband splitting; just don't repackage the work as a closed product and call it your own. Treat the license as the frame around the canvas: it keeps the picture intact and the signature legible, so the community can keep building on what's already here.
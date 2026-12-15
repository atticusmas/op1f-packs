# atticusmas's OP-1 Field packs

[![Ko-fi: tips welcome](https://img.shields.io/badge/Ko--fi-tips%20welcome-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/antinomicus)

Packs for [open-field](https://github.com/LaP0573/open-field), the unofficial extras for the OP-1 Field on **OS 1.7.3**. Each pack lives in its own repository, with its source, its built `.pack` file, how it was tested and how to build it. This page only points to them.

Not affiliated with Teenage Engineering. The screens below are the OP-1 Field's own, from the emulator or the unit.

**To install a pack:** download its `.pack` from its repository, open open-field's [install page](https://lap0573.github.io/open-field/), connect the OP-1 Field, press **+** and choose the file.

## Tape

### [vtape](https://github.com/atticusmas/open-field-vtape)
24 tapes in TE's own tape list: 16 more under TE's eight, each on a fixed row. NEW, LOAD, NAME, DELETE and CLONE work on every row, CLONE past eight into the first free row, keeping the original's tempo and mixer. Names typed with the keys.

![vtape](demos/vtape.gif)

### [tempo snap](https://github.com/atticusmas/open-field-temposnap)
Sets the tape's tempo from what is recorded on it. On TE's tempo screen with the tape stopped, a click of the blue knob listens to the loop (or the take under the head) and offers its tempo. Version 2: REWRITE TAPE then moves the recording by less than a bar so that bar 1 lands on TE's own grid, with TE's undo.

![tempo snap](demos/temposnap.gif)

### [speedlock](https://github.com/atticusmas/open-field-speedlock)
Locks in the tape's varispeed. Found a speed you like with the grey knob? speedlock rewrites every track at that speed through TE's own resampler, sets the tempo to match and puts the speed back to +0, with undo. Tracks 5-8 lock too with 8 tracks 14.

![speedlock](demos/speedlock.gif)

### [stretch](https://github.com/atticusmas/open-field-stretch)
Changes the tape's tempo with its pitch kept, or its key with its tempo kept, and writes it into the tape: every track, the clips, the loop and the tempo, with TE's undo. Tracks 5-8 too with 8 tracks 14. It rewrites tape audio: back the tape up first.

![stretch](demos/stretch.gif)

### [fit](https://github.com/atticusmas/open-field-fit)
Brings one take to the tape's tempo. Set TE's loop round a break recorded at its own tempo, click the grey knob on the tempo screen: fit hears its bars and rewrites the take onto the tape's grid, every hit kept as played (KEEP) or through TE's resampler (TAPE). It rewrites tape audio: back the tape up first.

![fit](demos/fit.gif)

### [loopend](https://github.com/atticusmas/open-field-loopend)
Shift + STOP twice: the tape head goes to the loop's end, the mirror of TE's double STOP to the loop's start.

![loopend](demos/loopend.gif)

## Sound

### [guitar](https://github.com/atticusmas/open-field-guitar)
An acoustic guitar engine on TE's amp engine: the line input made to sound mic'd.

![guitar](demos/guitar.gif)

### [amps](https://github.com/atticusmas/open-field-amps)
Two guitar effects in TE's effect lists: porta, a Porta 424 channel (its trim pushed into op-amp clipping, its EQ, the cassette), and amp, six amp voicings with their cabinets. Each on TE's own effect page.

![amps](demos/amps.gif)

### [lathe](https://github.com/atticusmas/open-field-lathe)
A passive program equaliser after the 1950s tube program EQs, in TE's effect lists, on the master and on fx train's wagons: low boost and atten at one frequency, a high peak with its width, a high cut. Its page is TE's own master EQ page with the response painted over it. About 1.6 MB, nearly all pre-computed filter tables: far cheaper on the CPU than working the network out live.

![lathe](demos/lathe.gif)

### [meatball](https://github.com/atticusmas/open-field-meatball) (beta)
An envelope filter modelled on the Lovetone Meatball's circuit, in TE's effect lists: LP, BP and HP, four ranges, a sweep that opens or closes with each note, BLEND, on a pedal-panel page. A beta: tested in the emulator; one tester reports it works well on their unit.

![meatball](demos/meatball.gif)

### [junop1](https://github.com/atticusmas/open-field-junop1)
A Juno synth engine fitted to a Roland JU-06A, both its JUNO-106 and JUNO-60 sides: one DCO, the Juno's filter, envelope and LFO, and the JU-06A's 128 factory patches on one knob.

![junop1](demos/junop1.gif)

### [drumchop](https://github.com/atticusmas/open-field-drumchop)
TE's drum sampler page, souped up: the same page, plus a CHOP view that cuts the kit's sample onto the 24 keys (by its hits, in equal parts, on the tape's beat or by your taps), cuts you can move and a trim before chopping, a tape cut dropped straight in and chopped, copy and paste of a key, any knob held to set its value on every key, every key snapped to zero crossings, and a dark mode. Install regguard with it.

![drumchop](demos/drumchop.gif)

## Sequencer

### [loom](https://github.com/atticusmas/open-field-loom)
TE's own ENDLESS sequencer with a step back and a bank: walk back through the steps with shift + ochre and play over any step, a step's velocity, a transpose on the grey knob, undo, and sixteen named slots a side on the ochre click. It also keeps the unit off TE's own ENDLESS crash.

![loom](demos/loom.gif)

## Tidy

### [hide engines](https://github.com/atticusmas/open-field-hide-engines)
Takes TE's engines you don't use out of the engine lists (amp kept by default; dbox on the drum side). Bring any back from the settings.

![hide engines](demos/hide-engines.gif)

## Safety

### [regguard](https://github.com/atticusmas/open-field-regguard)
Closes a window for a crash inside the OP-1 Field's own firmware: it grows the unit's list of saveable objects once at the start, so a long save cannot meet the list being moved. Install it with drumchop, and with any large set of packs.

## For developers

### [watchdog](https://github.com/atticusmas/open-field-watchdog)
For anyone chasing a freeze or crash that leaves no trace: the unit resets itself on a freeze, and the next start writes a record of where it stopped.

### [op1emu](https://github.com/atticusmas/op1emu)
An OP-1 Field emulator for testing packs on a computer. Code only: bring your own firmware and unit files.

## Licence

Each pack has its own licence in its repository (MIT). This page and its GIFs: MIT.

# Testing multiKey

## v0.9.1 checks (Volume knob, new text)
- [ ] The text above the sample list reads "drop a folder or single oneshot" on one line, right-aligned, without overlapping the version label
- [ ] The Volume knob sits at the right edge of the device on every tab and is fully visible
- [ ] Turning it changes the level smoothly (no clicks, no zipper noise); fully down = silence; default is 0 dB
- [ ] Double-clicking resets it to 0 dB (Live default); it can be automated and stays put after save and reopen
- [ ] Playing a loud chord at 0 dB still has headroom, as with the old fader (the -10 dB trim is unchanged)

## v0.9 checks (Stop, Advanced, new layout)
- [ ] Device is narrower; nothing is cut off on the Global, Sound and Zones tabs; the Volume fader is fully visible
- [ ] Global tab on load: only the envelope, Spread, Transpose and the **+ Advanced** button. Chord window, Seed, Re-roll, Vel > Vol and Wheel range are hidden
- [ ] Click **+ Advanced**: the second row appears and the button reads "- Advanced". Click again: it hides
- [ ] Open Advanced, switch to Sound and Zones and back: the row only shows on the Global tab, and is still open when you return
- [ ] Open Advanced, save the set, reopen: Advanced is closed again, but Vel > Vol, Wheel range, Chord window and Seed keep their values
- [ ] The Advanced controls still work (Re-roll gives new numbers, Seed on repeats the same picks, Chord window 0 vs 30 ms, Vel > Vol 0% = all notes same loudness)
- [ ] **Preview** is at the top left of the waveform; **Stop** is next to it. Preview a long sound, press Stop: it fades out with the Release time
- [ ] Preview a short sound and let it finish: nothing hangs; preview twice quickly: no stuck note
- [ ] **Remove** is at the bottom right of the waveform and still removes only the selected sound
- [ ] Dropping a folder or several files onto the middle of the waveform works. Dropping on the strips with the buttons does nothing (and does not crash)
- [ ] Zones tab: the keyboard picture, the white crossfade areas and the Low / Mid / High list selector still line up; the text under the Crossfade dial is readable
- [ ] Load folder, Add file and Clear all (bottom row) fit and work

## v0.8 checks (Remove button, Clear all)
- [ ] Load 5+ sounds, pick one in the dropdown, click **Remove**: only that sound disappears; the next one becomes selected; the count drops by one
- [ ] Remove the last sound in the list: the previous one becomes selected
- [ ] Remove until the list is empty: waveform blanks, label says to drop a folder, no crash; notes make no sound
- [ ] Play notes while removing a sound (also one that is ringing): no crash
- [ ] Solo on, then Remove: Solo moves to the newly selected sound
- [ ] Zones on: Remove only touches the sound in the zone you're looking at; other zones are untouched
- [ ] Save, reopen: the removed sound stays gone and the others (with their settings) are back
- [ ] The four buttons (Load folder, Add file, Remove, Clear all) fit and read well; Clear all still empties everything
- [ ] Removed sounds never get picked again by the random pick

## v0.7 checks (crash fix)
- [ ] Drag 10-20 files at once onto the waveform, several times in a row: no crash; all files appear in the list
- [ ] Same while a MIDI clip is playing notes
- [ ] Drop a folder, then another folder (replaces): no crash
- [ ] Zones on: fill each zone, replace a zone while playing: no crash
- [ ] Save, reopen: everything comes back (pool is rebuilt compactly here)

## v0.6.1 checks
- [ ] **Load sounds, save, close, reopen: the sounds are back** (if not, copy any "multiKey:" lines from the Max Console)
- [ ] Preview button on the waveform's top-right corner works from any tab
- [ ] Solo turns blue when on; clicking it again or pressing Reset turns it off

## v0.6 checks
- [ ] **Save, close, reopen the set: samples (and zones, per-sound settings) come back**
- [ ] Preview plays the selected sound once at its original pitch
- [ ] Solo: every note plays the selected sound; changing the selection changes the soloed sound; "SOLO" appears next to the sample count
- [ ] High zone sounds an octave lower than before

## v0.5 checks
- [ ] Zones Off: everything behaves like v0.4 (one pool); the Low/Mid/High selector under the list is hidden
- [ ] Zones On: the selector appears; dropping/loading a folder fills only the selected zone; the list shows only that zone
- [ ] Play across the keyboard: Low sounds below C2, Mid C2-B3, High from C4
- [ ] Crossfade 0: hard borders. Crossfade 6: near C2 / C4 you hear a mix of both zones, more of the neighbour the closer you are to the border
- [ ] The white crossfade areas on the keyboard picture grow and shrink with the knob
- [ ] Empty zone: notes there borrow from the nearest filled zone (no silence)
- [ ] Clear with Zones on clears only the selected zone
- [ ] Save / reopen: zones and their sounds come back

## v0.4 checks
- [ ] Device loads with the new layout; Global tab is shown and the Sound tab controls are hidden
- [ ] Dropping a folder or file onto the waveform still works
- [ ] The waveform shows the sound selected in the dropdown
- [ ] Sound tab: Volume and Transpose change only the selected sound (play notes to check); Reset puts it back
- [ ] Switching sounds in the dropdown updates the Sound tab values
- [ ] Save, close and reopen the set: samples and per-sound settings come back

## v0.3.1 checks
- [ ] Loading samples no longer crashes
- [ ] Notes still play normally (the MIDI input was rewritten)
- [ ] Per-note bends: draw different pitch curves on two notes of a chord in the Note Expression tab; each note bends on its own
- [ ] Pitch wheel on a normal keyboard still bends everything

## v0.3 checks
- [ ] Volume feels right now (another -3 dB)
- [ ] Normal pitch wheel bends all notes; *Wheel* range changes how far
- [ ] MPE controller (or MPE pitch curves drawn in a clip): each note bends on its own
- [ ] Bend sounds smooth, with no zipper/stepping
- [ ] A note that's released doesn't jump when the next note on the same channel bends
- [ ] If per-note bends don't arrive: right-click the device title, check MPE is enabled, and report back

## v0.2 checks
- [ ] Re-roll gives a new number every click (no longer stuck at 256)
- [ ] Chords no longer distort at the default volume
- [ ] Spread at 0%: all notes centred. At 100%: notes land all over the stereo field
- [ ] Seed on + Spread: same panning on every playback from the same position

## Full checklist (v0.1)

Live 12 Suite, macOS. Report what happens at each step. If something fails, open the Max Console (*Max → Window → Max Console*, or right-click the device title → *Edit*, then Window → Max Console) and copy any red errors.

## 1. Load
- [ ] Drag `device/multiKey.amxd` onto a MIDI track. Does it load without errors?
- [ ] Does the device show the UI (drop area, dials, Seed controls, volume fader)?

> If the device doesn't load or looks empty, try the fallback: create an empty **Max Instrument**, click its edit button, open `device/multiKey.maxpat` in Max, *Select All → Copy*, paste into the empty device's editor, then save it next to the other files.

## 2. Samples
- [ ] Drop a folder of one-shots onto the drop area. Does the count update and the menu list the files?
- [ ] *Load folder* button: does a dialog open and load the folder?
- [ ] *Add file*: does it add one sample?
- [ ] *Clear*: does it empty the pool?

## 3. Playing
- [ ] Play single notes. Is each one a random one-shot?
- [ ] Is C3 the original pitch, and are other notes in tune?
- [ ] Play chords by hand. Are the notes different samples?
- [ ] **Program a chord in a MIDI clip** (all notes on the same start). Does each note get a different sample? (This is the main bug we're fixing.)
- [ ] Chord with more notes than samples (e.g. 2 samples, 4-note chord): no dropouts?
- [ ] Mono and stereo samples: both play on both speakers?
- [ ] Samples at 44.1 kHz vs 48 kHz: same pitch?

## 4. Controls
- [ ] Attack / Decay / Sustain / Release behave as expected.
- [ ] Velocity knob: 0% = all notes the same loudness, 100% = very dynamic.
- [ ] Transpose shifts everything by semitones.
- [ ] Chord window at 0 ms: hand-played chords can repeat samples again. At 60 ms: quick arpeggios get dealt like a chord.

## 5. Seed
- [ ] Seed off: a looping clip gives different picks each time.
- [ ] Seed on: play a clip from the same position twice. Are the picks identical?
- [ ] Re-roll: are the picks different, and do they stay consistent afterwards?
- [ ] Bounce/freeze the track twice with Seed on. Do the renders match?

## 6. Save / reload
- [ ] Save the set, close it and reopen it. Are the samples still loaded?
- [ ] Two multiKeys on two tracks with different folders: do they stay independent?

## Feel (most important)
- Does it feel tight when playing? Any latency or flams?
- What's missing or annoying in the first 10 minutes?

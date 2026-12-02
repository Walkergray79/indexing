Quiet-Zone Indexing: README
Version: 2 December 2026

WHAT IT IS
A standalone web app (index.html) that sets rear-mech indexing to the centre of its tolerance band by measuring drivetrain noise with the phone's microphone and an FFT, instead of judging it by ear.

HOW IT WORKS
- You sweep the barrel adjuster (or electronic micro-adjust) through a set of positions, for example -1 to +1 turn in 1/4-turn steps, holding a steady cadence for about 15 s at each one.
- At each position the app measures the median noise energy in a high band (default 1.5 to 8 kHz). When the chain rubs a neighbouring cog it adds broadband noise there.
- Plotting noise against position gives a valley. The app finds both edges of the quiet zone and recommends its centre.
- The result tells you the move FROM WHERE YOU FINISH THE SWEEP, shown as a pie with a direction arrow, and also gives the position relative to where you started.
- Cadence is read from the chain-mesh tone (cadence x chainring teeth / 60, plus harmonics), so no sensor is needed. Any position where cadence drifted more than 4% is flagged.

THE FIVE STEPS IN THE APP
1. Prep: checklist covering hanger alignment, a clean and lubed chain, free cable, B-tension and limit screws, a quiet room, the phone fixed 20 to 30 cm behind the rear mech, and the chain on a middle cog in the big ring.
2. Set up: target cadence, chainring teeth, test cog, start position, step size, number of positions, seconds per position, settle time.
3. Sweep: live cadence (green within 3 rpm of target, amber within 6, magenta beyond), ring timer, beeps at each change, live spectrogram, and the quiet-zone curve building as you go.
4. Results: the move to make (pie and arrow), the noise vs position chart, quietest vs noisiest spectrum, a spectrogram of the whole run, checks, and a per-position table. Each sweep can be saved as a .wav file.
5. Verify: repeat on the second-smallest and second-largest cogs. If the quiet-zone centre moves by more than one step between cogs, suspect the hanger rather than the indexing.

DIRECTION CONVENTION
+ = more cable tension = barrel unscrewed outward = chain moves toward the bigger cogs.
The pie is drawn looking at the end of the barrel where the cable housing goes in. From there, out is anticlockwise. Check this against your mech the first time; an inline adjuster on the cable can feel reversed.

HOSTING (needed for the mic)
The mic only works over https, not when the file is opened directly.
GitHub Pages:
1. Create a new public repo, for example "indexing".
2. Add file > Upload files > index.html.
3. Settings > Pages > Deploy from a branch > main, / (root) > Save.
4. Open https://<username>.github.io/indexing/ on the phone, then Share > Add to Home Screen.
Alternative: drag the file onto app.netlify.com/drop from a computer.

NOTES
- The app asks the browser to turn off auto-gain and noise suppression. If the phone refuses (iPhones may), it normalises the rubbing band to the 60 to 800 Hz drive noise automatically.
- The Results step can also analyse a saved recording. It finds the 4 kHz beeps to line up the positions.
- "Try a simulated sweep" generates fake data to demo the analysis.
- Settings, checklist and per-cog history are kept in the phone browser's local storage.
- A no-mic version also exists as a Claude artifact (record with the phone's voice recorder, then upload): https://claude.ai/artifact/XFzKFvuxXB5tMphxjbuXn7


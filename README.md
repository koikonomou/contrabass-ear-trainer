# 🎻 Contrabass Ear Trainer

**[→ Open the app](https://koikonomou.github.io/contrabass-ear-trainer/)**

The double bass has no frets, a neck roughly the length of your arm, and absolutely
no interest in telling you where the notes are. You have to learn that part yourself —
which, as a researcher, is the only way I know how to work anyway.

If you've just picked up the bass and stumbled onto this page: welcome. I made this
because I needed it, and if it's useful to you too, that makes me very happy.

---

## What's in it

**Name it** — A note plays. What was it? Just you, your ears, and four buttons.

**Find it** — A note plays. Now show me where your hand goes. Tap the spot on the
fingerboard.

**Read it** — A note appears on the staff. Same question: where does your hand go?
This is the one that turns bass clef from "a puzzle" into "a position."

**Metronome** — Pick a scale and a tempo, press Play, and hear the scale in time
with the metronome. Good for warming up or for just poking at it.

**Photo** — Take a photo of printed music, or choose one from your library. The notes
appear on a staff under each line of the photo; if one was misread, tap it and fix it. Press Play: four clicks
count you in, and the piano plays the line as written (or the bass, pizz or arco),
with the metronome if you like. The photo never leaves your phone.

---

## Settings

| | |
|---|---|
| **Scales** | All 15 major scales (C, F, B♭, E♭, A♭, D♭, G♭, C♭, G, D, A, E, B, F♯, C♯), one octave each |
| **Note names** | A B C  · Ντο Ρε Μι |
| **Fingerings** | As taught in class: strings and fingers for every note, from the teacher's "Major Scales for Upright Bass in All Keys" (alternatives such as 2/1 shown as written) |

---

## Getting it on your phone

There's nothing to install, really.

- **iPhone** — open it in Safari, then **Share → Add to Home Screen**
- **Android** — Chrome menu → **Add to Home screen**
- **Desktop** — a bookmark will do fine

Headphones are strongly recommended. Phone speakers and low E have never been friends.

---

## Under the hood

One file. `index.html`. No build step, no server, no framework, no accounts,
no tracking, no cookie banner asking you about your legitimate interests.

Your progress is stored in your browser's local storage, which means it never leaves
your device — and also means that clearing your browser data wipes it. Fair trade.

The Photo tab loads two more files the first time you use it: the music reader (a
22 MB neural network that runs right in your browser, so the photo is never uploaded)
and the piano sounds.

---

## Sound credits

The pizzicato recordings (mezzo-forte, one per string position) come from the
[University of Iowa Musical Instrument Samples](https://theremin.music.uiowa.edu/MISdoublebass.html),
recorded at the Electronic Music Studios by Lawrence Fritts and staff, and shared
freely for any project without restrictions. Huge thanks to them — a real bass makes
all the difference.

I trimmed them, matched the loudness, encoded them to MP3, and the browser retunes
each note from its measured pitch.

The piano in the Photo tab is a Steinway model B played by Evan Mazunik, from the same
[University of Iowa collection](https://theremin.music.uiowa.edu/MISpiano.html): one
recording every three semitones, with only the mains hum taken out.

## Reading music from photos

The music reader follows the end-to-end method of Jorge Calvo-Zaragoza and David Rizo
(*End-to-End Neural Optical Music Recognition of Monophonic Scores*, Applied Sciences
2018; *Camera-PrIMuS*, ISMIR 2018). This network was trained from scratch on music
drawn with [Verovio](https://www.verovio.org).

---

## A word of honesty

I'm a beginner too. The fingerings are the standard Simandl suggestions, not gospel,
and your teacher's advice beats mine every time. If you spot something wrong — a bad
note, a bad position, a bug — please open an issue. I'd rather know.

Now go practice. 🎶

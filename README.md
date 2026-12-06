# 🎻 Contrabass Ear Trainer

**[→ Open the app](https://koikonomou.github.io/contrabass-ear-trainer/)**

The double bass has no frets, a neck roughly the length of your arm, and absolutely
no interest in telling you where the notes are. You have to learn that part yourself —
which, as a researcher, is the only way I know how to work anyway.

If you've just picked up the bass and stumbled onto this page: welcome. I made this
because I needed it, and if it's useful to you too, that makes me very happy.

---

## What's in it

The start screen has one big tile for each kind of practice. Tap a tile to open it, pick
the scale (or the chord) at the top, and the arrow takes you back.

**Name it** — A note plays. What was it? Just you, your ears, and four buttons.

**Find it** — A note plays. Now show me where your hand goes. Tap the spot on the
fingerboard.

**Read it** — A note appears on the staff. Same question: where does your hand go?
This is the one that turns bass clef from "a puzzle" into "a position."

**Tap & hear** — The whole fingerboard, from the nut up to the octave. Tap any spot and hear
how that note should sound, with its name and its place on the staff.

**Scales** — Pick a scale (major or minor) and a tempo, press Play, and hear the scale in time
with the metronome. Good for warming up or for just poking at it.

**Chords** — All 72 chords of Paul's table: pick any of the 12 roots and a chord type
(Maj7, m7, 7, m7♭5, 7(♭9,♭13), 7(♭9,13)).
You see the chord's notes and its arpeggio with fingerings, press Play for a one-minute
chord pad from Paul Del Nero's *Playing the Changes*, and play along. "Hear the arpeggio"
plays it on the bass first, so you know what to practise.

**Photo** *(under development)* — Take a photo of a page of printed music, or choose one
from your library. The whole page is read and written out again as one score. Notes the
reader is not sure about are marked in orange. Tap a note to fix it, or tap the clef to fix
the key signature. If a part came out wrong, open the photo, draw a circle around that part,
and it is read again. Press Play to hear it on the piano (or the bass, pizz or arco), with
the metronome if you like, and **Download PDF** gives you the score on A4 pages, ready to
print. The photo never leaves your phone.

On every screen, the **Show** buttons at the top let you hide the staff or the fingerboard
when you don't need them (each screen remembers its own choice).

---

## Settings

| | |
|---|---|
| **Scales** | All 15 major scales (C, F, B♭, E♭, A♭, D♭, G♭, C♭, G, D, A, E, B, F♯, C♯) and all 15 minor scales (A, E, B, F♯, C♯, G♯, D♯, A♯, D, G, C, F, B♭, E♭, A♭), one octave each |
| **Note names** | A B C  · Ντο Ρε Μι |
| **Fingerings** | As taught in class: strings and fingers for every note, from the teacher's "Major Scales" and "Minor Scales for Upright Bass in All Keys" (alternatives such as 2/1 shown as written) |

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

The chord pads in the Chords tab come from Paul Del Nero's book *Playing the Changes*
([playingthechanges.com](https://playingthechanges.com), Berklee Press), and are used
with the kind permission of the author and Berklee Press. Thank you both.

The piano in the Photo tab is a Steinway model B played by Evan Mazunik, from the same
[University of Iowa collection](https://theremin.music.uiowa.edu/MISpiano.html): one
recording every three semitones, with only the mains hum taken out.

## Reading music from photos

The music reader follows the end-to-end method of Jorge Calvo-Zaragoza and David Rizo
(*End-to-End Neural Optical Music Recognition of Monophonic Scores*, Applied Sciences
2018, and *Camera-PrIMuS*, ISMIR 2018). This network was trained from scratch on music
drawn with [Verovio](https://www.verovio.org).

---

## A word of honesty

I'm a beginner too. The fingerings are the standard Simandl suggestions, not gospel,
and your teacher's advice beats mine every time. If you spot something wrong — a bad
note, a bad position, a bug — please open an issue. I'd rather know.

Now go practice. 🎶

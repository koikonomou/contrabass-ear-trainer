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

**Triads** — The teacher's "Triads with Inversions": major, minor, augmented, diminished and
sus4 triads, 15 roots each, in root position, 1st inversion and 2nd inversion, each one up and
back down, with the metronome. Pick one inversion or all three. Strings and fingers for every
note, as in the scores.

**Chords** — All 72 chords of Paul's table: pick any of the 12 roots and a chord type
(Maj7, m7, 7, m7♭5, 7(♭9,♭13), 7(♭9,13)).
You see the chord's notes and its arpeggio with fingerings, press Play for a one-minute
chord pad from Paul Del Nero's *Playing the Changes*, and play along. "Hear the arpeggio"
plays it on the bass first, so you know what to practise.

**Photo** *(under development)* — Take a photo of a page of printed music, or open a photo
or a PDF from your device (a PDF is read page by page, up to 10 pages). The whole page is read and written out again as one score. Notes the
reader is not sure about are marked in orange. Tap a note to fix it, or tap the clef to fix
the key signature. Press Play to hear it on the piano or the bass (pizz or arco), with
the metronome if you like, and **Download PDF** gives you the score on A4 pages, ready to
print. The photo or PDF never leaves your device.

On every screen, the **Show** buttons at the top let you hide the staff or the fingerboard
when you don't need them (each screen remembers its own choice).

---

## Settings

| | |
|---|---|
| **Scales** | All 15 major scales (C, F, B♭, E♭, A♭, D♭, G♭, C♭, G, D, A, E, B, F♯, C♯) and all 15 minor scales (A, E, B, F♯, C♯, G♯, D♯, A♯, D, G, C, F, B♭, E♭, A♭), one octave each |
| **Triads** | Major, minor, augmented, diminished and sus4, 15 roots each, root position and both inversions |
| **Note names** | A B C  · Ντο Ρε Μι |
| **Fingerings** | As taught in class: strings and fingers for every note, from the teacher's "Major Scales", "Minor Scales" and "Triads with Inversions for Upright Bass in All Keys" (alternatives such as 2/1 shown as written) |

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
and the piano sounds. Opening a PDF also loads Mozilla's [pdf.js](https://mozilla.github.io/pdf.js/),
which turns each page into a picture on your device.

---

## Sound credits

All the recordings (the double bass, and the piano of the Photo tab) come from the
[University of Iowa Musical Instrument Samples](https://theremin.music.uiowa.edu/MIS.html),
recorded at the Electronic Music Studios by Lawrence Fritts and staff, and shared
freely for any project without restrictions. Huge thanks to them — a real bass makes
all the difference.

I trimmed them, matched the loudness, encoded them to MP3, and the browser retunes
each note from its measured pitch.

The chord pads in the Chords tab come from Paul Del Nero's book *Playing the Changes*
([playingthechanges.com](https://playingthechanges.com), Berklee Press), and are used
with the kind permission of the author and Berklee Press. Thank you both.

---

## A word of honesty

I'm a beginner too. The fingerings are the standard Simandl suggestions, not gospel,
and your teacher's advice beats mine every time. If you spot something wrong — a bad
note, a bad position, a bug — please open an issue. I'd rather know.

Now go practice. 🎶

Lilambd Intonation Check - sample pair for judges

Files
  reference.wav  LJ Speech clip LJ002-0052, unchanged (22,050 Hz, 16-bit mono, 5.31 s)
                 sha256 27c87d2bd8288c6e028ba8d2d82ac8757a8c492ff7fed6013ec0db9accab4e21
  take.wav       the same recording, resynthesised with the WORLD vocoder; only the ending of phrase 2 is raised
                 sha256 9271da6655efb5b9acf76c73ae4dfdc82efb34395ca69fd4c5a5ec3679b30deb

Sentence (LJ Speech metadata.csv): "3. The chapel yard was about forty-three feet by twenty-five."
  phrase 1 = "three."  (0:00.0-0:00.4)
  phrase 2 = "The chapel yard was about forty-three feet by twenty-five."  (0:01.2-0:05.2)

Source and licence
  LJ Speech Dataset 1.1, Keith Ito, https://keithito.com/LJ-Speech-Dataset/
  Taken from the original archive LJSpeech-1.1.tar.bz2 (data.keithito.com).
  The dataset README says: "This is a public domain speech dataset" ... "The texts were published between
  1884 and 1964, and are in the public domain. The audio was recorded in 2016-17 by the LibriVox project and is
  also in the public domain."

The edit
  WORLD vocoder (pyworld 0.3.5): harvest f0, cheaptrick spectral envelope, d4c aperiodicity, 5 ms frames.
  Only f0 is changed: over the last 400 ms of phrase 2, a linear ramp from 0 to +4 semitones.
  Phrase 1, the timing, the spectral envelope and the aperiodicity are left as analysed. Peak-normalised to 0.98
  only if the result would clip.

What the check returns (run locally on these two files with the app's own prosody code, 2026-12-20)
  phrase 1: OK (no flags)
  phrase 2: Ending flag - the reference falls (-1.75 semitones), the take rises (+5.81)
  reference.wav against itself, and against an unchanged WORLD resynthesis: no flags.

Try it
  1. Attach reference.wav first, then take.wav, to any Jira issue.
  2. Open the Intonation check panel, pick reference.wav and take.wav, press Check intonation.

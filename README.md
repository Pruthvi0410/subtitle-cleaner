# Subtitle Cleaner

A small offline SRT cleanup utility for video editors. No dependencies, uploads, tracking or account.

## Features
- Renumber cues, normalize spacing and line endings.
- Optional 42-character wrapping without splitting words.
- Preserve cue timing and inline tags.
- Validate timestamp syntax and duration.
- Export cleaned SRT.

## Run
Open `index.html` in a browser, load or paste an SRT, click Clean subtitles, then Save SRT.

## Tests
Run `node test.js` with Node.js installed.

## Limitations
Does not transcribe, translate, correct spelling, resolve overlapping cues or modify timing. Existing line breaks are flattened; tagged cues are not wrapped. Nonstandard timestamp positioning metadata is not supported. Review the exported captions before use.

License: MIT. Contributions and reproducible bug reports are welcome.

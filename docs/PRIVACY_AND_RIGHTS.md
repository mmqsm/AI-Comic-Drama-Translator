# Privacy, security, and content rights

## Included in this public repository

- Project overview and architecture diagrams.
- A privacy-scrubbed aggregate progress snapshot based on local workflow metadata.
- No raw media, per-episode dialogue, or project-specific source code.

## Deliberately excluded

- API keys, access tokens, passwords, account data, proxy settings, local configuration, logs, and caches.
- Original video/audio, novel text, recognition transcripts, translated subtitles, voice-reference recordings, generated speech, and rendered MP4 files.
- Model weights, packaged executables, bundled runtime libraries, FFmpeg binaries, and upstream third-party source code.
- Private scripts and records that contain episode-level dialogue, local paths, or copyrighted material.

The local application configuration contains proxy and provider/model settings; it is not copied into this repository. The local installation also contains model caches, logs, temporary data, and episode-named audio; all remain private.

## Rights and licenses

Use source videos, scripts, novels, voice recordings, models, and API providers only when their applicable rights and terms permit the intended use. The private pilot's media and derived dialogue are not included here.

The desktop software used in the local workflow is the independent upstream [pyVideoTrans project](https://github.com/jianchang512/pyvideotrans). This repository links to it but does not copy or relicense its implementation. The public documentation repository currently has no license grant; no permission to reuse its contents is offered until a license is added.

## Future contributions

Before adding a screenshot or sample, confirm it contains no private settings and that every visible image, line of dialogue, voice, and media asset is cleared for public redistribution. Do not attach credentials or private media to issues or pull requests.

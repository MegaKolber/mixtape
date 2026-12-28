# Project status — V0.2 interaction prototypes

## Current progress
- V0.1 foundation: six stand-alone HTML pages, offline-first design, development index, no dependencies.
- V0.2 first mechanic pass: all six tracks have interactive prototypes, pending creator feedback.
  1. Aquarium: feed fish; comic escalating developments and a space departure.
  2. Time machine: destination/date controls and sample memory entries.
  3. Time freeze: freeze moving objects, drag to new positions, resume and see movement.
  4. Walking: generic character, five gently scrolling locations, ambient scenery, no timer, notice details; initial controller only, not the final centerpiece.
  5. Memories: move and flip illustrated placeholder photo cards.
  6. Sound: interactive lab, eight individually toggled environmental effects and volume/mute.
- Private assets intentionally excluded. The character-specific adaptation and real memories are reserved for the gift-only build. No actual songs are embedded.

## Creative decisions
- Treat each track like a short little film with one clear primary interaction.
- Visual identities: underwater teal, amber retro electronics, lavender freeze-frame, muted daylight, warm paper/wood, midnight blue.
- Walking should feel like permission to slow down: no forced finish, no score or danger. Reserve precise character appearance, relationships, locations, and any canonical references for the private edition, without changing established story events.
- Quiet is another kind of listening, not a criticism of headphones. Add ambience with user interaction and keep the mix gentle.

## Open questions
- Which mechanics feel worth iterating on? Walking is the planned centerpiece.
- Provide specific dates/memories, imagery and inside jokes privately when ready.
- Decide the final walking visual style and how much interaction belongs in each scene.
- Later: a read-only public-safe edition and a personal USB edition with independent, accurately labeled HTML files. Custom icons differ across operating systems; use honest file extensions rather than disguising an executable.

## Roadmap
- V0.3: refine walking controller, environment transitions, art direction, lived-in moments.
- V0.4: personalize locally, add original sound effects and polish.
- V0.5: test independent file launches, offline use and both OS/browser workflows.
- V1.0: package and verify gift copy.
- V1.1: public-safe cassette portfolio edition.

## Verification for this pass
- All six scripts passed JavaScript syntax checks. In desktop Chrome preview, verified aquarium departure/reset, sample time-machine date, freeze/drag/resume, walking into another scene, flipping a photo, five sound toggles and mute.
- Each numbered HTML file contains its own CSS and JS, and nothing loads from the network. Direct file:// browser launch was blocked by the preview browser's security policy; actual USB launch, offline-machine testing and Safari/Windows testing remain V0.5 work. Sound activation and mute were checked in the preview UI, not evaluated through physical headphones.

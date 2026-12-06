# GrainEar

Low-cost acoustic detection of insects in stored grain, with local-language alerts for small farmers.

**Hack4Hack hackathon project (AgriTech).** This repository is a working prototype and design document built during the hackathon. Nothing here is a finished or field-tested product yet.

## The problem

Insects such as weevils feed inside the grain kernel. By the time a farmer notices, the damage is done. Much grain in India is held in home stores and village godowns with no monitoring at all, and late detection means more spoiled grain, lower sale value and less food saved.

Acoustic insect detection is not new. USDA ARS patented ALFID in the 1990s and tested it at a commercial grain terminal, and commercial acoustic systems exist today. But those systems use specialised sensors and are built for large warehouses and terminals, so they cost too much for a small farmer.

Current options for smallholders fall short:

- **Manual inspection** is slow, needs a trained eye, and only checks a small part of the stock.
- **Scheduled fumigation** treats grain whether or not insects are present. It costs money and can be misused.
- **Specialised sensor systems** are accurate but costly and designed for big facilities.

The gap: an affordable, always-on check that a small farmer can actually use.

## Our solution

A small microphone sensor sits in the grain store and listens for insect feeding sounds. A sound classifier tells insect activity apart from background noise. The farmer gets an alert before the infestation spreads.

1. **Listen** - a cheap ESP32 and MEMS microphone records short clips of the grain store.
2. **Detect** - a small CNN on mel spectrograms flags insect feeding sounds.
3. **Alert** - a WhatsApp or SMS alert, in the local language, plus a simple dashboard.

**Our difference:** low-cost and mic-based instead of specialised sensors, built for small farmers and village godowns, with alerts in the local language.

## How it works

```
Sensor in grain store  ->  Audio clip sent (Wi-Fi)  ->  Spectrogram + CNN
                       ->  MongoDB time series      ->  Dashboard + alert
```

Each clip is scored by the model. Repeated insect detections inside a time window raise an alert, so one stray noise does not trigger a false alarm. The sensor can keep a short buffer if the network drops and send it later.

## Tech stack

| Part | Choice |
|---|---|
| Hardware | ESP32 + MEMS microphone (or an old phone) |
| AI | Python, PyTorch or TensorFlow, librosa for mel spectrograms |
| Backend | Node.js or FastAPI REST API |
| Database | MongoDB time series collections |
| Frontend | React dashboard |
| Alerts | WhatsApp or SMS via a messaging API, local-language text |

## Data

We train and validate on published stored-product insect audio, plus our own recordings with added noise:

- **IRRI Rice Acoustic Sensor dataset (Balingbing et al., 2024)** - 12,960 ten-second WAV files of three rice storage pests (lesser grain borer, rice weevil, red flour beetle) recorded with an inexpensive MEMS microphone. Data and scripts: https://github.com/cbalingbing/Rice-Acoustic-Sensor (WAVs under `Insect_wav_files_FOSE`). Papers: [Food Security (2024)](https://link.springer.com/article/10.1007/s12571-024-01493-6) and [Computers and Electronics in Agriculture (2024)](https://cgspace.cgiar.org/server/api/core/bitstreams/5472a0d2-ad48-4ebb-b1a6-0c33d9f65663/content).
- **USDA ARS Bug Bytes sound library** - digitized insect feeding and movement sounds, including stored-product pests, public domain. Library: https://www.ars.usda.gov/southeast-area/gainesville-fl/cmave/insect-behavior-and-biocontrol-research/people/richard-mankin/sound-library/ and dataset archive: https://agdatacommons.nal.usda.gov/articles/dataset/Bug_Bytes_sound_library_stored_product_insect_pest_sounds/24664824

## Model and validation

The model is a small CNN on mel spectrograms, light enough to run on a phone or a low-cost server. Validation uses a hold-out test set with precision and recall reported per condition. **We claim no accuracy figure until we measure it ourselves.**

Main risk: background noise in real stores. We plan to test with fan, rain and people noise, and tune the alert threshold on real recordings.

## Roadmap

- **Phase 1** - Collect and label audio. Train and test the CNN.
- **Phase 2** - Build the sensor prototype, API, MongoDB storage and dashboard.
- **Phase 3** - Pilot in a village godown. Tune thresholds, add more local languages.

## Repository layout (planned)

```
firmware/    ESP32 recording and upload code
model/       training notebooks and the CNN
backend/     REST API and alert logic
dashboard/   React dashboard
data/        dataset notes and download scripts (audio itself is not committed)
```

## Status and honesty notes

This is a hackathon prototype. The pipeline above is our design; components are being built during the event. Impact claims are qualitative until measured in a pilot.

## Pitch deck

[GrainEar Hack4Hack pitch deck (PDF)](GrainEar_Hack4Hack.pdf)

## Team

- Mahashree A
- Aishwarya S

Built for [Hack4Hack](https://hack4hack.com), AgriTech track.

## License

MIT (see LICENSE).

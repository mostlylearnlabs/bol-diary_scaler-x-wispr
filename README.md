
# Bol-Diary

Voice-first self check-in for patients on long-term skin treatment (starting with melasma).

Doctors create a prescription with follow-up questions.

Patients answer by speaking in Hindi, Hinglish or English.

Doctors get a dated summary with red flags.

The app only records and summarises. It never diagnoses or prescribes.

## How to run

Run the following command:

`docker compose up`

Then open [localhost](http://localhost:3000/) in Chrome or Edge.

No API keys are required.

## Features in this prototype

Doctor portal: create prescription + custom questions

Patient portal: voice check-in with read-back confirmation

Fallback to tap buttons or typing if voice fails

Red-flag detection (severe irritation, low adherence)

Runs without a backend; data stays in the browser. Speech recognition needs internet and Chrome or Edge.


NOTE: code was built with AI assistance

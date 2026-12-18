# Saathi (साथी)

**A voice-first welfare scheme discovery prototype for rural Chhattisgarh.**

Developed by Sricharan Reddy Nyayam during **Hack Paradise — KAUSHALYA 2.0, CSVTU Bhilai**, an eight-hour hackathon.

[Original demo](https://saikumar1125.github.io/saathi/) · [Source implementation](./app.js) · [Eligibility rules](./schemes.js) · [Automation workflow](./n8n-workflow.json)

## Problem

Government scheme information can be difficult to navigate for people who are more comfortable speaking than typing or reading complex forms. Saathi explores a bilingual, conversational alternative that makes initial scheme discovery easier without requiring an app installation.

## What Saathi does

- **Voice-first interaction:** Guided questions in Hindi and English, using browser speech recognition and an optional ElevenLabs text-to-speech integration.
- **Explainable matching:** A rule-based engine evaluates the supplied answers against 10 central and Chhattisgarh scheme definitions and presents potential matches, documents, application guidance and estimated benefits.
- **Accessible interaction:** Read-aloud results and tap-based answers provide alternatives to typing or using a microphone.
- **Optional delivery automation:** An included n8n workflow is designed to format summaries for SMS/WhatsApp and Google Sheets when the required services are configured.
- **Graceful fallback:** Browser speech synthesis supports the core experience without a configured ElevenLabs key.

## Engineering architecture

    Browser speech recognition / answer buttons
                        |
                  Conversation flow
                        |
                 Rule-based matching
                        |
               Results and read-aloud
                        |
                 Optional n8n webhook

| Component | Implementation |
| --- | --- |
| Interface | [HTML](./index.html), [CSS](./styles.css) |
| Conversation and speech | [JavaScript](./app.js), Web Speech API, ElevenLabs |
| Scheme matching | [Rule definitions](./schemes.js) |
| Integration | [n8n workflow](./n8n-workflow.json) |
| Configuration | [Optional settings](./config.js) |

## Run locally

Serve the repository from the project directory using:

    python -m http.server 8000

Open the local server in Chrome or Edge, allow microphone access if using speech, and start the guided conversation. The core prototype runs without external API keys.

Optional integrations require their respective service configuration. Keep private credentials out of public source files; a production implementation should route authenticated API requests through a trusted backend and obtain explicit consent before collecting or transferring personal data.

## Project status

This is a hackathon prototype, not a government service or an official eligibility determination. The scheme data and estimates are simplified and must be checked against official portals. The optional messaging integrations depend on external configuration; their live delivery is not represented as independently verified here.

## Credits

**Sricharan Reddy Nyayam** — hackathon project developer and portfolio maintainer.

Originally published in [saikumar1125/saathi](https://github.com/saikumar1125/saathi). This portfolio fork retains the original repository and commit history.

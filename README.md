# Keshav Aryan

**Computer vision and applied AI** · Third-year computer science student, BIT Mesra

I train models on images where the important part is small: a parasite in a blood smear, a layer in a retinal scan, a crack in a product. I also build Python backends for AI apps, with code that checks what the model says before anyone relies on it.

I'm a research assistant on an ICMR-funded malaria detection project.

**Open to summer 2027 internships in AI/ML and software engineering.**

[Portfolio](https://www.keshavaryan.dev) · [LinkedIn](https://www.linkedin.com/in/keshav-aryan-ba2a63368/)

---

## Selected work

| Project | What it is | Key result |
|---|---|---|
| [Malaria detection](#malaria-detection) | Finds parasites in blood smears and explains why | 0.79 mAP50 across 4 life stages |
| [HUMDUM](#humdum) | Voice app for patients and doctors without a shared language | 23 languages, with doses locked by code |
| [OCT-RTFL](#oct-rtfl) | Retinal layer segmentation | 0.89 Dice on held-out subjects |
| [RoadSaarthi](#roadsaarthi) | Voice co-pilot for safer speeds on rural roads | A safe speed for every 50 m of road |
| [Visual anomaly detection](#visual-anomaly-detection) | Finds product defects from normal images only | About 0.90 ROC-AUC |
| [Repair visit agent](#repair-visit-agent) | Confirms appointments and builds the schedule | Unclear cases go to a person |

## Research

### Malaria detection

**Finding malaria parasites in blood smears, and testing whether the model's explanations can be trusted**

Part of my work as a research assistant on an ICMR-funded project, since March 2026.

- **Detection:** trained YOLO-SPAM from scratch on the public M5 dataset to find parasites and name their life stage. It reaches 0.787 mAP50 on 375 test images, with 0.96 on trophozoites and 0.92 on rings.
- **Explanations:** built a pipeline that shows which pixels each detection depends on, then hides them to check. Confidence on ring parasites fell from 0.70 to 0.08, against 0.55 when a control area was hidden.
- **Error analysis:** 48% of false trophozoites touched the image border, against 5% of correct ones.
- **Limits:** schizonts are too rare in the data for a reliable score (5 in the test set). This is research, not a diagnostic tool.

`PyTorch` `YOLO-SPAM` `LayerCAM` `OpenCV` `HPC / PBS`

### OCT-RTFL

**Retinal nerve fibre layer segmentation, and what happens when the scanner changes** · [Repository](https://github.com/keshavaryan7781/OCT-RTFL-scan)

- **Accuracy:** nnU-Net v2 reaches 0.8905 Dice and 1.36 px mean thickness error on 22 scans from two people the model never saw.
- **Main finding:** on scans from a different scanner, only 33% of image columns gave one clean layer. Resizing the input raised that to 67%.
- **Limits:** the second scanner's images have no expert labels yet, so I claim no accuracy there.

`PyTorch` `nnU-Net` `SAM 2.1` `OpenCV`

## Engineering

### HUMDUM

**A voice-first app for patients who travel for treatment and don't speak the hospital's language** · [Repository](https://github.com/keshavaryan7781/HUMDUM)

Team of two. I built the backend and AI layer.

- **The AI never writes a dose:** code copies doses and timings from the doctor's plan and blocks approval if anything differs.
- **Two human checks:** the patient confirms their story before the doctor sees it, and the doctor approves the translated plan before the patient does.
- **Understanding is checked:** patients repeat the plan in their own words, and only the parts they missed are explained again.
- **Built to fail safely:** every AI response is checked against a schema, with a retry and a fallback model.

`FastAPI` `MongoDB` `Gemini` `Pydantic` `Docker`

### RoadSaarthi

**A voice co-pilot that tells drivers the safe speed for the road ahead, and why**

Built with a teammate for the Road Safety Hackathon 2027 (CoERS, IIT Madras). I built the Python backend.

- **Safe speeds from open data:** calculated for every 50 m of road and for each type of vehicle.
- **Works without a network:** warnings are spoken in Odia, Hindi or English while driving, even with no signal.
- **No LLM in live alerts:** warnings on the road use fixed clips, so timing never depends on a model.

`Python` `OpenStreetMap` `Docker`

### Visual anomaly detection

**Finding product defects by learning only from normal images** · [Repository](https://github.com/keshavaryan7781/visual-anomaly-detection-cnn)

- **Approach:** PatchCore with ResNet-50 features, scoring each image patch by its distance from normal ones.
- **Result:** about 0.90 ROC-AUC on the bottle and capsule categories of MVTec AD, against about 0.70 for a CNN autoencoder, with a heatmap of each defect.

`TensorFlow` `ResNet-50`

### Repair visit agent

**Confirms repair visits in Hindi or English and builds the technicians' schedule** · [Repository](https://github.com/keshavaryan7781/shramii-voice-agent)

- **Design:** the LLM only interprets language. Routing and booking are ordinary Python, so every decision can be explained.
- **No double booking:** the database enforces it. When 8 requests compete for one slot, exactly one wins.
- **Scope:** calls are simulated in text for now.

`LangGraph` `PostgreSQL` `MongoDB` `RAG`

---

## Skills

| Area | Tools |
|---|---|
| **Languages** | Python, C++, Java, SQL |
| **Computer vision and ML** | PyTorch, TensorFlow, scikit-learn, OpenCV, nnU-Net, YOLO |
| **LLM applications** | Gemini API, LangGraph, RAG, Pydantic |
| **Backend** | FastAPI, Flask, MongoDB, PostgreSQL, Docker, pytest |

## Currently

- Working on explainability and smaller models for the malaria project
- Getting started in open source, beginning with [anomalib](https://github.com/open-edge-platform/anomalib)

## Contact

Reach me on [LinkedIn](https://www.linkedin.com/in/keshav-aryan-ba2a63368/) or through my [portfolio](https://www.keshavaryan.dev).

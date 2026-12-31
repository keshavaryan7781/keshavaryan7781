# Keshav Aryan

**Computer vision and applied AI** · Third-year computer science student, BIT Mesra

I build models that find small things in images: defects on products, layers in retinal scans, parasites in blood smears. I also build backends for AI applications. I'm a research assistant on an ICMR-funded microscopy project.

**Open to summer 2027 internships in AI/ML and software engineering.**

[Portfolio](https://www.keshavaryan.dev) · [LinkedIn](https://www.linkedin.com/in/keshav-aryan-ba2a63368/)

---

## Selected work

| Project | Area | Result |
|---|---|---|
| [OCT-RTFL](#oct-rtfl) | Medical image segmentation | 0.89 Dice on held-out subjects |
| [Visual anomaly detection](#visual-anomaly-detection) | Industrial inspection | About 0.90 ROC-AUC, up from 0.70 with an autoencoder |
| [GharTak](#ghartak) | Healthcare communication | Voice consultations across 23 languages |
| [Repair visit voice agent](#repair-visit-voice-agent) | LLM agents | 10 scripted calls handled, unclear cases passed to a person |

### OCT-RTFL

**Retinal nerve fibre layer segmentation, and what happens when the scanner changes** · [Repository](https://github.com/keshavaryan7781/OCT-RTFL-scan)

The thickness of this layer helps doctors monitor diseases such as glaucoma. Measuring it automatically is only useful if the model works on the scanner a clinic actually has.

- **Approach:** trained nnU-Net v2 on the public Duke 2015 dataset, with training, validation and test sets split by subject so no person appears in two of them.
- **Accuracy:** 0.8905 Dice and 1.36 px mean thickness error on 22 scans from two held-out subjects.
- **Main finding:** on scans from a different scanner, only 33% of image columns gave one clean layer. Resizing the input raised that to 67%.
- **Post-processing:** wrote a dynamic-programming step that traces the retina's surface and removes predictions that don't start there.
- **Limits:** the second scanner's images have no expert labels, so I report how the output behaves there and claim no accuracy.

`PyTorch` `nnU-Net` `SAM 2.1` `OpenCV` `HPC / PBS`

### Visual anomaly detection

**Finding product defects by learning only from normal images** · [Repository](https://github.com/keshavaryan7781/visual-anomaly-detection-cnn)

Factories have plenty of good samples and very few defective ones, so the model has to learn what normal looks like.

- **Approach:** a PatchCore pipeline that stores ResNet-50 features from normal images and scores each new patch by its distance to them.
- **Result:** about 0.90 ROC-AUC on the bottle and capsule categories of MVTec AD, against about 0.70 for a CNN autoencoder.
- **Output:** a heatmap showing where the defect is, alongside the overall score.

`TensorFlow` `ResNet-50` `k-nearest neighbours`

### GharTak

**A voice-first app for patients and doctors who don't share a language** · [Repository](https://github.com/keshavaryan7781/GharTak)

Many patients travel to another state for treatment and can't follow what the doctor tells them. GharTak covers the whole visit, from the patient's story to a care plan they can explain back.

- **My role:** backend and AI layer, in a team of two.
- **Doses are locked by code:** the AI writes the explanation, but Python copies doses and timings from the doctor's plan and blocks approval if anything differs.
- **Two human checks:** the patient confirms their story before the doctor sees it, and the doctor approves the translated plan before the patient does.
- **Checking understanding:** patients repeat the plan in their own words, and only the parts they missed are explained again.

`FastAPI` `MongoDB` `Gemini` `Azure Speech` `React` `Docker`

### Repair visit voice agent

**Confirms appointments in Hindi or English and builds the technicians' schedule** · [Repository](https://github.com/keshavaryan7781/shramii-voice-agent)

- **Design:** the LLM only interprets language. Routing and booking are ordinary Python, so every decision can be explained.
- **No double booking:** a database constraint enforces it. In a test with 8 simultaneous requests for one slot, exactly one succeeds.
- **Safety:** reports such as a burning smell go to a person as urgent.
- **Scope:** calls are simulated in text for now, with no phone line connected.

`LangGraph` `LangChain` `PostgreSQL` `MongoDB` `RAG`

---

## Skills

| Area | Tools |
|---|---|
| **Languages** | Python, C++, SQL |
| **Computer vision and ML** | PyTorch, TensorFlow, OpenCV, nnU-Net |
| **LLM applications** | LangGraph, LangChain, retrieval-augmented generation, Gemini API |
| **Backend and data** | FastAPI, PostgreSQL, MongoDB, Docker |

## Currently

- Working on the ICMR-funded microscopy project
- Learning the [anomalib](https://github.com/open-edge-platform/anomalib) codebase and getting started in open source

## Contact

The best way to reach me is through [LinkedIn](https://www.linkedin.com/in/keshav-aryan-ba2a63368/) or my [portfolio](https://www.keshavaryan.dev).

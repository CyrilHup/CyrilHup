# Cyril Hup

I work on computer vision and ML systems at [LIVIA](https://www.etsmtl.ca/en/labs/livia), ÉTS Montréal. I’m pursuing a thesis-based master’s in software engineering through a double degree with INSA Centre Val de Loire. I spent an exchange semester at POSTECH.

[Portfolio](https://cyrilhup.github.io/portfolio/) · [Français](https://cyrilhup.github.io/portfolio/fr.html) · [LinkedIn](https://www.linkedin.com/in/cyrilhup/)

## Research

**What happens to a model’s recent learning if the process serving it crashes?** In a graduate project, I studied how two image streams adapting on one GPU could recover their model and optimizer state. I measured when an application could actually use a prediction, separately from when the model finished updating.

[Try a simulated crash](https://cyrilhup.github.io/portfolio/#research) and see what the service needs to replay.

My thesis will focus on efficient adaptation and inference for vision and vision-language models. I’m interested in when training fewer parameters translates into lower memory use and faster predictions.

## Code you can run

- **[EmojiCam](https://github.com/CyrilHup/emojicam)** · I contributed PyTorch training code to a POSTECH team project, then built an ONNX Runtime demo that compares six facial expression classifiers and combines three with a shared label order. [Try the CPU check without a camera](https://github.com/CyrilHup/emojicam#check-the-model-without-a-camera) or [read the team report](https://github.com/CyrilHup/emojicam/blob/main/report/report.tex).
- **[PyTorch DDP Lab](https://github.com/CyrilHup/pytorch-ddp-lab)** · I checked whether two CPU workers synchronized their gradients correctly by comparing a distributed training step with a single process using the same full batch.
- **[Frontier](https://github.com/CyrilHup/frontier-rts#headless-checks)** · I extended a team strategy game with pathfinding and multiplayer systems. The fixed-grid tests compare A* with Dijkstra and check whether cached routes respond to changing obstacles.

## Applied work

At Nokia, I built a platform for engineers to run telecom simulations and compare Layer 2 traces. At ÉTS, I led forecasting and service development for a workspace digital twin, comparing learned forecasts with simple baselines before recommending quiet times to work.

On [Twiny](https://github.com/maxp45160-pixel/systeme-pedagogique/commit/00f980a7), I built the study flow that lets students explain a concept, get AI feedback and save the assessment. I also [unified response streaming across eight endpoints](https://github.com/maxp45160-pixel/systeme-pedagogique/commit/db626c99).

---
title: "Specify before you code: tracking people on CPU with YOLO11 and DeepSORT"
description: "A people detection and tracking system with no GPU, designed from a precise technical specification (modules, configuration, constraints) and then implemented with agentic coding."
date: 2026-11-27
lastmod: 2026-11-28
slug: people-tracking-yolo-deepsort-cpu
tags: [Computer vision, Agentic coding]
keywords: [YOLO11, DeepSORT, multi-object tracking, MOT20, CPU, specification, agentic coding]
tldr: "With a coding agent, the quality of the result depends mostly on the specification. One page setting the file structure, each module's responsibilities, the configuration and the constraints (CPU only, typing, error handling) was enough to get a modular, testable YOLO11 + DeepSORT tracker."
problem: "Detecting and tracking people in a video, keeping a stable ID for each, on a machine with no GPU."
context: "Project for the RCP217 module (object detection and tracking), built in 2026 in Python 3.13 with agentic coding."
constraints:
  - "CPU-only execution, explicitly enforced"
  - "No hard-coded values: all configuration in a YAML file"
  - "Imposed architecture, one module per responsibility"
  - "Optional fine-tuning on the MOT20 dataset"
stack: [Python, YOLO11, DeepSORT, OpenCV, PyYAML, pytest, Claude Code]
outcome: "A command-line tool that tracks people in a video or from a webcam, drawing IDs and trajectories, with a fine-tuning script for MOT20 and tests. [TO CONFIRM: measured FPS on the machine used, module result]"
faq:
  - q: "Can you track people in real time without a GPU?"
    a: "Yes, if you choose a lightweight detector such as YOLO11 Nano and tune the tracker accordingly. The project documentation gives an expected order of magnitude of 8 to 12 frames per second on an Intel i7 or Apple M1 class processor; the real figure depends on the video resolution."
  - q: "What is the difference between YOLO and DeepSORT?"
    a: "YOLO detects objects frame by frame, with no memory. DeepSORT links those detections over time: it gives each person an ID and keeps it from one frame to the next using a motion model and visual re-identification features."
  - q: "How do you use a coding agent well?"
    a: "Give it a specification rather than an idea: the expected file structure, each module's responsibility, the configuration format, non-negotiable constraints and coding rules. The agent no longer has to guess the architecture, and the result can be checked point by point against the document."
---
With a coding agent, the quality of the result depends first on the quality of the request. For a people detection
and tracking project on CPU, I wrote a one-page technical specification before starting the implementation with
agentic coding. The result: a modular, configurable and testable YOLO11 + DeepSORT system that runs without a GPU.

## Following every person, without a GPU

The RCP217 module project was about a detection and tracking system: spot each person in a video and keep the same ID
for them from the start to the end of the sequence. Constraint set from day one: everything must run on CPU, with no
GPU dependency whatsoever.

## Three traps in a single assignment

**Detecting isn't enough.** A detector like YOLO works frame by frame, with no memory. Tracking a person means linking
detections over time, despite crossings, occlusions and missed detections.

**The CPU forces trade-offs.** Without a GPU, every choice counts: model size, confidence threshold, number of
confirmations before a track is validated. These settings must be changeable without touching the code.

**A coding agent improvises if you let it.** A vague request yields an arbitrary architecture, hard-coded values and
implicit GPU dependencies. The code may run, but nobody will want to maintain it.

## The options that didn't hold

| Option | Why I ruled it out |
|---|---|
| Asking the agent straight for "a people tracker" | Unpredictable architecture, impossible to check against a written expectation |
| A bigger detection model (YOLO11 medium or large) | Too slow on CPU; kept as a configuration option |
| A cloud GPU solution | Outside the project's constraints |

## One page of specification, then the code

```text
config.yaml ─► main.py
                 │  video or webcam (OpenCV, frame by frame)
                 ▼
        YoloDetector (YOLO11n, CPU enforced, "person" class only)
                 │  boxes + scores
                 ▼
        DeepSortTracker (stable IDs, re-identification)
                 │  tracks
                 ▼
        draw_utils (boxes, IDs, trajectories) ─► annotated video
```

**The specification sets the file structure**, one module per responsibility: detection, tracking, geometry and video
utilities, visualisation. Each class has its role, inputs and outputs.

**All configuration lives in a YAML file**: model, confidence and IoU thresholds, tracked classes, DeepSORT parameters
(`max_age`, `n_init`, `max_iou_distance`), video source. Switching from a video to the webcam, or from a Nano to a
Medium model, doesn't touch the code.

**The CPU is enforced explicitly**, so that no library goes looking for a GPU by default.

**One section of the specification is addressed to the coding agent**: mandatory typing on every function, error
handling when loading files and models, vectorised NumPy operations rather than nested loops, automatic creation of
the output folder.

**A separate training script** fine-tunes the detector on the MOT20 dataset, with hyperparameters on the command line.

## What it delivered

A command-line tool that tracks people in a video or from a webcam, draws their boxes, IDs and trajectories, and can
be fine-tuned on MOT20. The documentation gives an expected order of magnitude of 8 to 12 frames per second with YOLO11
Nano on an Intel i7 or Apple M1 class processor.

[TO CONFIRM: frames per second measured on the machine used, module result.]

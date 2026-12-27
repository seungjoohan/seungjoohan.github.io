---
layout: page
title: Pose with Vision Transformers
description: experimenting pose models with vision transformers
img: assets/img/skel.webp
importance: 2
category: work
github_url: https://github.com/seungjoohan/dino_pose
---

I wanted to see how far general-purpose vision transformers can go as backbones for human pose estimation. I started with DINOv2 from Meta AI and added FastViT from Apple, with custom heads that predict 2D keypoint heatmaps and a z coordinate for each of 24 keypoints. To make fine-tuning cheaper, I integrated custom Low-Rank Adaptation (LoRA) modules. The pipeline evaluates PCKh in 2D and 3D during training, exports trained models to CoreML, and includes a SwiftUI test app and a latency benchmark for on-device inference. The models do not yet match CNN-based pose models, and closing that gap is the ongoing work.

Skills involved:
 - PyTorch
 - Vision Transformer
 - Pose Estimation
 - Low-Rank Adaptation

<!-- TODO: IMAGE of pose -->

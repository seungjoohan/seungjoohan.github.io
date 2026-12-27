---
layout: page
title: 3d Pose Estimation
description: showcasing 3d pose estimation model
img: assets/img/skeleton.png
importance: 2
category: work
github_url: https://github.com/seungjoohan/3d_pose_estimation
demo_url: https://pose-estimation-app-974323386375.us-central1.run.app/
---

I am hereby presenting what I was able to achieve with 3D pose estimation at ViFive. You can test with your own image/camera through the live demo - though the app might take some time to load as I deployed using free resources!

Skills involved:

- ML: Tensorflow, Pose Estimation, Vision
- Web: Flask
- Version Control: Git
- Containerization: Docker
- Deployment: Google Cloud Platform

Be mindful to use clear image/video to test the model. As I removed all pre & post processing, the model might struggle to locate you. Below are test images of me walking.

Let's take a look at the front view of me walking.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.html path="assets/img/walking-front.jpg" title="walking image" class="img-fluid rounded z-depth-1" %}
    </div>
</div>    
<div class="caption">
    Frontal view of my walking pose.
</div>
<div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.html path="assets/img/walking-front-inf.png" title="side-view inference of the walking image" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Model estimates z coordinate as well, so I can look at the model's prediction of what my walking pose looks like from the side.
</div>

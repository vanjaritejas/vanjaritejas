![Tejas Vanjari, Research Assistant and Computer Vision TA at Northeastern, open to Spring 2027 co-ops. Animated tracking view of river herring being detected, tracked, and counted.](./vision-banner.gif)

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0yIDhoNHYxNEgyek00IDJhMiAyIDAgMSAwIDAgNCAyIDIgMCAwIDAgMC00ek05IDhoNHYyYzEtMiAzLTIgNC0yIDQgMCA1IDIgNSA2djhoLTR2LThjMC0yLTEtMy0yLTNzLTMgMS0zIDN2OEg5eiIvPjwvc3ZnPg%3D%3D)](https://www.linkedin.com/in/tejas-vanjari-p/)
[![Outlook](https://img.shields.io/badge/Outlook-0078D4?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHJlY3QgeD0iMiIgeT0iNSIgd2lkdGg9IjIwIiBoZWlnaHQ9IjE0IiByeD0iMiIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIi8%2BPHBhdGggZD0ibTMgNyA5IDcgOS03IiBmaWxsPSJub25lIiBzdHJva2U9IndoaXRlIiBzdHJva2Utd2lkdGg9IjIiLz48L3N2Zz4%3D)](mailto:Vanjari.t@northeastern.edu)
[![Website](https://img.shields.io/badge/Website-0a191b?style=for-the-badge&logo=githubpages&logoColor=8ef0c9)](https://vanjaritejas.github.io/)
[![GitHub](https://img.shields.io/badge/GitHub-24292F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/vanjaritejas)

</div>

## Hey, I'm Tejas 👋

I build computer vision systems and like finding the frames where they break: fish swimming on top of each other, lane lines washed out by glare, a camera that has gone blind without telling anyone.

| 🔬 Researching | 🧑‍🏫 Teaching | 🎯 Looking for |
| :-- | :-- | :-- |
| Counting river herring in crowded underwater video with Northeastern and MIT Sea Grant | TA for **EECE/CS 5639**, helping students debug their own vision projects | A **Spring 2027 co-op** in applied AI, computer vision, or machine learning |

## 🐟 Research: counting river herring

**Can we count river herring reliably when they swim on top of each other?**

I started by preparing fish crops and testing a Vision Transformer classifier. Now I'm building a ViT detector for full video frames, so I can compare it with the YOLO baseline on the same footage and see how the choice of detector changes the final count.

![The counting pipeline: underwater video, then YOLO detection, then BoT-SORT tracking, then a count of herring that cross the line](./vision-pipeline.gif)

## 📷 Built: Camera Health Monitor

[![The monitor running on real dashcam footage: night, rain on the windshield, fog and sun glare](https://raw.githubusercontent.com/vanjaritejas/camera-health-monitor/main/docs/images/real_world_demo.gif)](https://github.com/vanjaritejas/camera-health-monitor)

**Knowing when a camera can't see, and saying why.** It scores every frame from 0 to 100, names the cause (fog, glare, rain, lens dirt, darkness, or blur), and turns noisy per-frame scores into a stable alert that fires early.

- A **MobileNetV3 CNN exported to ONNX** runs at about 6 ms per frame, next to an interpretable gradient-boosted model built on 45 image-quality features
- Trained with **no hand labelling**: simulated fog, glare, rain, and dirt turn clean images into labelled data
- On held-out synthetic frames, the CNN names the right cause **98.1%** of the time, compared with 40.9% for a rule-based baseline

`OpenCV` `scikit-learn` `PyTorch` `ONNX` `Streamlit` · [View the code](https://github.com/vanjaritejas/camera-health-monitor)

## 🚗 Built: Lane & Object Detection

[![Animated road view with detected lanes, car detections, and alerts ranked by priority](./lane-object-detection.gif)](https://github.com/vanjaritejas/lane-and-object-detection)

A road-video prototype that combines **OpenCV lane detection**, **YOLO object detection**, and **prioritized alerts**. I also added a fallback for frames where glare makes the lane estimate unreliable.

`OpenCV` `YOLO` `Python` · [View the code](https://github.com/vanjaritejas/lane-and-object-detection)

## 🎬 Built: FrameSong

<a href="https://github.com/vanjaritejas/framesong"><img src="https://raw.githubusercontent.com/vanjaritejas/framesong/main/docs/readme/demo.gif" alt="A finished FrameSong movie: five photos of friends, redrawn in a 3D animated look and set to music" width="420" align="right"></a>

**Turn a few photos into a short film with its own song.** Claude puts the photos in story order, plans each camera move, and writes the lyrics. The photos are then redrawn, animated shot by shot, and cut to the beat of a generated song with FFmpeg.

`Next.js` `Supabase` `Claude API` `fal.ai` `FFmpeg`

[Try it](https://framesong.vercel.app) · [View the code](https://github.com/vanjaritejas/framesong)

<br clear="right">

## 🧩 More projects

| Project | What it does | Stack |
| :-- | :-- | :-- |
| [**PantryPilot**](https://github.com/vanjaritejas/PantryPilot) | Team project: a pantry and recipe assistant with a validated data pipeline and a Llama 3.2 3B model fine-tuned with LoRA on about 11.8k recipes | FastAPI · React · Airflow · DVC |
| [**Visual Question Answering**](https://github.com/vanjaritejas/Visual-Question-Answering-Bot) | *In progress.* Compares a ViT + DistilBERT model with a question-only baseline on VQA v2, to measure how much the image actually helps | PyTorch · Hugging Face |
| [**TripMate AI**](https://github.com/vanjaritejas/TripMate-AI---A-Multi-Agent-Travel-Planner-with-LangGraph) | *Early development.* An agentic travel planner that checks the itinerary and books only after you approve it | Python · LangGraph |

## 🛠️ Tools I use

**Vision and ML**<br>
![Python](https://img.shields.io/badge/Python-0a191b?style=flat-square&logo=python&logoColor=8ef0c9)
![PyTorch](https://img.shields.io/badge/PyTorch-0a191b?style=flat-square&logo=pytorch&logoColor=8ef0c9)
![OpenCV](https://img.shields.io/badge/OpenCV-0a191b?style=flat-square&logo=opencv&logoColor=8ef0c9)
![YOLO](https://img.shields.io/badge/YOLO-0a191b?style=flat-square)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-0a191b?style=flat-square&logo=huggingface&logoColor=8ef0c9)
![scikit-learn](https://img.shields.io/badge/scikit--learn-0a191b?style=flat-square&logo=scikitlearn&logoColor=8ef0c9)
![ONNX](https://img.shields.io/badge/ONNX-0a191b?style=flat-square&logo=onnx&logoColor=8ef0c9)

**Apps and tooling**<br>
![Streamlit](https://img.shields.io/badge/Streamlit-0a191b?style=flat-square&logo=streamlit&logoColor=8ef0c9)
![FastAPI](https://img.shields.io/badge/FastAPI-0a191b?style=flat-square&logo=fastapi&logoColor=8ef0c9)
![Next.js](https://img.shields.io/badge/Next.js-0a191b?style=flat-square&logo=nextdotjs&logoColor=8ef0c9)
![LangGraph](https://img.shields.io/badge/LangGraph-0a191b?style=flat-square&logo=langchain&logoColor=8ef0c9)
![Git](https://img.shields.io/badge/Git-0a191b?style=flat-square&logo=git&logoColor=8ef0c9)

---

<p align="center">🏃 Off-screen, I'm training for my first half marathon.</p>

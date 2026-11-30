![Tejas Vanjari, Research Assistant and Computer Vision TA at Northeastern, open to Spring 2027 co-ops. Animated tracking view of river herring being detected, tracked, and counted.](./vision-banner.gif)

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0yIDhoNHYxNEgyek00IDJhMiAyIDAgMSAwIDAgNCAyIDIgMCAwIDAgMC00ek05IDhoNHYyYzEtMiAzLTIgNC0yIDQgMCA1IDIgNSA2djhoLTR2LThjMC0yLTEtMy0yLTNzLTMgMS0zIDN2OEg5eiIvPjwvc3ZnPg%3D%3D)](https://www.linkedin.com/in/tejas-vanjari-p/)
[![Outlook](https://img.shields.io/badge/Outlook-0078D4?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHJlY3QgeD0iMiIgeT0iNSIgd2lkdGg9IjIwIiBoZWlnaHQ9IjE0IiByeD0iMiIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIi8%2BPHBhdGggZD0ibTMgNyA5IDcgOS03IiBmaWxsPSJub25lIiBzdHJva2U9IndoaXRlIiBzdHJva2Utd2lkdGg9IjIiLz48L3N2Zz4%3D)](mailto:Vanjari.t@northeastern.edu)
[![Website](https://img.shields.io/badge/Website-0a191b?style=for-the-badge&logo=githubpages&logoColor=8ef0c9)](https://vanjaritejas.github.io/)

</div>

## 👋 About me

I'm an AI master's student at Northeastern University. I build computer vision systems that detect, track, and count, and I focus on the cases where they fail.

- 🔬 **Research Assistant:** counting river herring in underwater video (Northeastern × MIT Sea Grant)
- 🧑‍🏫 **Teaching Assistant:** EECE/CS 5639, Computer Vision
- 🎯 **Looking for:** a Spring 2027 co-op in computer vision, machine learning, or applied AI

---

## 🔬 Research

### River Herring Counting · Northeastern × MIT Sea Grant

| | |
| :-- | :-- |
| **Situation** | River herring are counted to track their populations, but in crowded underwater video the fish swim on top of each other and get missed or counted twice. |
| **Task** | Build an automatic counter and find out which detector gives the most reliable count. |
| **Action** | Built a YOLO + BoT-SORT pipeline that tracks each fish and counts it when it crosses a line. Tested a Vision Transformer classifier on fish crops, and now building a ViT detector for full frames. |
| **Result** | A working YOLO baseline counts fish end to end. The ViT comparison on the same footage is in progress. |

---

## 🛠️ Projects

### 📷 Camera Health Monitor

<p align="center"><img src="https://raw.githubusercontent.com/vanjaritejas/camera-health-monitor/main/docs/images/real_world_demo.gif" alt="The monitor scoring real dashcam footage at night, in rain, fog and sun glare" width="640"></p>

| | |
| :-- | :-- |
| **Situation** | Camera-based systems such as driver assistance can fail without warning in fog, glare, or rain. |
| **Task** | Detect when a camera can't see, how badly, and why, early enough to warn. |
| **Action** | Trained a MobileNetV3 CNN (exported to ONNX) and a gradient-boosted model on 45 image features. Simulated fog, glare, rain, and dirt to create labelled data with no hand labelling. Added smoothing so one bad frame doesn't raise an alarm. |
| **Result** | Names the right cause **98.1%** of the time vs **40.9%** for a rule-based baseline (held-out synthetic data), at about **6 ms per frame**. |

**Stack:** OpenCV · PyTorch · ONNX · scikit-learn · Streamlit  ·  [**View code →**](https://github.com/vanjaritejas/camera-health-monitor)

### 🚗 Lane & Object Detection

<p align="center"><a href="https://github.com/vanjaritejas/lane-and-object-detection"><img src="./lane-object-detection.gif" alt="Road video with detected lanes, car detections, and alerts ranked by priority" width="640"></a></p>

| | |
| :-- | :-- |
| **Situation** | Lane detectors break under glare and sharp curves, and a driver needs a few clear alerts, not a flood of detections. |
| **Task** | Combine lane and object detection into one system that gives prioritized alerts and admits when it can't see the lane. |
| **Action** | Built OpenCV lane detection with brightness-adaptive thresholds, added YOLO11 object tracking, and used the detected lane to decide which objects are really in front. |
| **Result** | Finds the lane in **99.8%** of frames on highway video. On a hard mountain road it marks 84 glare frames as unreadable instead of guessing, and the lane-based rule removed **9 false alarms**. Runs at about **24 FPS**. |

**Stack:** OpenCV · YOLO11 · Python  ·  [**View code →**](https://github.com/vanjaritejas/lane-and-object-detection)

### 🎬 FrameSong

| | |
| :-- | :-- |
| **Situation** | Turning photos into a short film with music takes editing skills and hours of work. |
| **Task** | Build a web app that does it from a few photos. |
| **Action** | Claude plans the story order, camera moves, and lyrics. AI models redraw and animate each photo and create the song, then FFmpeg cuts the clips to the beat. |
| **Result** | A live app that turns 5 photos into a 24-second movie with its own song. |

**Stack:** Next.js · Supabase · Claude API · fal.ai · FFmpeg  ·  [**Try it →**](https://framesong.vercel.app)  ·  [**View code →**](https://github.com/vanjaritejas/framesong)

### More projects

- [**PantryPilot**](https://github.com/vanjaritejas/PantryPilot): team project; a recipe assistant with a Llama 3.2 3B model fine-tuned with LoRA on about 11.8k recipes
- [**Visual Question Answering**](https://github.com/vanjaritejas/Visual-Question-Answering-Bot) *(in progress)*: measures how much the image helps a ViT + DistilBERT model answer questions on VQA v2
- [**TripMate AI**](https://github.com/vanjaritejas/TripMate-AI---A-Multi-Agent-Travel-Planner-with-LangGraph) *(early development)*: an agentic travel planner that books only after you approve

---

## 🧰 Skills

| | |
| :-- | :-- |
| **Computer vision** | OpenCV · YOLO · object tracking (BoT-SORT) · Vision Transformers |
| **Machine learning** | PyTorch · Hugging Face · scikit-learn · ONNX |
| **Apps and tools** | Python · Streamlit · FastAPI · Next.js · LangGraph · Git |

---

<p align="center">🏃 Off-screen, I'm training for my first half marathon.</p>

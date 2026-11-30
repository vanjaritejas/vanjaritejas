![Tejas Vanjari, Research Assistant and Computer Vision TA at Northeastern, open to Spring 2027 co-ops. Animated tracking view of river herring being detected, tracked, and counted.](./vision-banner.gif)

# Tejas Vanjari

**AI master's student at Northeastern University · Computer Vision Research Assistant and TA**

I build computer vision systems that detect, track, and count, and I focus on the cases where they fail.

**Open to a Spring 2027 co-op** in computer vision, machine learning, or applied AI.

[LinkedIn](https://www.linkedin.com/in/tejas-vanjari-p/) · [Email](mailto:Vanjari.t@northeastern.edu) · [Website](https://vanjaritejas.github.io/)

---

## Experience

**Research Assistant**, Northeastern University × MIT Sea Grant\
Counting river herring in underwater video.

**Teaching Assistant**, EECE/CS 5639 Computer Vision\
Helping students debug their own vision projects.

---

## Research

### River Herring Counting

- **Situation:** River herring are counted to track their populations, but in crowded video the fish overlap and get missed or counted twice.
- **Task:** Build an automatic counter and find which detector gives the most reliable count.
- **Action:** Built a YOLO + BoT-SORT pipeline that tracks each fish and counts it when it crosses a line. Now building a Vision Transformer detector to compare against it.
- **Result:** The YOLO baseline counts fish end to end. The ViT comparison is in progress.

---

## Projects

### [Camera Health Monitor](https://github.com/vanjaritejas/camera-health-monitor)

- **Situation:** Camera-based systems such as driver assistance can fail without warning in fog, glare, or rain.
- **Task:** Detect when a camera can't see, how badly, and why.
- **Action:** Trained a MobileNetV3 CNN and a gradient-boosted model on simulated fog, glare, rain, and dirt, so no hand labelling was needed.
- **Result:** Names the right cause **98.1%** of the time vs 40.9% for a rule-based baseline (synthetic test data), at about **6 ms per frame**.

*OpenCV, PyTorch, ONNX, scikit-learn, Streamlit*

### [Lane & Object Detection](https://github.com/vanjaritejas/lane-and-object-detection)

- **Situation:** Lane detectors break under glare and sharp curves, and drivers need a few clear alerts, not a flood of detections.
- **Task:** Combine lane and object detection into one system with prioritized alerts.
- **Action:** Built OpenCV lane detection that adapts to road brightness, added YOLO11 tracking, and used the lane to decide which objects are really in front.
- **Result:** Finds the lane in **99.8%** of highway frames at about **24 FPS**, and removed **9 false alarms** on a curvy mountain road.

*OpenCV, YOLO11, Python*

### [FrameSong](https://github.com/vanjaritejas/framesong)

- **Situation:** Turning photos into a short film with music takes editing skills and hours.
- **Task:** Build a web app that does it from a few photos.
- **Action:** Claude plans the story, camera moves, and lyrics. AI models animate each photo and create the song, and FFmpeg cuts the clips to the beat.
- **Result:** A [live app](https://framesong.vercel.app) that turns 5 photos into a 24-second movie with its own song.

*Next.js, Supabase, Claude API, FFmpeg*

### Other projects

- [PantryPilot](https://github.com/vanjaritejas/PantryPilot): team project, a recipe assistant using a Llama 3.2 3B model fine-tuned on 11.8k recipes
- [Visual Question Answering](https://github.com/vanjaritejas/Visual-Question-Answering-Bot) (in progress): ViT + DistilBERT on VQA v2
- [TripMate AI](https://github.com/vanjaritejas/TripMate-AI---A-Multi-Agent-Travel-Planner-with-LangGraph) (early development): a travel planner built with LangGraph

---

## Skills

**Computer vision:** OpenCV, YOLO, object tracking, Vision Transformers\
**Machine learning:** PyTorch, Hugging Face, scikit-learn, ONNX\
**Tools:** Python, Streamlit, FastAPI, Next.js, Git

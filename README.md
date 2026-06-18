# BD-DriveIntent 🚗🇧🇩

## Explainable Future Traffic Risk Prediction from Bangladesh Dashcam Videos

Road traffic in Bangladesh is highly dynamic, heterogeneous, and difficult to model using conventional autonomous-driving datasets. **BD-DriveIntent** is a Bangladesh-centric dashcam-based computer vision research project that aims to predict the near-future intention and risk behavior of important road participants, especially pedestrians, rickshaws, CNGs, motorcycles, buses, and other mixed-traffic vehicles.

Instead of only detecting objects in the current frame, this system observes a short dashcam video clip of approximately **3–5 seconds** and predicts what may happen next.

The final goal is to build an explainable future traffic risk prediction model that can identify whether a driving scene is **Safe**, **Caution**, **High Risk**, or **Near-Miss**, while also highlighting the risky road participant responsible for the prediction.

---

## 👥 Team Members

* **Md. Farhan**
* **Sayeed Mortuza**
* **Faizur Rahman Zunayed**

---

## 🎯 Project Objective

The main objective of this project is to develop a Bangladesh-centric dashcam world model for early traffic risk prediction in mixed road environments.

The system will take a short dashcam video clip as input and produce:

* Scene-level risk prediction
* Object-level risky participant identification
* Future intention prediction
* Explainable visual output using bounding boxes or heatmaps

---

## 🚦 Target Risk Classes

The model will classify each dashcam clip into one of the following categories:

| Class         | Meaning                                                          |
| ------------- | ---------------------------------------------------------------- |
| **Safe**      | No immediate traffic risk                                        |
| **Caution**   | Possible risk may appear soon                                    |
| **High Risk** | Braking or steering adjustment may be needed                     |
| **Near-Miss** | A collision is narrowly avoided or very close interaction occurs |

---

## 🧠 Core Research Idea

Most traditional road-scene models answer:

> What objects are visible now?

BD-DriveIntent tries to answer:

> Which object may create risk in the next few seconds?

The project focuses on future intention and risk behavior of local Bangladesh road participants such as:

* Pedestrians
* Rickshaws
* CNG auto-rickshaws
* Motorcycles
* Buses
* Trucks
* Easy bikes
* Vans
* Local mixed-traffic vehicles

---

## 🛑 Strict Team Rules: GitHub Honor System

To prevent accidental data loss and keep the codebase clean, all team members must follow these rules strictly.

1. **Never push directly to the `main` branch.**
2. **Always work on your own branch.**

   * Example:

     * `farhan-dev`
     * `mortuza-dev`
     * `zunayed-dev`
3. **Create a Pull Request when your task is complete.**
4. **At least one team member must review the Pull Request before merging.**
5. **Write clear commit messages.**
6. **Do not upload large raw video files directly to GitHub.**
7. **Use GitHub only for code, documentation, configuration files, and small sample files.**
8. **Dataset, raw videos, and trained model weights should be stored separately in cloud/local storage.**
9. **Each member must update their weekly progress in the repository.**
10. **The team will follow a Shared Learning + Rotating Ownership approach.**

---

## 🔄 Team Work Strategy

Since all members are new learners and want to learn the full pipeline together, the team will follow this strategy:

> Everyone learns everything, but every week one member becomes the temporary task owner.

This means all three members will learn:

* Python
* OpenCV
* PyTorch
* YOLO object detection
* Video processing
* Dataset preparation
* Annotation
* Object tracking
* Temporal modeling
* Future risk prediction
* Explainability
* Demo development
* Paper writing

However, to avoid confusion, weekly ownership will rotate among the members.

Example:

| Week   | Temporary Owner | Main Responsibility      |
| ------ | --------------- | ------------------------ |
| Week 1 | Farhan          | Manage learning tasks    |
| Week 2 | Mortuza         | Manage dataset tasks     |
| Week 3 | Zunayed         | Manage GitHub/demo tasks |
| Week 4 | Rotate again    | Continue shared progress |

---

## 🗺️ 6-Month Master Plan

### Month 1: Foundation and Base Skills

Main goal: Build the basic technical foundation.

Tasks:

* Learn Python for ML
* Learn NumPy and Pandas basics
* Learn OpenCV video processing
* Learn PyTorch basics
* Learn CNN fundamentals
* Run YOLO object detection on sample images/videos
* Learn Git and GitHub workflow
* Start literature review
* Collect small pilot dashcam footage

Expected output:

* Everyone can run YOLO
* Everyone can extract frames/clips from videos
* Everyone can use GitHub branches
* 5–10 research papers summarized
* 100–300 pilot clips prepared

---

### Month 2: Dataset Collection and Annotation

Main goal: Build the first version of the dataset.

Tasks:

* Collect Bangladesh dashcam footage
* Extract 3–5 second clips
* Create annotation guideline
* Label clips as Safe, Caution, High Risk, or Near-Miss
* Organize clips into train, validation, and test splits
* Store metadata such as road type, weather, time, and traffic condition

Target:

* 2,000–5,000 labeled clips

Expected output:

* Dataset Version 1
* Annotation guideline
* Clip extraction script
* Metadata CSV/JSON
* Initial dataset statistics

---

### Month 3: Baseline Models

Main goal: Train and compare simple baseline models.

Baseline models:

1. **Frame-Based CNN Classifier**

   * Classifies individual frames
   * Does not understand motion properly

2. **CNN + LSTM Video Classifier**

   * CNN extracts frame features
   * LSTM learns temporal movement

3. **YOLO + Simple Risk Logic**

   * Detects objects
   * Uses simple rules for risk estimation

4. **YOLO + GRU/LSTM**

   * Uses detected object information over time

Expected output:

* Baseline accuracy
* Precision, recall, and F1-score
* Confusion matrix
* First result comparison table

---

### Month 4: Proposed World Model

Main goal: Build the main research model.

Tasks:

* Implement object detection using YOLO
* Implement object tracking using ByteTrack or DeepSORT
* Extract object trajectories
* Estimate object movement direction
* Build object-aware temporal risk prediction model
* Add future intention prediction head

Possible model pipeline:

```text
Dashcam Video Clip
        ↓
YOLO Object Detection
        ↓
Object Tracking
        ↓
Trajectory Feature Extraction
        ↓
Temporal Model / Transformer / GRU
        ↓
Future Risk Prediction
        ↓
Explainable Risk Output
```

Expected output:

* Object tracking pipeline
* Trajectory CSV
* Proposed model Version 1
* Initial future risk prediction result

---

### Month 5: Experiments and Explainability

Main goal: Improve model performance and make the system explainable.

Tasks:

* Improve dataset balance
* Add more difficult clips
* Tune hyperparameters
* Use weighted loss or focal loss
* Compare multiple models
* Perform ablation studies
* Add explainability visualization

Ablation examples:

* Without object tracking vs with object tracking
* Without future prediction vs with future prediction
* CNN-LSTM vs YOLO-LSTM vs proposed model
* Global dataset only vs Bangladesh fine-tuned model

Explainability output:

* Risky object bounding box
* Object-level risk score
* Attention heatmap
* Short text explanation

Example:

```text
Risk Level: High Risk
Risky Object: Rickshaw
Reason: Rickshaw is moving laterally toward the ego vehicle path.
```

Expected output:

* Final experiment table
* Ablation study
* Failure case analysis
* Explainable output video samples

---

### Month 6: Demo, Paper, and Final Presentation

Main goal: Prepare the final product.

Tasks:

* Build demo app using Streamlit, Gradio, Flask, or FastAPI
* Write final research paper/manuscript
* Prepare final project report
* Prepare GitHub documentation
* Prepare presentation slides
* Prepare demo video
* Finalize results and diagrams

Demo input:

* Upload a 3–5 second dashcam video clip

Demo output:

* Risk level
* Risk score
* Risky object bounding box
* Predicted object intent
* Short explanation

Expected output:

* Working demo app
* Final research paper draft
* Final report
* GitHub repository
* Presentation slides
* Demo video

---

## 📂 Expected Repository Structure

```text
bd-driveintent-core/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── month_1_learning/
│   ├── farhan/
│   ├── mortuza/
│   └── zunayed/
│
├── literature_review/
│   ├── paper_summaries/
│   ├── research_gap_matrix.xlsx
│   └── reading_list.md
│
├── dataset_processing/
│   ├── clip_extraction/
│   ├── frame_extraction/
│   ├── annotation_tools/
│   ├── metadata/
│   └── train_val_test_split/
│
├── datasets/
│   ├── sample_clips/
│   ├── annotations/
│   └── README_dataset.md
│
├── models/
│   ├── baseline_cnn/
│   ├── cnn_lstm/
│   ├── yolo_logic/
│   ├── yolo_lstm/
│   └── proposed_world_model/
│
├── tracking/
│   ├── bytetrack/
│   ├── deepsort/
│   └── trajectory_features/
│
├── experiments/
│   ├── configs/
│   ├── results/
│   ├── confusion_matrices/
│   └── ablation_studies/
│
├── explainability/
│   ├── gradcam/
│   ├── attention_maps/
│   └── risk_visualization/
│
├── demo/
│   ├── streamlit_app/
│   ├── fastapi_app/
│   └── sample_outputs/
│
├── paper/
│   ├── figures/
│   ├── tables/
│   ├── drafts/
│   └── final_manuscript/
│
└── docs/
    ├── weekly_progress/
    ├── meeting_notes/
    └── task_board.md
```

---

## ⚙️ Initial Setup: Local Environment

### 1. Clone the repository

```bash
git clone https://github.com/BD-DriveIntent/bd-driveintent-core.git
```

### 2. Navigate to the project directory

```bash
cd bd-driveintent-core
```

### 3. Create and activate a virtual environment

For Windows:

```bash
python -m venv venv
venv\Scripts\activate
```

For Linux/Mac:

```bash
python3 -m venv venv
source venv/bin/activate
```

### 4. Install required packages

```bash
pip install -r requirements.txt
```

### 5. Switch to your own branch

```bash
git switch <your-branch-name>
```

Example:

```bash
git switch farhan-dev
```

If your branch does not exist yet:

```bash
git checkout -b farhan-dev
```

---

## 🌿 Branch Naming Convention

Each member should work on their own development branch.

```text
farhan-dev
mortuza-dev
zunayed-dev
```

For specific features:

```text
farhan-yolo-training
mortuza-clip-extraction
zunayed-demo-app
```

---

## ✅ Git Workflow

### Step 1: Pull latest changes

```bash
git switch main
git pull origin main
```

### Step 2: Switch to your branch

```bash
git switch farhan-dev
```

### Step 3: Make your changes

Edit code, notebooks, scripts, or documentation.

### Step 4: Check changed files

```bash
git status
```

### Step 5: Add files

```bash
git add .
```

### Step 6: Commit changes

```bash
git commit -m "Add YOLO inference script"
```

### Step 7: Push to your branch

```bash
git push origin farhan-dev
```

### Step 8: Create a Pull Request on GitHub

After pushing, open GitHub and create a Pull Request from your branch to `main`.

---

## 📝 Commit Message Examples

Good commit messages:

```text
Add clip extraction script
Fix YOLO inference path issue
Update annotation guideline
Add CNN-LSTM baseline training code
Add weekly progress report for Week 2
```

Bad commit messages:

```text
update
final
new
change
done
code
```

---

## 📊 Dataset Label Format

The annotation file can be stored as CSV or JSON.

Example CSV format:

```csv
clip_id,video_path,label,risky_object,intent,time_of_risk,notes
clip_0001,data/clips/clip_0001.mp4,safe,none,none,none,Normal road scene
clip_0002,data/clips/clip_0002.mp4,caution,pedestrian,crossing,2.1,Pedestrian moving toward road
clip_0003,data/clips/clip_0003.mp4,high_risk,rickshaw,cut_in,1.8,Rickshaw entering ego path
clip_0004,data/clips/clip_0004.mp4,near_miss,cng,sudden_stop,3.4,CNG stopped suddenly
```

---

## 📌 Weekly Progress Format

Each member should submit a weekly progress note.

Example:

```markdown
# Week 2 Progress - Farhan

## Done
- Learned OpenCV video reading
- Extracted frames from sample dashcam video
- Tested YOLO on 20 sample frames

## Problems
- YOLO does not detect rickshaw properly
- Need better sample footage

## Next Week Plan
- Try fine-tuning YOLO on small rickshaw/CNG dataset
- Help with clip extraction pipeline

## Files Updated
- dataset_processing/frame_extraction/extract_frames.py
- month_1_learning/farhan/opencv_practice.ipynb
```

---

## 🧪 Minimum Success Target

If time becomes limited, the minimum target is:

* 5,000 labeled clips
* 3 risk labels: Safe, Caution, High Risk
* YOLO object detection
* CNN-LSTM baseline
* YOLO + tracking + risk prediction model
* Simple Streamlit demo
* Final report/paper draft

---

## 🚀 Strong Success Target

If progress is strong, the target is:

* 10,000–30,000 labeled clips
* 4 risk labels: Safe, Caution, High Risk, Near-Miss
* Rickshaw/CNG fine-tuned detector
* Object tracking pipeline
* Future risk prediction model
* Risky-object explanation
* Demo app
* Paper submission-ready manuscript

---

## 🧰 Tools and Technologies

Programming and ML:

* Python
* PyTorch
* OpenCV
* NumPy
* Pandas
* Scikit-learn

Computer Vision:

* YOLOv8 / YOLOv11
* RT-DETR
* CNN-LSTM
* VideoMAE
* TimeSformer
* SlowFast

Object Tracking:

* ByteTrack
* DeepSORT
* BoT-SORT
* OC-SORT

Annotation:

* CVAT
* Label Studio
* Roboflow
* VIA Annotation Tool

Experiment Tracking:

* TensorBoard
* Weights & Biases
* MLflow

Demo:

* Streamlit
* Gradio
* Flask
* FastAPI

---

## 🔐 Data Privacy and Ethics

Since dashcam footage may contain people, license plates, shops, houses, and public-road scenes, the team must handle the data carefully.

Rules:

* Blur faces before public release.
* Blur vehicle license plates before public release.
* Do not publish sensitive raw footage.
* Avoid recording private spaces.
* Use footage only for academic and research purposes.
* Store raw videos securely.
* Release only anonymized clips if the dataset is made public.
* Do not include personally identifiable information in the dataset.

---

## 📚 Research Direction

The project connects with the following research areas:

* Computer Vision
* Video Understanding
* Autonomous Driving
* World Models
* Future Risk Prediction
* Traffic Anomaly Detection
* Pedestrian Intention Prediction
* Explainable AI
* Intelligent Transportation Systems
* Bangladesh Road Scene Understanding

---

## 🏁 Final Expected Outputs

By the end of the project, the team aims to produce:

1. Bangladesh dashcam risk dataset
2. Object detection pipeline
3. Object tracking pipeline
4. Baseline risk prediction models
5. Proposed object-aware future risk prediction model
6. Explainable risky-object visualization
7. Working demo app
8. Final project report
9. Research paper/manuscript draft
10. Clean GitHub repository
11. Final presentation slides
12. Demo video

---

## 📌 Project Status

Current status:

```text
Planning and initial setup phase
```

Next immediate tasks:

* Create GitHub repository
* Create team branches
* Set up Python environment
* Run YOLO on sample road videos
* Start literature review
* Collect pilot dashcam footage
* Prepare annotation guideline

---

## 📄 License

This project is intended for academic and research purposes.

Dataset release, if any, will follow proper privacy, anonymization, and ethical guidelines.

---

## 🙌 Acknowledgement

This project is being developed as a computer vision research project focused on Bangladesh road safety and intelligent transportation. The team aims to contribute a practical, explainable, and locally relevant AI system for future traffic risk prediction.

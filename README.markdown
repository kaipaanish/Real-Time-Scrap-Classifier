# Real-Time Scrap Classifier & Robotic Pick Simulation

## Approach
This project simulates an AI vision pipeline for industrial scrap sorting. It involves preprocessing a subset of the Trash-ICRA19 dataset (250 images: 200 train, 50 val) and fine-tuning a YOLOv8n model for three classes (plastic, bio, ROV). A conveyor belt video featuring PET bottles is processed in real-time, displaying live frames with bounding boxes, pick points (visualized as crosshairs), and a dashboard overlay showing counts, material types, and timestamps.

## Libraries Used
- `ultralytics` (YOLOv8 implementation)
- `opencv-python-headless` (video processing and visualization)
- `yt-dlp` (video download from YouTube)
- `torch` (deep learning backend)
- `google-colab` (file handling and runtime environment)

## How to Run
1. Open Google Colab and create two new notebooks.
2. Copy the code from `Dataset_Prep_and_Training.ipynb` into the first notebook.
   - Run all cells to generate and download the `best.pt` model file.
3. Copy the code from `Real_Time_Simulation.ipynb` into the second notebook.
   - Upload the `best.pt` file in Cell 3.
   - Run all cells; Cell 6 displays live processing of the conveyor video.
4. Record the live output from Cell 6 for the demo using a screen recording tool.

## Challenges Faced
- Initial video processing took over 9 hours due to an untracked loop; resolved by switching to live frame display.
- Encountered `yt-dlp` command not found error; fixed by adding explicit installation steps.
- Model trained on underwater trash (Trash-ICRA19) struggled to detect metal or PET bottles accurately, indicating a dataset mismatch.

## Demo
[Link to 1–2 minute screen recording] (Upload your recording to an unlisted YouTube link, Google Drive, or Loom, e.g., https://youtu.be/xyz, and insert the URL here.)
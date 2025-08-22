# Fruit Freshness Classification (Ripe vs Rotten)

This project uses deep learning and computer vision to classify fruits as **fresh** or **rotten** using images. It leverages transfer learning with MobileNetV2 and is implemented in Python with TensorFlow and OpenCV.

---

## Features

- **Classifies**: Apples, Bananas, Oranges (fresh/rotten)
- **Transfer Learning**: MobileNetV2 backbone
- **Data Augmentation**: Rotation, shift, shear, zoom, flip
- **Webcam Inference**: Real-time prediction using your webcam
- **Easy Training**: Jupyter notebooks for reproducibility

---

## Project Structure

```
.
├── .gitignore
├── class_indices.json
├── CV workspace.code-workspace
├── CVModel1.ipynb
├── CVModel2.ipynb
├── fruit_model.h5
├── requirements.txt
└── fruits/
    ├── train/
    │   ├── freshapples/
    │   ├── freshbanana/
    │   ├── freshoranges/
    │   ├── rottenapples/
    │   ├── rottenbanana/
    │   └── rottenoranges/
    ├── val/
    │   └── ... (same as train)
    └── test/
        └── ... (same as train)
```

---

## Dataset

- **Download**: [Fruit Freshness Dataset (Google Drive)](https://drive.google.com/file/d/1faWWob295ZXM7SVsISgSdudj42B7TF3o/view?usp=sharing)
- **Structure**: Unzip into the `fruits/` folder as shown above. Each subfolder contains images for a specific class.

---

## Setup

1. **Clone this repository**
2. **Install dependencies**  
   ```
   pip install -r requirements.txt
   ```
3. **Download and extract the dataset**  
   Place the extracted `fruits/` folder in the project root.

---

## Usage

### Training

- Open [CVModel2.ipynb](CVModel2.ipynb) in Jupyter or VS Code.
- Run all cells to train the model.
- The model will be saved as `fruit_model2.h5`.

### Inference

- Use the webcam inference code in [CVModel2.ipynb](CVModel2.ipynb) (last code cell).
- The script will open your webcam and display predictions in real time.

---

## Model Details

- **Architecture**: MobileNetV2 (pretrained on ImageNet, top removed)
- **Custom Layers**: GlobalAveragePooling, Dropout, Dense (128), Dense (6, softmax)
- **Classes**:  
  - freshapples
  - freshbanana
  - freshoranges
  - rottenapples
  - rottenbanana
  - rottenoranges

---

## Results

- **Accuracy**: ~94% validation accuracy (see training plots in the notebook)
- **Tested on**: [CVModel2.ipynb](CVModel2.ipynb)

---

## Troubleshooting

- If predictions are swapped (e.g., rotten bananas predicted as ripe), check:
  - The mapping from class index to label in the code.
  - The dataset folder names and their order in `class_indices.json`.
  - That the dataset is correctly split into train/val/test.

---

## References

- [MobileNetV2 Paper](https://arxiv.org/abs/1801.04381)
- [TensorFlow Keras Documentation](https://www.tensorflow.org/api_docs/python/tf/keras)

---

## License

Copyright (c) 2025 Sam T James

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE
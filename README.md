Hybrid Quantum-Classical Predictive Maintenance

Industrial Motor Bearing Fault Detection Using Quantum Machine Learning

📌 Project Overview

This project explores a Hybrid Quantum-Classical Machine Learning approach for detecting industrial motor bearing faults using sensor data from the Case Western Reserve University (CWRU) Bearing Dataset.

The model combines classical neural networks with a parameterized quantum circuit to classify different motor bearing conditions.

🎯 Objectives

- Detect abnormal motor bearing conditions using sensor data.
- Explore the application of quantum machine learning in predictive maintenance.
- Combine classical deep learning with quantum computing.
- Classify different bearing fault categories.

🛠️ Technologies Used

- Python
- PyTorch
- PennyLane
- Google Colab
- Kaggle
- NumPy
- Scikit-learn

📊 Dataset

CWRU Bearing Dataset

- 10 bearing-condition classes
- 2,300 samples
- 9 input features
- Training and testing datasets

The dataset contains normal and faulty bearing conditions, including Ball, Inner Race (IR), and Outer Race (OR) faults.

⚙️ Model Architecture

The hybrid model consists of:

1. Classical Input Layer: Processes the extracted sensor features.
2. Quantum Layer: Uses a parameterized quantum circuit with 4 qubits and Strongly Entangling Layers.
3. Classical Output Layer: Produces classification scores for 10 bearing-condition classes.

🔄 Workflow

1. Dataset loading
2. Data preprocessing
3. Feature preparation
4. Hybrid quantum-classical model construction
5. Model training
6. Testing and evaluation

📈 Results

The model was trained using PyTorch and PennyLane.

Detailed classification performance and evaluation results are available in the Jupyter Notebook.

🚀 How to Run

1. Open the notebook in Google Colab.
2. Download the CWRU Bearing Dataset from Kaggle.
3. Update the dataset path.
4. Run the notebook cells sequentially.

📁 Repository Structure

Quantum-Predictive-Maintenance/
│
├── Quantum_predictive_maintenance.ipynb
└── README.md

🎓 Learning Outcomes

- Understanding quantum machine learning fundamentals.
- Implementing parameterized quantum circuits.
- Integrating PennyLane with PyTorch.
- Applying hybrid quantum-classical models to predictive maintenance.

---

Project Type: Academic / Research Project
Domain: Quantum Machine Learning | Predictive Maintenance

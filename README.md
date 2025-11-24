# DNN-CIFAR10-Classifier

This repository contains the source code and documentation for a deep learning project focused on implementing and training a Deep Neural Network (DNN) model for a multi-class image classification task.

📂 Project Structure

.
├── DL_(DNN) (1) (2).ipynb   # The main Jupyter notebook containing all code, training, and analysis.
├── project_description.md   # High-level overview of the project.
└── README.md                # This file.


🛠 Prerequisites

Ensure you have Python 3.8+ installed.

🚀 Setup and Installation

Clone the repository:

git clone [YOUR_REPOSITORY_URL]
cd [YOUR_REPOSITORY_NAME]


Create a virtual environment (Recommended):

python -m venv venv
source venv/bin/activate  # On Windows, use `venv\Scripts\activate`


Install the required packages:
The core dependencies for running the notebook are:

pip install tensorflow keras numpy matplotlib jupyter


(Note: If the notebook uses PyTorch instead of TensorFlow, replace the installation list accordingly.)

▶️ Usage

Running the Jupyter Notebook

Start the Jupyter Notebook server:

jupyter notebook


Open the notebook:
In your web browser, navigate to the Jupyter interface and click on DL_(DNN) (1) (2).ipynb.

Execute the cells:
Run all cells sequentially. The notebook will:

Load the dataset (e.g., CIFAR-10).

Preprocess the data.

Define and compile the DNN model.

Train the model.

Evaluate the model and display performance plots.

📈 Model and Performance

The project implements a dense, fully-connected Deep Neural Network (DNN).

Target Task: Multi-class classification (e.g., 10 image classes).

Key Finding: The model achieved approximately 51.5% validation accuracy, but showed signs of overfitting (high training accuracy vs. lower validation accuracy).

Refer to the Project Report (project_report.md) for a detailed breakdown of the model architecture and training parameters.

📝 License

This project is licensed under the MIT License.

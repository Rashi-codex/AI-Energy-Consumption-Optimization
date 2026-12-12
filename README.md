# ⚡ ECO Dashboard – AI-Powered Energy Consumption Optimization

An intelligent and interactive dashboard designed to analyze electricity consumption, predict future energy usage, and provide insights that support smarter energy management.

The **ECO Dashboard** combines Machine Learning, data analytics, and interactive visualizations to help users understand their energy consumption patterns and explore ways to reduce electricity usage and carbon emissions.

## 🌟 Project Overview

Energy consumption is increasing rapidly, making efficient energy management more important than ever.

ECO Dashboard aims to transform raw electricity consumption data into meaningful insights. It uses historical energy data and a Machine Learning model to support energy prediction, consumption analysis, and optimization.

The platform provides an easy-to-use interface where users can explore energy trends, understand consumption patterns, and experiment with different energy-saving scenarios.

## 🚀 Key Features

### 1. Interactive Dashboard
- Displays important energy consumption metrics.
- Provides visual summaries of electricity usage.
- Helps users understand overall consumption patterns.

### 2. Energy Consumption Prediction
- Uses a trained Random Forest Regression model.
- Analyzes historical consumption patterns.
- Helps estimate future energy consumption.

### 3. Consumption Analysis
- Presents energy trends through interactive charts.
- Supports exploration of consumption patterns.
- Makes complex energy data easier to understand.

### 4. Smart Energy Recommendations
- Provides suggestions for improving energy efficiency.
- Highlights opportunities to reduce unnecessary consumption.
- Encourages responsible electricity usage.

### 5. What-If Energy Simulator
- Allows users to explore hypothetical energy-saving scenarios.
- Helps understand how changes in consumption can affect energy usage.

### 6. Carbon Footprint Calculator
- Helps estimate the environmental impact of electricity consumption.
- Encourages awareness of carbon emissions.

### 7. Energy Goals and Progress
- Supports setting energy-saving goals.
- Helps users monitor their progress towards more efficient energy usage.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Interactive dashboard and user interface |
| Pandas | Data processing and manipulation |
| NumPy | Numerical computations |
| Scikit-learn | Machine Learning model |
| Random Forest Regression | Energy consumption prediction |
| Plotly | Interactive data visualizations |
| Git & GitHub | Version control and project hosting |
| Git LFS | Management of large project files |

## 🧠 Machine Learning Approach

The project uses **Random Forest Regression** to learn patterns from historical electricity consumption data.

The model helps estimate energy consumption based on the input features available in the training dataset.

The general workflow is:

1. Collect historical electricity consumption data.
2. Clean and preprocess the dataset.
3. Prepare relevant features for model training.
4. Train the Random Forest Regression model.
5. Save the trained model.
6. Use the model within the dashboard for predictions.
7. Present insights through interactive visualizations.

## 📂 Project Structure

```text
ECO-Dashboard/
│
├── app.py
├── requirements.txt
│
├── data/
│   ├── cleaned_data.csv
│   └── feature_data.csv
│
├── models/
│   └── energy_model.pkl
│
├── scripts/
│   └── train_model.py
│
├── utils/
│   ├── charts.py
│   ├── data_gen.py
│   ├── models.py
│   └── recommendations_engine.py
│
├── views/
│   ├── dashboard.py
│   ├── prediction.py
│   ├── analysis.py
│   ├── recommendations.py
│   ├── simulator.py
│   ├── goals.py
│   └── settings.py
│
└── README.md
```

*Note: Update the folder structure above if your actual project directory has different filenames or additional folders.*

## 💻 Installation and Setup

### Prerequisites
- Python 3.9 or above
- Git
- VS Code (recommended)

### Step 1: Clone the Repository

```bash
git clone https://github.com/Rashi-codex/AI-Energy-Consumption-Optimization.git
```

### Step 2: Navigate to the Project Folder

```bash
cd AI-Energy-Consumption-Optimization
```

If ECO Dashboard is inside a separate folder:

```bash
cd "ECO DASHBOARD"
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Run the Application

```bash
python -m streamlit run app.py
```

### Step 5: Open in Browser

Streamlit will provide a local URL, generally:

```text
http://localhost:8501
```

Open this URL to explore the dashboard.

## 📊 Expected Outcomes

- Better understanding of electricity consumption patterns.
- Data-driven energy consumption predictions.
- Improved awareness of energy efficiency.
- Exploration of potential energy-saving opportunities.
- Greater awareness of environmental impact.

## 🔮 Future Scope

- Integration with real-time smart meter data.
- More advanced forecasting models.
- Personalized energy-saving recommendations.
- IoT-based energy monitoring.
- Automated anomaly detection.
- Integration with renewable energy monitoring systems.

## 🎯 Project Objective

The main objective of ECO Dashboard is to make energy consumption analysis more accessible, interactive, and meaningful.

Instead of simply displaying electricity usage, the platform aims to help users understand their consumption, explore possible improvements, and make more informed energy-management decisions.


---

*ECO Dashboard – Turning Energy Data into Smarter Decisions.*

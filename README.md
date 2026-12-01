# Self Healing Intelligent Cloud System Using ML Based Anomaly Detection

### About the Project

AURA-HEAL is a web app for keeping an eye on system health and showing how a service might respond when something goes wrong. It brings together a browser dashboard, a Flask backend, an anomaly-detection model, and a recovery decision engine.

The app can also use Gemini to explain possible causes of an issue and answer operations questions. Its virtual machines and recovery actions are simulations, so it does not control a real cloud environment.

### Project Modules

**1. Infrastructure Monitoring Dashboard**

The dashboard shows resource use and health information from the computer running the backend. It includes:

- CPU, memory, disk, and response-time metrics.
- Overview and system information pages.
- Graphs, service status, and monitoring logs.
- A page showing simulated virtual machines.

**2. Anomaly Detection and Recovery**

This part looks for unusual system conditions and selects a recovery action. The flow includes:

- Collecting and checking system metrics.
- Classifying metrics with the included Random Forest model.
- Optionally asking Gemini for a root-cause explanation.
- Choosing and simulating a recovery action.
- Checking the recovery status and recording the event.

Depending on the issue, the demo can simulate restarting or replacing an instance, rerouting traffic, scaling out, or escalating the incident.

**3. Load and Fault Simulation**

Use the browser-based tools to send demo traffic or simulate CPU, memory, disk, and response-time load. You can then watch how the dashboard and recovery flow respond.

### Key Features

- Live system-resource monitoring.
- Dashboard views for graphs, logs, system details, and simulated virtual machines.
- Anomaly classification with a machine-learning model.
- Recovery decisions based on system metrics and issue details.
- A simulated healing flow with incident logs.
- Optional Gemini root-cause analysis and operations chat.
- Traffic prediction and “what-if” estimates.
- Load simulation for CPU, memory, disk, and response time.

### Technologies Used

| Category | Technologies |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, Flask, Flask-CORS |
| Machine Learning | Scikit-learn, Random Forest, Joblib |
| Monitoring and Data | psutil, Pandas, CSV |
| Configuration | python-dotenv |
| Version Control | Git, GitHub |

### Machine Learning Model

| Application | Model | Model File |
|---|---|---|
| System anomaly classification | Random Forest Classifier | `new_backend/projectssssssss/models/trained_model.pkl` |

The model can be retrained with `new_backend/projectssssssss/models/train_model.py`. That script uses the sample data in `new_backend/projectssssssss/monitoring/datasets/system_metrics.csv` and saves the updated model in the `models` folder.

### System Workflow

**Monitoring and Recovery:**

System Metrics → Anomaly Check → Model Classification → Optional AI Diagnosis → Recovery Decision → Simulated Recovery → Status and Logs

**Load Simulation:**

Choose a Load Type → Set Load and Duration → Send Requests to the Flask Backend → View Changes on the Dashboard

### System Architecture

The dashboard runs in the browser and gets its data from the Flask backend. The backend serves the pages in `new_frontend`, reads metrics from the computer it is running on, and provides API routes for analysis and simulations. Virtual-machine and recovery state is kept as part of the demo.



### Project Objectives

- Make system health and resource use easier to view in one dashboard.
- Demonstrate how a machine-learning model can flag unusual metrics.
- Show how monitoring data can inform recovery decisions.
- Simulate recovery actions and keep a record of the results.
- Explore how load tests affect system metrics.
- Add AI-generated explanations to help interpret infrastructure events.

### Run Locally

Install Python 3.10 or newer, then open a terminal at the repository root and run:

```bash
cd new_backend/projectssssssss
python -m venv .venv
```

Install the dependencies and start the app:

```bash
pip install -r requirements.txt
python app.py
```

Visit [http://127.0.0.1:5001/](http://127.0.0.1:5001/) to open the dashboard. The backend uses port `5001` by default.


### Future Scope

- Connect recovery actions to a real infrastructure platform.
- Train and evaluate the detector with larger, more varied datasets.
- Let users adjust thresholds and configure alerts.
- Add sign-in and user roles for dashboard access.
- Expand the load and fault simulations to compare recovery options.
- Document deployment and day-to-day operation.

### Authors
** Ananya| Pranam Shetty| Sharanya| Vilas Raj **
Department of computer Science and Engineering(Artificial Intelligence and Machine Learning)

A J Institute of Engineering and Technology, Mangaluru

### Project Guide: Dr. Pradeep Udupa


### GitHub Repository

[[AURA-HEAL – Cloud Infrastructure Monitoring and Self-Healing Demo](https://github.com/sharanyakulal17/Aura-Heal)](https://github.com/sharanyakulal17/Aura-Heal)

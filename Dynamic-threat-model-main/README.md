# AutoTreeAI — LLM-Powered Automotive Cyber Threat Modeling

AutoTreeAI is an end-to-end framework for **automated automotive cyber-threat modeling** using Large Language Models (LLMs).
It converts natural-language threat descriptions into structured **Mermaid.js attack trees**, enabling rapid cyber-risk analysis for modern vehicles.

---

##  Overview

This project provides a complete workflow to:

* Generate **automotive attack trees** using GPT models
* Store prompts and generated trees in **MongoDB Atlas**
* Visualize attack trees using a **Gradio interface**
* Export hierarchical attack paths to **CSV**
* Deploy the system publicly via **Render**

It includes a curated library of **50+ automotive threat prompts** (CAN Bus, ECU attacks, sensor spoofing, infotainment compromise, etc.).

---

##  Key Features

* **AI-Generated Attack Trees** — full 3-level hierarchical trees in Mermaid format
* **MongoDB Prompt Library** — auto-insert, fetch, update prompts
* **Interactive Gradio UI** — 3 tabs (Generate, Library, Custom Prompt)
* **CSV Export** — converts Mermaid trees into tabular form
* **Alias Matching** — multiple names map to the same threat
* **Live Web Deployment** — hosted on Render

---

##  Live Demo

🔗 **[https://threat-model-3.onrender.com](https://threat-model-3.onrender.com)**
*(May take 45–90 seconds to wake up due to free hosting.)*

---

##  Project Structure

| File / Folder                   | Description                                  |
| ------------------------------- | -------------------------------------------- |
| `ATT2.json`                     | 50 curated automotive threat prompts         |
| `Threat_modelling_6thsem.ipynb` | Notebook for MongoDB upload + LLM evaluation |
| `app.py`                        | Main Gradio application                      |
| `requirements.txt`              | Python dependency list                       |
| `.env`                          | Environment variables (not committed)        |
| `README.md`                     | Project documentation                        |

---

##  Tech Stack

### **Languages & Frameworks**

* Python 3.10+
* Gradio UI Framework
* Mermaid.js (for attack tree diagrams)

### **AI / LLMs**

* OpenAI GPT-4 / GPT-4-Turbo

### **Database**

* MongoDB Atlas
* pymongo client

### **Utilities**

* pandas
* json / csv
* regex (parsing mermaid output)

### **Deployment**

* Render Cloud Platform

---

##  Setup & Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Keerthana1367/Dynamic-threat-model.git
cd Dynamic-threat-model
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

Or manually:

```bash
pip install openai gradio pymongo pandas
```

### 3. Add API Keys

Create a `.env` file:

```
OPENAI_API_KEY=your_openai_key
MONGODB_URI=your_mongodb_uri
```

### 4. Run the App Locally

```bash
app.py
```

Gradio will launch at:

```
http://localhost:7860
```

---

##  Dataset — `ATT2.json`

Includes 50+ predefined automotive threat prompts such as:

* CAN bus injection
* OBD-II port exploitation
* ECU firmware manipulation
* Sensor spoofing
* OTA update exploitation
* Infotainment system compromise

Each entry contains:

* `label`
* `aliases`
* `prompt`

---

##  Gradio UI Overview

### **Tab 1 — Generate Attack Tree**

Select threat label → LLM generates Mermaid attack tree.

### **Tab 2 — Threat Library**

View existing trees → export CSV → regenerate.

### **Tab 3 — Custom Prompt**

Enter a new scenario → store prompt + generated tree automatically.

---

##  CSV Export Format

CSV contains the expanded hierarchical attack path:

| Surface Goal | Attack Vector | Technique | Method | Path |
| ------------ | ------------- | --------- | ------ | ---- |

Path example:

```
CAN Bus Compromise > Message Injection > Replay Attack > Packet Capture
```




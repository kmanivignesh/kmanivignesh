<h1 align="center">Mani Vignesh</h1>

<p align="center"><b>Final-year B.Tech CSE (AI) · Software Engineering · AI / ML</b></p>

<p align="center">
  <a href="https://github.com/kmanivignesh">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=2600&pause=900&color=00F5FF&center=true&vCenter=true&width=760&height=44&lines=Software+Engineering+%E2%80%A2+Full-Stack+%E2%80%A2+AI+%2F+ML;Computer+Vision+%E2%80%A2+NLP+%E2%80%A2+Big+Data;Concept+%E2%86%92+Prototype+%E2%86%92+Deployment" alt="Software Engineering, Full-Stack, AI and ML"/>
  </a>
</p>

<p align="center">
  <img alt="Open to work" src="https://img.shields.io/badge/OPEN%20TO%20WORK-2027%20Internships%20%26%20Full--time-00C4D9?style=for-the-badge&labelColor=0D1117"/>
  <img alt="Location" src="https://img.shields.io/badge/Bengaluru-India-FF2E97?style=for-the-badge&labelColor=0D1117"/>
</p>

---

## At a glance

| 🎓 CGPA | 🧩 LeetCode | 📄 Publications | 🛠️ Projects | 📦 Largest dataset |
|:--:|:--:|:--:|:--:|:--:|
| **8.87 / 10** | **350** problems | **2** (IEEE · Springer) | **8+** shipped | **466K+** records |

---

## About me

```python
class ManiVignesh:
    education  = "B.Tech CSE (AI), Amrita Vishwa Vidyapeetham, Bengaluru (2023 - present)"
    focus      = ["Software Development", "Full-Stack", "Computer Vision", "NLP", "Big Data"]
    strength   = "Ownership: takes a project from concept to deployment"
    practice   = "350 LeetCode problems, Data Structures & Algorithms"
    leads      = "Teams, from planning to delivery"
    looking_for = "2027 internships & full-time roles in Software Engineering / Applied AI"
```

---

## How I build

```python
def build(idea):
    problem = understand(idea)            # real-world problem first
    data    = collect(problem) | clean()  # PySpark / Pandas pipelines
    model   = train(data) | evaluate()    # PyTorch / TensorFlow / Scikit-learn
    api     = serve(model)                # Flask / FastAPI / Django REST APIs
    ui      = design(api)                 # React dashboards
    return containerize(ui)               # Docker, then deploy
```

```mermaid
%%{init: {'theme':'dark','themeVariables':{'primaryColor':'#0d1117','primaryTextColor':'#ffffff','primaryBorderColor':'#00C4D9','lineColor':'#7B2FF7','fontFamily':'monospace'}}}%%
flowchart LR
    A([💡 Idea]) --> B[📦 Data]
    B --> C[🧠 Model]
    C --> D[⚙️ API]
    D --> E[🖥️ React UI]
    E --> F([🚀 Deploy])
    F -. feedback .-> A
    classDef cy stroke:#00C4D9,stroke-width:2px;
    classDef vi stroke:#7B2FF7,stroke-width:2px;
    classDef pk stroke:#FF2E97,stroke-width:2px;
    class A,B cy;
    class C,D vi;
    class E,F pk;
```

---

## Projects

<table>
<tr>
<td width="50%" valign="top">

### 🔐 [ImageShieldX](https://github.com/kmanivignesh/ImageShieldX)
`Computer Vision` · `Cryptography`

Selective **ROI encryption for ID-card images**. A **YOLO26n** model finds the sensitive regions, only those are encrypted, and the rest of the image stays usable.

🛠️ Python · YOLO · FastAPI · React

</td>
<td width="50%" valign="top">

### 🗣️ GrievAI
`NLP` · `RAG` · `LLM Evaluation`

Priority routing for **public grievances**: ~50K complaints across 8 government departments.

🎯 **97.78%** department accuracy (DistilBERT)<br/>
⚡ **89.86%** priority prediction<br/>
🧠 RAG (MiniLM + ChromaDB) with multi-provider LLM fallback<br/>
📏 Automated LLM evaluation (Faithfulness, ROUGE-L, BERTScore…)

🛠️ DistilBERT · ChromaDB · Flask · REST APIs

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🦺 [Workplace Safety Violation Detection](https://github.com/kmanivignesh/Workplace-Safety-Violation-Detection-using-Computer-Vision-and-YOLO-Models)
`Computer Vision` · `YOLOv8 / v9 / v10`

Real-time detection of **missing PPE and smoking** violations.

📦 3,200 PPE + 4,223 smoking images<br/>
🏆 YOLOv9c: **86.8% mAP@50** on PPE

🛠️ PyTorch · OpenCV · Flask

</td>
<td width="50%" valign="top">

### 💧 [Groundwater Risk Prediction](https://github.com/kmanivignesh/Groundwater-Depletion-and-Contamination-Risk-in-Vulnerable-Regions-Using-pyspark)
`Big Data` · `PySpark`

Rainfall, water-quality & water-level data (2019-23) unified into **~466K records across 394 districts**.

📈 **R² 0.79** WQI prediction<br/>
✅ **97.9%** contamination-risk accuracy

🛠️ PySpark · MongoDB · Scikit-learn · Flask

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🌾 AgriFusionNet
`Deep Learning` · `Explainable AI`

**Multimodal paddy leaf disease detection**: fuses leaf images, variety metadata and crop age to classify 12 diseases + healthy (13 classes).

🏆 **89.17%** accuracy with DenseNet201 + SE attention<br/>
🔍 Grad-CAM & SHAP interpretability, CNN vs Vision Transformer comparison

🛠️ TensorFlow/Keras · DenseNet201 · SHAP · Grad-CAM

</td>
<td width="50%" valign="top">

### 💼 YuktiJobs
`Full-Stack` · `Product`

MERN job portal with **live job feeds**, OTP + JWT role-based auth, Recharts dashboards and a skill-based job/course recommender.

🛠️ React · Node · Express · MongoDB · Docker

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🍱 Annadan (FoodLink)
`Social Impact` · `Product Owner`

Connects **food donors with NGOs**: donation management, food matching, pickup scheduling, ML urgency scoring and an **Explainable-AI chatbot**. Led as Product Owner of a team of 3.

🛠️ Django · PostgreSQL · Scikit-learn

</td>
<td width="50%" valign="top">

### ⛓️ TrustChain
`Blockchain` · `Transparency`

Blockchain-based **NGO donation verification**. Solidity smart contracts, digital signatures and Keccak-256 digests make every donation traceable.

🛠️ React · Express · MongoDB · MetaMask · Hardhat

</td>
</tr>
</table>

👉 [**Browse all 31 repositories**](https://github.com/kmanivignesh?tab=repositories)

---

## Currently exploring

| | |
|:--|:--|
| 💻 **Software Development** | Scalable backend systems, APIs and clean architecture |
| 🌐 **Full-Stack Development** | Production-ready web applications |
| 👁️ **Computer Vision** | Real-time detection and recognition systems |
| 📝 **Natural Language Processing** | Applied NLP for real-world applications |
| 📊 **Big Data & Data Engineering** | Distributed data processing with PySpark |

---

## Tech stack

*Click a group to expand.*

<details open>
<summary><b>Languages</b></summary>
<br/>

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

</details>

<details>
<summary><b>AI / ML & Vision</b></summary>
<br/>

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white) ![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![YOLO](https://img.shields.io/badge/YOLO-00F5FF?style=flat-square) ![Transformers](https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![RAG](https://img.shields.io/badge/RAG-7B2FF7?style=flat-square) ![ChromaDB](https://img.shields.io/badge/ChromaDB-FF2E97?style=flat-square) ![SHAP](https://img.shields.io/badge/SHAP-008080?style=flat-square) ![Grad-CAM](https://img.shields.io/badge/Grad--CAM-8A2BE2?style=flat-square)

</details>

<details>
<summary><b>Backend & Full-Stack</b></summary>
<br/>

![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-444444?style=flat-square&logo=express&logoColor=white) ![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-3BABC3?style=flat-square&logo=flask&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![REST APIs](https://img.shields.io/badge/REST%20APIs-7B2FF7?style=flat-square) ![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)

</details>

<details>
<summary><b>Data & Databases</b></summary>
<br/>

![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

</details>

<details>
<summary><b>Cloud & Tools</b></summary>
<br/>

![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square&logo=amazonaws&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)

</details>

---

## Publications

| 📄 Paper | 🏛️ Venue | 🔗 Link |
|:--|:--|:--|
| **Smart Water Surveillance System for Critical Points in Food Industry Using IoT and Machine Learning** | IEEE INSPECT 2025 | [IEEE Xplore](https://ieeexplore.ieee.org/abstract/document/11350916) |
| **Smart Image Cleanup Tool: An AI-Driven Solution for Efficient Image Management** | EAI IC4S 2025 | [Springer](https://link.springer.com/chapter/10.1007/978-3-032-22834-5_11) |

## Certifications

- ☁️ **AWS Academy Graduate**: Cloud Foundations (20 hours)
- 🌱 **1M1B AI + Sustainability Virtual Internship** (IBM SkillsBuild)
- 🗄️ **Infosys Springboard**: Database Management System (DBMS) SQL, Complete Pack
- 🧠 **MathWorks**: Deep Learning Onramp · Image Processing Onramp

---

## Let's connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mani-vignesh-kothuri-5b3010321/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:kmvignesh2005@gmail.com)
[![LeetCode](https://img.shields.io/badge/LeetCode-350%20solved-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/u/mani_vignesh/)

<p align="center"><i>"Ship it, then make it better."</i> ⚡</p>

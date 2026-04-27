# Traffic-aware-Hierarchical-Federated-Learning-for-IoT-networks
Major project- Group 13 CSE
# 🚀 Traffic-Aware Hierarchical Federated Learning for IoT Intrusion Detection

📄 *Based on our journal work: “Traffic-Aware Hierarchical Federated Learning for Intrusion Detection in IoT Networks”*

---

## 📌 Overview

The rapid growth of IoT systems has introduced serious security challenges, making traditional centralized Intrusion Detection Systems (IDS) inefficient due to:

- ❌ Privacy risks (raw data sharing)  
- ❌ High communication overhead  
- ❌ Poor scalability in distributed environments  

This project implements a **Traffic-Aware Hierarchical Federated Learning (TA-HFL)** framework that enables:

- ✅ Privacy-preserving distributed learning  
- ✅ Efficient handling of non-IID data  
- ✅ Scalable multi-level model aggregation  
- ✅ Behavior-aware collaboration between IoT devices  

---

## 🧠 Core Idea

Instead of training a single global model directly, the system:

1. Groups IoT devices based on **traffic behavior**
2. Performs **cluster-level federated learning**
3. Aggregates cluster models into a **global model**

---

## ⚙️ Methodology

### 🔹 1. Local Data Processing
- Device-wise data partitioning  
- Z-score normalization  
- Missing value handling  

---

### 🔹 2. Behavioral Signature Construction
Each device is represented using:
- Mean & standard deviation  
- Attack ratio  
- PCA-based embeddings  

---

### 🔹 3. Traffic-Aware Clustering
- Hierarchical clustering (K = 3)  
- Quality-aware cluster selection  
- Groups behaviorally similar devices  

---

### 🔹 4. Hierarchical Federated Learning

Two-tier aggregation:

- **Tier 1 (Cluster Level):**  
  Devices within a cluster collaboratively train  

- **Tier 2 (Global Level):**  
  Cluster models are aggregated  

---

## 🔁 Federated Learning Pipeline

<img width="5040" height="2835" alt="Nbaiot_Workflow" src="https://github.com/user-attachments/assets/59c4a9ac-6d03-46a9-88dc-ad22a022924a" />
<img width="505" height="174" alt="Performancecomp" src="https://github.com/user-attachments/assets/e67c780b-c083-4d55-b128-151839b83bd3" />

---

## 🤖 Model Details

- Model: Multi-Layer Perceptron (MLP)  
- Input: 115 features  
- Hidden Layers: 128 → 64 (ReLU)  
- Output: Sigmoid  

**Training Configuration:**
- Loss: Binary Cross Entropy  
- Optimizer: Adam (lr = 1e-3)  
- Batch Size: 1024  
- Epochs: 10  

---

## 📊 Dataset

- **N-BaIoT Dataset**
- Real-world IoT traffic from 9 devices  
- Includes botnet attacks (Mirai, BASHLITE)  

**Key Characteristics:**
- Highly imbalanced dataset  
- Non-IID distribution across devices  

---

## 📈 Results

| Model Type   | F1 Score |
|--------------|---------|
| Local Model  | ~0.9999 |
| Cluster Model| ~0.9602 |
| Global Model | ~0.8899 |

---

## 📉 Performance Comparison

<img width="505" height="174" alt="Performancecomp" src="https://github.com/user-attachments/assets/4e674f25-e5c2-4994-a539-7645e4952e5a" />


---

## 🔍 Key Insights

- Local models achieve near-perfect detection  
- Cluster models balance **accuracy + collaboration**  
- Global model improves **generalization** with slight trade-offs  
- Hierarchical FL reduces communication overhead  

---

## ⚖️ Key Contributions

- ✅ Traffic-aware clustering for IoT devices  
- ✅ Hierarchical federated learning framework  
- ✅ Two-tier aggregation strategy  
- ✅ Robust performance under non-IID settings  

---

## ⚠️ Limitations

- Weak clustering separability due to similar attack patterns  
- Global model performance trade-off for highly distinct devices  
- Simulation-based (no real-world deployment)  

---

## 🔮 Future Work

- Dynamic/adaptive clustering  
- Real-time IoT deployment  
- Secure aggregation techniques  
- Edge-optimized lightweight models  

---

## 🛠 Tech Stack

- Python 3.10  
- TensorFlow / Keras  
- NumPy, Pandas  
- Scikit-learn  
- Google Colab (GPU-enabled)  

---

## ▶️ How to Run

```bash
git clone <your-repo-link>
cd <repo-name>
pip install -r requirements.txt

## LSTM: Long Short-Term Memory Network
*by Dr. Iffat Gheyas*


A **Long Short-Term Memory (LSTM)** network is a type of deep neural network that extracts **temporal features** from sequential input data. LSTM networks are especially designed to capture both **short-term** and **long-term dependencies** in time-series, speech, or sequential signals.

An LSTM model typically consists of one or more **hidden layers** of LSTM units, followed by one or more **fully connected (dense) layers**. Each **hidden layer** learns temporal patterns at different levels of abstraction:

- The **first LSTM layer** takes raw input sequences (e.g., frame-wise CNN features or time-series measurements) and extracts **low-level temporal features**.
- Each **subsequent LSTM layer** receives the output (hidden states) of the previous layer and extracts **higher-level temporal patterns**, similar to how deeper layers in a CNN learn higher-level spatial features.

The output from the **final LSTM layer** — or, optionally, concatenated outputs from multiple LSTM layers — is **flattened** into a single feature vector. This vector is then passed to a **fully connected layer**, typically a shallow feedforward neural network (e.g., a Multi-Layer Perceptron or MLP), which produces the **final prediction** for classification or regression.

## Understanding LSTM Layers, Cells, and Gates

### 📐 LSTM Layer and Time Step Structure

Each **LSTM hidden layer** consists of a sequence of **LSTM cells**, where each cell corresponds to a **single time step** in the input sequence. These cells are aligned along the time axis.

- All cells in the same layer **share the same weights** (parameters), but each cell maintains its **own memory state** for the time step it represents.
- This design enables the LSTM to model sequential dependencies over time.

---

![image](https://github.com/user-attachments/assets/88a20bfc-f258-4a79-b19e-110a421efdec)
![image](https://github.com/user-attachments/assets/04325fab-6a07-446f-8150-b024084b5608)
![image](https://github.com/user-attachments/assets/eb179986-aa33-40fe-be23-c8681951962c)
![image](https://github.com/user-attachments/assets/9bc6e795-783a-4b68-aa2f-70aac3b0c68c)
![image](https://github.com/user-attachments/assets/01399a80-498f-41b8-8edc-ea3c52346b63)
![image](https://github.com/user-attachments/assets/2337ee3f-726f-46c6-a6ca-46cae2a4cd64)
![image](https://github.com/user-attachments/assets/d2948feb-1f84-4ca2-98f0-d989b1eeed80)
![image](https://github.com/user-attachments/assets/e703cbb4-708b-4069-833b-4fe5c3fa3592)
![image](https://github.com/user-attachments/assets/97e4831b-45c3-4ec2-8bf4-6c78f063d427)
![image](https://github.com/user-attachments/assets/501f6f5f-1807-4ed4-a9a6-04f1a526a12b)
![image](https://github.com/user-attachments/assets/5a3bce79-48de-4d71-9803-2120b30bdd02)
![image](https://github.com/user-attachments/assets/95e59e26-7970-4d37-b45e-222ec1749283)
![image](https://github.com/user-attachments/assets/099ef29f-5134-4679-bd40-613d08647b22)
![image](https://github.com/user-attachments/assets/7ade5efe-12f7-41e3-9609-435b9eeac44c)
![image](https://github.com/user-attachments/assets/6911cb34-f716-46fa-890b-a34a2ed8930d)

![image](https://github.com/user-attachments/assets/04463add-c0f3-4e79-bcd0-23c5099543d3)
![image](https://github.com/user-attachments/assets/82246cce-7d50-43e9-8f3d-23f6f8000bd0)
![image](https://github.com/user-attachments/assets/751d62ce-0068-46a1-bdeb-ead050ccaa8c)
![image](https://github.com/user-attachments/assets/b2b48b38-fbb7-4231-a554-6f19f8f1468a)
![image](https://github.com/user-attachments/assets/2e86328b-7842-4278-9a47-a516bc22c7d2)


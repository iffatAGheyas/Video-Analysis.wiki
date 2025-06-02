## LSTM: Long Short-Term Memory Network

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

### 🔢 Univariate Time Series

In a **univariate time series**, each time step contains a **single scalar value** — for example, temperature readings from a single sensor.

At each time step \( t \), the input to the LSTM is:
\[
x_t \in \mathbb{R}^1
\]

So each LSTM cell receives a **scalar input** at each time step.

---

### 📊 Multivariate Time Series

In a **multivariate time series**, each time step contains **multiple features** — such as readings from different sensors (e.g., temperature, humidity, wind speed).

At each time step \( t \), the input becomes a **feature vector**:
\[
x_t \in \mathbb{R}^n
\]
Where \( n \) is the number of variables.

So each LSTM cell receives a **vector of size \( n \)** at its time step.

---

### 🧱 Multi-Layer LSTM: Layer-to-Layer Connections

In a **multi-layer LSTM**, the sequence is processed one layer at a time, with each layer consisting of one LSTM cell per time step (just like the first layer).

Key points:

- The **cell at time step \( t \)** in **layer \( l+1 \)** receives input **only from the output of the cell at time step \( t \)** in **layer \( l \)**.
- There are **no connections across time** between layers — only **vertical (across layers)** and **horizontal (across time)** connections exist.
- This enables the LSTM to learn **hierarchical temporal representations**:
  - Lower layers capture short-term patterns
  - Higher layers capture longer-term or abstract dependencies

---

### 🧮 Same Number of Cells Per Layer

In LSTM architecture, **each layer must have exactly the same number of cells as there are time steps** in the input sequence.

- For a sequence of length \( T = 10 \), **every LSTM layer** will contain 10 cells — one for each time step.
- This maintains synchronized processing across layers and ensures a consistent flow of temporal information throughout the network.

---

## 🔐 LSTM Memory Cell and Gates

Each LSTM cell at time step \( t \) maintains two internal states:

- A **cell state** \( C_t \) — the long-term memory
- A **hidden state** \( h_t \) — the short-term (output) memory

To regulate how information is stored, updated, and passed through time, the LSTM cell contains **three gates**:

1. **Input Gate**  
   Controls how much of the new input should be added to the cell state.

2. **Forget Gate**  
   Determines which parts of the previous cell state should be forgotten.

3. **Output Gate**  
   Controls how much of the updated cell state should be exposed as the hidden state (i.e., the output of the cell).

These gates allow the LSTM to **selectively remember or forget** information across time steps — making it highly effective for modeling long-term dependencies in sequential data.

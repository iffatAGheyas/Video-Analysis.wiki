## LSTM: Long Short-Term Memory Network

A **Long Short-Term Memory (LSTM)** network is a type of deep neural network that extracts **temporal features** from sequential input data. LSTM networks are especially designed to capture both **short-term** and **long-term dependencies** in time-series, speech, or sequential signals.

An LSTM model typically consists of one or more **hidden layers** of LSTM units, followed by one or more **fully connected (dense) layers**. Each **hidden layer** learns temporal patterns at different levels of abstraction:

- The **first LSTM layer** takes raw input sequences (e.g., frame-wise CNN features or time-series measurements) and extracts **low-level temporal features**.
- Each **subsequent LSTM layer** receives the output (hidden states) of the previous layer and extracts **higher-level temporal patterns**, similar to how deeper layers in a CNN learn higher-level spatial features.

The output from the **final LSTM layer** — or, optionally, concatenated outputs from multiple LSTM layers — is **flattened** into a single feature vector. This vector is then passed to a **fully connected layer**, typically a shallow feedforward neural network (e.g., a Multi-Layer Perceptron or MLP), which produces the **final prediction** for classification or regression.
### LSTM Memory Cell and Gates

In an LSTM network, each hidden layer consists of a sequence of **memory cells**, one for each time step. Every LSTM cell at time step \( t \) maintains a **cell state** that stores information about the input sequence **up to time \( t \)**. This memory allows the network to learn long-range dependencies.

Each memory cell contains three gating mechanisms that regulate the flow of information into, within, and out of the cell:

1. **Input Gate** – Controls how much of the new input (current time step) should be added to the cell state.
2. **Forget Gate** – Decides what portion of the previous cell state should be forgotten.
3. **Output Gate** – Determines how much of the updated cell state should be exposed as the hidden state (output) for the current time step.

Together, these gates allow the LSTM to **selectively remember or forget** information across time steps, enabling robust modeling of temporal patterns.



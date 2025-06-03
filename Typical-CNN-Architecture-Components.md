![image](https://github.com/user-attachments/assets/d05f6016-7cf7-4f8d-827e-c3495a7bc94a)
<div align="center">
 By Dr Iffat Gheyas
</div>

![image](https://github.com/user-attachments/assets/0b3ccc5c-58e8-49ce-95a8-aa01e388cd1b)


### 2. 🔹 Convolutional Layers

Convolutional layers apply **learnable filters (kernels)** to detect local patterns such as **edges**, **textures**, or **temporal changes** in the input data.  
Each filter produces a **feature map** by performing a [convolution operation](Convolution-Operation), which slides the filter over the input and computes localized activations.

### [3. 🔹 Activation Layers](Activation-Layers)

Apply a **non-linear function** (commonly **ReLU**) to the output of the convolution to enable the model to learn complex, non-linear patterns.

### [4. 🔹 Batch Normalization (Optional but Common)](Batch-Normalization)

Normalizes the **activations across the mini-batch**, helping to:

- ✅ Accelerate training  
- ✅ Reduce internal covariate shift  
- ✅ Stabilize learning  

🧠 **Typically applied after convolution and before activation**:

![image](https://github.com/user-attachments/assets/62464309-4284-4505-8011-ee822fcfa1a7)
### [5. 🔹 Pooling (Downsampling) Layers](Pooling-Layers)

Reduce the **spatial dimensions** of feature maps while retaining important features.

🛠️ **Common types**:
- Max Pooling  
- Average Pooling

📌 **Purpose**:
- Reduce computation  
- Provide translation invariance  
- Help control overfitting

### [6. 🔹 Dropout Layers (Optional)](Dropout-Layers)

Randomly **"drops out"** a fraction of neurons during training to:

- Prevent overfitting  
- Encourage redundancy and robustness  

🧠 **Typically applied after pooling or dense layers.**

### [7. 🔹 Flatten Layer](Flatten-Layer)

Converts **multi-dimensional feature maps** into a **1D vector** to prepare input for the dense (fully connected) layers.

### [8. 🔹 Fully Connected (Dense) Layers](Fully-Connected-Layers)

These act as the **final classifier or regressor**. They take the high-level extracted features and perform the **final decision-making**.

🧮 **Final layer often uses**:
- Softmax for classification  
- Linear for regression

### [9. 🔹 Output Layer](Output-Layer)

Produces the **final result** of the model.

📦 **Output shape depends on the task**:

- **Classification**: e.g., 10 classes → shape = `(10,)`  
- **Regression**: e.g., 1 target → shape = `(1,)`

![image](https://github.com/user-attachments/assets/4b4be101-6feb-4b5b-a48b-523680a13003)

![image](https://github.com/user-attachments/assets/fdc3a2ee-d52a-49a0-b4f8-4edc1079ff0a)

![image](https://github.com/user-attachments/assets/26dbe7ef-be4a-4f30-9b58-d448873a8dea)

![image](https://github.com/user-attachments/assets/861c8e6a-94f1-4b72-ae8d-30dad3ae1d17)

![image](https://github.com/user-attachments/assets/6e7c7333-64ec-418f-b227-4b8c8030c349)

![image](https://github.com/user-attachments/assets/32e0e5f1-8684-49a3-8028-3636c2e58e0b)

![image](https://github.com/user-attachments/assets/665ea3e4-3242-4798-80f7-fd3fddd2051b)

![image](https://github.com/user-attachments/assets/f79a62e8-d4cd-416d-b305-fbd6c957702d)

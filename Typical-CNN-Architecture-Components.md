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


# Handwritten Digit Recognition System

Handwritten digits vary in style, orientation, and clarity, making recognition a challenging problem.  
In this project, I worked with the **MNIST dataset** and built models to automatically recognize digits (0–9).  
I mainly focused on **CNNs**, but also explored other architectures and data augmentation techniques.

---

## Dataset I used
- **Source**: MNIST handwritten digit dataset  
- **Size**: 70,000 grayscale images (60,000 training + 10,000 testing)  
- **Format**: 28×28 pixels, 8-bit grayscale  
- **Classes**: 10 digits (0–9), balanced distribution  

---

## What I did
- Started with simple ML concepts → realized CNNs are better for images  
- Built a **Convolutional Neural Network** for classification  
- Applied **data augmentation & regularization** to improve generalization  
- Compared with other architectures for performance differences  

---

## Example
- **Input**: 28×28 grayscale image of a handwritten digit  
- **Output** (sample):  
```json
{
  "predicted_digit": 7,
  "confidence": 0.982
}

```

---

## Conclusion
- **CNN** achieved the **highest recognition accuracy** on MNIST  
- Other models performed decently, but CNNs are more reliable for image data  

---

## Future Improvements
- Expand dataset with more diverse samples  
- Use advanced augmentation (rotation, distortion, noise injection)  
- Try hybrid and domain-specific architectures  
- Benchmark on harder datasets like **EMNIST** or real-world digit images  
- Optimize computational efficiency for deployment  

---

## What I learned
- CNNs are the best choice for image classification tasks like digit recognition  
- Data augmentation helps avoid overfitting and improves robustness  
- Even a simple dataset like MNIST teaches a lot about preprocessing and architecture choices  
- Exploring beyond CNNs shows how architectures trade off between speed and accuracy  


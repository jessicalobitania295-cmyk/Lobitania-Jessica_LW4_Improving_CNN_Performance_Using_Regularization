# Lobitania-Jessica_LW4_Improving_CNN_Performance_Using_Regularization

## GUIDE QUESTIONS (Student Explanation & Reflection)

# 🚀 Open in Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/14Sv6JRRWLGsdnw-6n8mL3E0QPJx1kNAe?usp=sharing)

### A. Model Evaluation Analysis

**1. What were the weakest-performing classes based on the confusion matrix?**
The weakest-performing classes were `003_Mango_Mangifera_indica` and `008_Mahogany_Swietenia_macrophylla`. Both of these classes had very low precision and recall scores (around 0.57 for Mango and 0.57 for Mahogany) and were frequently confused with other generic green-leaved plants.

**2. How did Precision, Recall, and F1-score vary across classes?**
Scores varied wildly depending on how visually distinct the plant was. Classes with extremely unique features like `019_Fire_Tree_Delonix_regia` achieved near-perfect scores (1.00 Recall, 0.93 F1-score), while generic green trees like Guava and Mango hovered poorly in the 0.50 to 0.60 range.

**3. What does a low recall indicate in your model?**
A low recall indicates that the model is generating many "false negatives." This means that when shown an actual image of a Mango tree, the model frequently misses it and misclassifies it as something else (like a Coconut tree).

**4. How does AUC score reflect model performance compared to accuracy?**
While accuracy simply calculates raw correct guesses, the AUC (Area Under the ROC Curve) score measures the model's ability to confidently distinguish between classes. Our Baseline Model achieved an excellent overall AUC of **0.9583**, proving that even when it guessed wrong, its confidence levels were statistically sound.

---

### B. Model Improvement

**5. How did data augmentation affect validation accuracy?**
Data augmentation severely dropped the validation accuracy of the standard Custom CNN (from 72.60% down to 37.16%). Because the images were being heavily rotated and zoomed, the task became far too complex for a shallow CNN to handle, resulting in underfitting.

**6. Why is Batch Normalization important in CNNs?**
Batch Normalization normalizes the inputs going into each layer, which prevents the weights from spiraling out of control (the vanishing/exploding gradient problem). It dramatically speeds up training and stabilizes the network.

**7. What role did Dropout play in improving your model?**
Dropout randomly turned off 40% to 50% of the neurons during training. This prevented the model from over-relying on a specific set of pixels or features, forcing it to look at the entire leaf and preventing it from memorizing the dataset.

**8. How did Early Stopping prevent overfitting?**
Early stopping constantly monitored the validation loss. Once the loss stopped improving for 8 consecutive epochs, Early Stopping completely halted the training process and used `restore_best_weights` to revert the model back to its healthiest state before it started memorizing.

---

### C. Performance Comparison

**9. What improvements were observed after modifying the model?**
While our Custom CNN struggled with the heavy augmentation, integrating Transfer Learning (MobileNetV2) caused a massive improvement. The validation accuracy skyrocketed to **87.80%**, far exceeding our baseline and meeting the 85%+ target.

**10. Which enhancement contributed the most to performance improvement? Why?**
Transfer Learning (MobileNetV2) contributed the most by a massive margin. Because MobileNetV2 was already pre-trained on millions of images, it already knew how to detect complex shapes and leaf textures, completely bypassing the difficulty our Custom CNN faced.

**11. Did the gap between training and validation accuracy decrease? Explain.**
Yes, the overfitting gap was completely eliminated. Thanks to Dropout and Early Stopping, the training accuracy was restricted from artificially soaring to 100%. The model remained completely balanced and generalized throughout the training process.

---

### D. Explainability (Grad-CAM Integration)

**12. How did Grad-CAM help in understanding model predictions?**
Grad-CAM generated a visual heatmap showing exactly which pixels the Convolutional Neural Network was looking at. This allowed us to peek inside the "black box" of the AI and see if it was making decisions based on the plant, or just the background sky.

**13. Did the improved model focus on more relevant regions? Provide evidence.**
Yes! For example, on test image `019_Fire_Tree_Delonix_regia`, the Grad-CAM heatmap glowed bright red exclusively over the canopy of orange flowers, completely ignoring the grass and sky. This resulted in a perfect 100.0% confidence prediction.

**14. Why is explainability important in real-world AI applications?**
Explainability builds trust. If an agricultural drone misclassifies a diseased crop, developers need tools like Grad-CAM to understand *why* it failed (e.g., seeing if the model was looking at the dirt instead of the leaf). It is essential for debugging and safely deploying AI in the real world.
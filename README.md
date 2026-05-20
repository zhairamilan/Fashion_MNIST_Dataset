# Fashion_MNIST_Dataset
Laboratory Work 1 | Image Classification
---
# Google Colab Link: https://colab.research.google.com/drive/1LDj8zQV93VTckr3VV5Bi14Z7iVx9cNBQ#scrollTo=iyBmgMMmcZG2
# Google Drive Link: https://drive.google.com/drive/folders/12pgOShZzPeq0rHbwKwQHVl1PoUpDyRti?usp=drive_link
# Github Repo Link:  https://github.com/zhairamilan/Fashion_MNIST_Dataset  


## ML Framework: TensorFlow (Keras API)
Execution Environment: Google Colab

# Google Colab Link: https://colab.research.google.com/drive/13id_0JJwvlVC54Z6P_DAbSVUStVknDhj?usp=sharing

## Questions
1. What is the Fashion MNIST dataset? - A set of data sets, MNIST means Modified National Institute of Standards and Technology. MNIST is a massive collection of handwriteen digits (0 through 9) - but with pictures of clothing instead of digts.
2. Why do we normalize image pixel values before training? - We normalize image pixel because it makes the training faster, stable, and the AI smarter by focusing on patterns rather than raw brightness.
3. List the layers used in the neural network and their functions: - Flatten Layer (to converts multi-dimensional data into a vector), Dense Layer (connects every input neuron to every output neuron), Output Layer (produces the final prediction).
4. What does an epoch mean in model training? - In machine learning, an epoch is one full learning round where the model looks at every training example once. Eans that, epoch is one complete pass through all the training data during the learning.  
5. Compare the predicted label and actual label for the first test image. - Looking at the first image, the model predicted it as 'Ankle boot', and the correct label for this image is also 'Ankle boot', so the prediction matches the actual label.
6. What could be done to improve the model’s accuracy? - The model's accuracy could be improved by using a convolutional neural network, training for more epochs, adding regularization liko dropout, or applying data augmentation to help it learn better from the images.

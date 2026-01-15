Daniel George  
[dzgeorge@usc.edu](mailto:dzgeorge@usc.edu)

Abstract  
The chihuahua vs. muffin classification task is a common computer vision task that aims to classify similar looking images of blueberry muffins and chihuahuas. Utilizing a pre-trained EfficientNet model I achieved an accuracy & f1-score of 99% on the test set. 

Dataset  
The dataset consists of two folders (train & test) of pre-labeled images of either chihuahuas or muffins. The train test split is 80-20 and then the train dataset is split once again 80-20 to create a validation set.

Model Development and Training  
For this classification model I selected the EfficientNet-B3 as the base architecture to be used in transfer learning. This is because the classification task at hand is very detailed oriented, which means that the base model needs to be something that is capable of classifying high-resolution images. During the transfer learning process, I froze the model features to prevent “forgetting” the useful features and replaced the classifier head to use a Sequential block with a dropout layer of p=0.3 and a Linear layer. As for the specific hyperparameters I chose…

- Input Size: 224x224  
  - This was the best balance between computation speed and retaining resolution.  
- Batch Size: 40  
- Learning Rate: 0.001  
  - Standard for Adam optimizer.  
- Optimizer: Adam  
- Augmentation: Flips & Rotations  
  - Data augmentation improves the robustness of the model.

Model Results  
Test set results:   precision    recall  f1-score   support  accuracy  
macro avg       0.99      0.99      0.99      1184     0.99

Overall, having good f1-score and accuracy shows that the model is performing quite well, and the confusion matrix and predictions support this.

Discussion

1. How well does your dataset, model architecture, training procedures, and chosen metrics fit the task at hand?

Since the task of classifying the chihuahuas is quite specific, the dataset fits the task perfectly, and since the classification task is so detail oriented, the chosen method of transfer learning with an EfficientNet base model is a perfect choice. By transfer learning, we get all of the benefits of the pretrained model, which has already learned how to classify curves and edges, and we get to further train it to classify the chihuahuas. 

2. Can your efforts be extended to wider implications, or contribute to social good? Are there any limitations in your methods that should be considered before doing so?

While the specific task at hand may not have significant social good, image classification tasks and especially detail oriented ones can be used for things such as medical imagery or geographic classification task that could benefit society. The only potential limitation I foresee with transfer learning is that you must freeze the parameters so that the model does not “forget” its prior training by removing features learned prior. 

3. If you were to continue this project, what would be your next steps?

I think expanding the model to be able to further classify similar images such as maybe sand patterns that might look like chihuahuas would be a good next step. Such methods would not only increase the difficulty of the classification and subsequently the robustness of the model, but it could offer some genuine social good possibilities if there was something of use that could be classified. 
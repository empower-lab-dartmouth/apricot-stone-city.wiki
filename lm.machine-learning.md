owners: @dylanedwardmoore
# [learning mission] Machine learning

# Definitions:
## Machine learning
A statistical based approach to finding patterns in real world data and using these patterns to make predictions about the future/
## Supervised learning (bonus)
A set of machine learning problems and approaches where training data can be considered as a key-value labeled pair, that is: where every training example has a provided “correct” answer.
## Classification
A subset of supervised learning problems where the labels, aka  “correct answers,” are a discrete set, that is. (for example: either “apples,” “oranges,”  or “pears”).
## Binary classification 
A subset of classification where the solution space has size 2: i.e. either true or false, or 1 or 0. 
## Training data and test data (+ why we separate these)
Training and test data are two sets of real world examples that demonstrate a pattern of behavior that we want to learn. We split them into “training” and “test” sets, with no overlap, because we need the training data to learn desirable model behavior and through testing (on a different partition of examples) we’re able to understand how well our model generalizes.
## How to improve a model
## Add more training data / what is overfitting?
This is a way to avoid overfitting, where we’re too closely tailoring our results to the examples we’ve seen. That is, our model doesn’t generalize well because we’ve optimized too much for the data we have, (put another way: our model is too confident that the real world data will match our training examples, but this is not true). To solve this, we just need to expose our learning algorithm to more examples. 
## Biased data sample (bonus)
Unrepresentative data samples can result in unexpected and undesirable performance on real world data when a machine learning model is pushed into production. This answers the question: are machine learning algorithms ‘fair’ or ‘ethical”? Answer: the algorithm itself may be, but the results of the system are only as good as the data is representative of the true problem space.
## Evaluating a binary classifier 
### Confusion matrix
A 2 by 2 grid for evaluating a classification model where actuarial outcomes are mapped against predicted outcomes, given us a picture of how well the model does: in terms of true positives, false positives, true negatives, and false negatives
### Precision 
TP / (FP + TP) : A measure of how well our model does at getting guessing true when the right answer is true
### Recall 
TP / (TP + FP): A measure of how well our model does at not missing true outcomes. 
### F1 (bonus)
(2 * precision * recall) / (precision + recall): A way to combine the results of precision and recall in a someone intuitive single number, which is useful since we can then have one data point that we can use to capture the entire performance of our model.

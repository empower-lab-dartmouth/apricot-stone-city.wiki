owners: @SevakDavtyan, @NaneYeng
# Morgana explains why they use it and what is gradient
> "If we don't have a simple formula for our function, then it becomes hard or impossible to solve f(x) = 0. If our function has a hundred or a million variables, then manipulating symbols isn't feasible. That's when an approximate solution is valuable, and gradient descent can give us these estimates no matter how elaborate our function is."- Morgana continues to explain.
> "This is how the algorithm works. Imagine you have huge amount of data in linear regression. 

<img width="488" alt="Screen Shot 2022-07-06 at 3 22 28 PM" src="https://user-images.githubusercontent.com/44678642/177539298-194dfcd0-2739-485d-980f-e32e123b78a9.png">

> In order to minimize the loss of the data, meaning how far each of the dots are from the best-fit-line, Gradient Descent algorithm works on calculating it and minimizing the "error" distance.

<img width="292" alt="Screen Shot 2022-07-06 at 3 22 53 PM" src="https://user-images.githubusercontent.com/44678642/177539269-d4eddd1c-a596-4ef7-a16d-35081e7cecf7.png">


"Ok, but how is that connected with gradient?"- one of the members of the secret society asks.
* [I know it, let's ignore his question.](#Skip-the-question)
* ["I am confused too, can you tell more about it?"](#Morgana-answers-the-question)

## Skip-the-question
Morgana's explanations are quite interesting. She passes to the next slide, where Gradient Descent is used to calculate the local minimum value of a function, each time taking step to make the distance between lowest point and the taken point smaller.
"How big the steps are gradient descent takes into the direction of the local minimum are determined by the learning rate, which figures out how fast or slow we will move towards the optimal weights.
For gradient descent to reach the local minimum we must set the learning rate to an appropriate value, which is neither too low nor too high. This is important because if the steps it takes are too big, it may not reach the local minimum because it bounces back and forth between the convex function of gradient descent (see left image below). If we set the learning rate to a very small value, gradient descent will eventually reach the local minimum but that may take a while (see the right image). "
<img width="415" alt="GD" src="https://user-images.githubusercontent.com/44678642/177636729-7cfad6a5-fd87-4dc4-86ca-21baf5349131.png">

Norman starts to feel overwhelmed with huge load of information. Morgana's assistent notices it and decides to help Norman understand the concept in more fun way.
* ["Let's go to my favorite room. It will help you get better understanding of Gradient descent" -Lily, Morgana's assistent says.](https://github.com/empower-lab-dartmouth/apricot-stone-city/wiki/cs.Norman-learns-about-Gradient-Descent.Norman-uses-VR-to-understand)

## Morgana-answers-the-question
> "A gradient simply measures the change in all weights with regard to the change in error. You can also think of a gradient as the slope of a function. The higher the gradient, the steeper the slope and the faster a model can learn. But if the slope is zero, the model stops learning. In mathematical terms, a gradient is a partial derivative with respect to its inputs."
<img width="385" alt="Screenshot 2022-07-06 231040" src="https://user-images.githubusercontent.com/44678642/177634601-eb9fc2e3-fde4-49bb-8561-9bded74140b5.png">

* ["Great!I think I got it"](#Skip-the-question)

_Credits for information: KhanAcademy_

_Credits for information: Builtin_
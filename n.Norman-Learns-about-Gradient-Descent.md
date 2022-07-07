owners: @SevakDavtyan, @NaneYeng

# Norman learns about gradient descent

![](https://miro.medium.com/max/1838/1*fWc_cUNDEn4LpS6aissyXA.jpeg)

[THE NEIGHBORHOOD GRAPH DIAGRAM](https://app.diagrams.net/#G1CUVsQTsbZyAs-moYOYIU_bM9QRhN_3pF) - Gradient Descent

## Summary
This is a convo our explorers see. It introduces Norman, our narrator. Through the eyes of Norman , who wants to understand AI concepts better (specifically Gradient descent) . This neighborhood ends with Norman gaining a better understanding of Gradient Descent and completing a Quiz which determines his level of knowledge.

## Linked convo scripts
> * [Norman's first interaction with Gradient Descent](https://github.com/empower-lab-dartmouth/apricot-stone-city/wiki/cs.Norman-learns-about-Gradient-Descent.Norman-sees-blackboard-graph)
> > * [Norman uses computers](https://github.com/empower-lab-dartmouth/apricot-stone-city/wiki/cs.Norman-learns-about-Gradient-Descent.Norman-uses-computers)
> > > * [Norman goes to sleep](https://github.com/empower-lab-dartmouth/apricot-stone-city/wiki/cs.Norman-learns-about-Gradient-Descent.Norman-goes-to-sleep)
> > * [Norman uses textbooks](https://github.com/empower-lab-dartmouth/apricot-stone-city/wiki/cs.Norman-learns-about-Gradient-Descent.Norman-uses-textbooks)
> > > * [Norman goes to sleep](https://github.com/empower-lab-dartmouth/apricot-stone-city/wiki/cs.Norman-learns-about-Gradient-Descent.Norman-goes-to-sleep)
> > * [Norman goes to Morgana's class](https://github.com/empower-lab-dartmouth/apricot-stone-city/wiki/cs.Norman-learns-about-Gradient-Descent.Morgana-explains-min-value-of-parabola)
> > > * [Morgana continues to explain](https://github.com/empower-lab-dartmouth/apricot-stone-city/wiki/cs.Norman-learns-about-Gradient-Descent.Morgana-explains-why-they-use-it-and-what-is-gradient)
> > > > * [Norman uses VR to understand](https://github.com/empower-lab-dartmouth/apricot-stone-city/wiki/cs.Norman-learns-about-Gradient-Descent.Norman-uses-VR-to-understand)

## [Test questions]

## what-is-gradient-descent
> Vacho looks at Norman with a soft smile, "Let's start with something simple... Gradient Descent is an optimization algorithm used for..."
- Certain Changes in algorithm
- minimizing the cost function in various machine learning algorithms (correct answer)
- maximizing the cost function in various machine learning algorithms
- remaining same the cost function in various machine learning algorithms
## define-cost-function
> "Great! What about cost function? How will you define it?"
- [free response](#Answer-cost-function)
### Answer-cost-function
A Cost Function is something we want to minimize. For example, our cost function might be the sum of squared errors over the training set.

## give-an-example-of-cost-function
> Vacho's smile gets wider, "Why don't you try and come up with an example of a cost function on your own. Write one that makes sense to you:"
- [Free response]

## how-does-the-GD-work
> "You seem quite smart. Let's chat more about Gradient descent! Can you describe what is the idea behind the Gradient Descent?"
- [Free response](#Answer-GD)

### Answer-GD
The main idea behind the gradient descent is to take steps in the negative direction of the gradient. This will lead to the steepest descent and eventually it will lead to the minimum point.

## learning-weights
> Vacho takes Norman to whiteboard and shows him a picture of a graph. "So, based on what you've learned, what do weight values start with?"
- the best estimate
- random values (correct answer)
- zeros 
- values between one and one hundred

## learning-rate
> "How about the rate of choosing weight values...Which is better small or large learning rate?"
- [free response](#Answer-learning-rate)

### Answer-learning-rate
The way we change update the value of the bias and weights is through a variable called the learning rate. We have to be wise on the learning rate because choosing:
* A small leaning rate may lead to the model to take some time to learn
* A large learning rate will make the model converge as our pointer will shoot and we’ll not be able to get to minima.
<img width="481" alt="Screen Shot 2022-07-07 at 12 52 47 PM" src="https://user-images.githubusercontent.com/44678642/177733411-9fc29cb4-dc63-4d83-9de8-0b971bb0acdc.png">


_Credits for information: Builtin_

_Credits for questions: [MCQ Village](https://www.mlstack.cafe/)_
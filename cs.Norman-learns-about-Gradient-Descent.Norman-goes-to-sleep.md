owners: @SevakDavtyan, @NaneYeng

# Norman goes to sleep

He could't resist the sleepiness and goes to sleep. Not so much time later a strange flying character appears in front of him
![](https://dnm.nflximg.net/api/v6/BvVbc2Wxr2w6QuoANoSpJKEIWjQ/AAAAQfFVg5vw9g1wjJ2u41YaoISa1OmSXkWwJrAF4zrpdsIl-jxZ-S6DitvudKFktZXOc_qPWODw5hdJAEqGK0FNFrLKYomRnQ53_H1lPjf7fqZ5ch4W2yq1jJ_lx2gTQA-FVysb_X3f2SzzEQrjQVoWs_LHWbw.jpg?r=92e)

> Hi my name is Vacho, your imaginary friend. Im only awaken when you don't feel studying but you really need to 
So tell me what is it that bothers you?

* [Gradient Descent :( ](#Gradient-descent)
* [nothing, bruh](#nothing)

## Gradient-descent

rigghhht, So no worries im an expert in machine learning and optimization. I'll help you understand everything 

* [Oh thankss, lets get to it](#getting-started)
* [Im not sure](#getting-started)

## nothing 

Lol, do you think i don't know XD im in your head dummy i know everything you think about , i was just being polite....

* [alright tell me](#getting-started)

## getting-started

Alright, look

![](https://cdn.vox-cdn.com/thumbor/w576EcbrcBLG7ULK7iaUDoTINNo=/0x0:1920x960/fit-in/1200x600/cdn.vox-cdn.com/uploads/chorus_asset/file/23577221/ROB_9986_R.jpg)

Gradient Descent is an optimization algorithm for finding a local minimum of a differentiable function. Gradient descent is simply used in machine learning to find the values of a function's parameters (coefficients) that minimize a cost function as far as possible.

are you onboard???

* [absolutely](#onboard)
* [sure](#onboard)


## Onboard
So what is a Gradient
> "A gradient measures how much the output of a function changes if you change the inputs a little bit." — Lex Fridman (MIT)

A gradient simply measures the change in all weights with regard to the change in error. You can also think of a gradient as the slope of a function. The higher the gradient, the steeper the slope and the faster a model can learn. But if the slope is zero, the model stops learning. In mathematical terms, a gradient is a partial derivative with respect to its inputs.

* [got it](#continue)


## continue 

Imagine a blindfolded man who wants to climb to the top of a hill with the fewest steps along the way as possible. He might start climbing the hill by taking really big steps in the steepest direction, which he can do as long as he is not close to the top. As he comes closer to the top, however, his steps will get smaller and smaller to avoid overshooting it. This process can be described mathematically using the gradient.

Imagine the image below illustrates our hill from a top-down view and the red arrows are the steps of our climber. Think of a gradient in this context as a vector that contains the direction of the steepest step the blindfolded man can take and also how long that step should be.
![](https://builtin.com/sites/www.builtin.com/files/styles/ckeditor_optimize/public/inline-images/national/gradient-descent-range.png)

* [Ok, got it now how does Gradient descent work](#how-does-it-work)

## how-does-it-work

Instead of climbing up a hill, think of gradient descent as hiking down to the bottom of a valley. This is a better analogy because it is a minimization algorithm that minimizes a given function.

The equation below describes what gradient descent does: b is the next position of our climber, while a represents his current position. The minus sign refers to the minimization part of gradient descent. The gamma in the middle is a waiting factor and the gradient term ( Δf(a) ) is simply the direction of the steepest descent.

![](https://builtin.com/sites/www.builtin.com/files/styles/ckeditor_optimize/public/inline-images/national/gradient-descent-equation.png)

So this formula basically tells us the next position we need to go, which is the direction of the steepest descent. Let's look at another example to really drive the concept home. 

Imagine you have a machine learning problem and want to train your algorithm with gradient descent to minimize your cost-function J(w, b) and reach its local minimum by tweaking its parameters (w and b). The image below shows the horizontal axes represent the parameters (w and b), while the cost function J(w, b) is represented on the vertical axes. Gradient descent is a convex function.

![](https://builtin.com/sites/www.builtin.com/files/styles/ckeditor_optimize/public/inline-images/national/gradient-descent-convex-function.png)

We know we want to find the values of w and b that correspond to the minimum of the cost function (marked with the red arrow). To start finding the right values we initialize w and b with some random numbers. Gradient descent then starts at that point (somewhere around the top of our illustration), and it takes one step after another in the steepest downside direction (i.e., from the top to the bottom of the illustration) until it reaches the point where the [cost function](https://builtin.com/data-science/regression-machine-learning) is as small as possible.

> Vacho comes out of nowhere, "I think for this night it was enough information. If you can answer my questions I will let you sleep the rest of the night!"

# [Test questions]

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


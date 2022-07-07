вowners: @ghorqurigandz

dev-owner: @armmel

# [neighborhood] Norman hails a cab from the airport
![taxi](https://images.emojiterra.com/google/noto-emoji/v2.034/512px/1f695.png)
## [Neighborhood graph](https://app.diagrams.net/#G1CUVsQTsbZyAs-moYOYIU_bM9QRhN_3pF)
## Summary:
In this convo, Karol and Merlin are studying neural networks using a car as an example.

### Start game time: day 0 plane arrives
### End game time: day 0 night

# Merlin takes Norman on a training mission to learn about Neural networks
## Auto repair shop 
![](https://cloudfront-us-east-1.images.arcpublishing.com/pmn/IURXORF5SBE6LDX2ZZ4XW4UKPY.jpg)
They see an auto repair shop while driving, Merlin says, great,
we can stop here and use this as an example.
* [How can you use car for NN example?](#NN-example)

## NN-example
![](https://miro.medium.com/max/1400/1*rYnAXDQbci7oUXZXFVw-Gg.png)
Suppose you want to program a self-driving car to activate the brakes, accelerator,and to steer left or right at the appropriate times. You have a number of sensors:
1.  **front proximity radarrear**
2.  **proximity radarleft**
3.  **proximity radarright**
4.  **proximity radar,**
5.  **and a speedometer.**
If you knew what you were doing, you would wire the front proximity sensor to the breaks so that when something was really close in front of the car then the brakes would be activated hard.
Likewise you would wire the left proximity radar and right proximity radar to the steering wheel such that the steering wheel was turned away from things that threaten the car from the side.
* [So easy, where's the catch?](#Catch)

## Catch
![](https://miro.medium.com/max/1000/1*zPiik9vlW_G7GU9bTjxhJQ.jpeg)
Let's say you don't know how a machine works.How would you connect the sensors?
* [I will use transistors, integrated circuits or logic gates.](#Transistors)
* [I have no idea](#Connect-all-sensors-to-all-outputs)
* [I can connect all sensors to all outputs.](#Yes)

# Transistors
What if you don't have them?
All you have are wires of varying degrees of conductivity.
Some wires are superconductors and electricity flows without much resistance at all.
Some wires barely conduct electricity at all.
* [What can we do?](#Connect-all-sensors-to-all-outputs)

# Yes
You are right.
* [Now listen](#Connect-all-sensors-to-all-outputs)

# Connect-all-sensors-to-all-outputs
One thing you could do is you could connect all sensors to all outputs. 
Pick wires with different conductivity randomly as you wire everything together. Like this.
![](https://miro.medium.com/max/1400/1*NeaKds-t6QI9xUVelGrUyQ.png)
Now try it out. Does you car crash? Probably. It probably crashes a lot. 
In fact, the behavior of the car as the sensors activate will be quite random.
* [What if it doesn't work?](#Work)

# Work
![](https://miro.medium.com/max/1400/1*DSJs5FpMqDusgBglhXGJZw.png)
Swap out some wires for different ones with different conductivity. Try it again. Maybe this time it crashes a little bit less.
 If it crashes less, we are on the right track. Maybe it crashes a little bit more.
If you do this long enough, you will eventually find a configuration that doesn’t crash at all.
Maybe something like the following will work, where the darker edges are higher-conductivity wires and the lighter lines are higher-resistance.
* [Hmm, interesting. And how does this relate to NN?](#NN)

# NN
![](https://internetofbusiness.com/wp-content/uploads/2018/02/MIT-neural-network.png)
Training is what we call the process of figuring out what types of wires to use for each connection between nodes.
Without going into details, we run some sample inputs — different driving scenarios —
into the network and then check to see if the car did the right thing.
* [What if it's wrong?](#Wrong)

# Wrong
![](https://miro.medium.com/max/1400/1*Cp1Us3-uJlrUyn5p8WwyTA.png)
We measure how wrong each of the actuators were. If an actuator was activated mostly right we try wires connected to it
with slightly different conductivity. If an actuator was activated very wrong we try wires with very different conductivity. 
Try the network on a lot of scenarios, tweaking the network after each time.

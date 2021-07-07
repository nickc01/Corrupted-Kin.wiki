# Wave System
![Wave System](https://user-images.githubusercontent.com/12601671/124826952-0e3ee700-df3b-11eb-9981-3f66d65b792f.PNG)

This page will go over how the Wave System from the Corrupted Kin mod works, and the individual components that make it up. If you want to see all the relevant code that makes it up, look here: [Wave System Code Folder](https://github.com/nickc01/Corrupted-Kin/tree/master/Assets/MOD%20FILES/Scripts/Wave%20System)

## How it's generated (Math Warning)

The basic idea for how the wave is created is that it's comprised of a series of points, referred to as Wave Points. In the example below, we have a set of 25 points, with each point connected with a line. The left-most point is at (-6,0) and the right-most point is at (6,0):

![Line of Points](https://user-images.githubusercontent.com/12601671/124829647-79d68380-df3e-11eb-932f-d7d771e7e085.PNG)

So far doesn't look very interesting, but what we can do is control the height of each of the points. This can be done using a function, such as the function **"f(x) = abs(x)"**. For the first point, which has an x of -6, passing -6 into this function will result in 6. Thus, the y value (the height) of the first point will be 6. For the second point, which has an x of -5.5, this function will produce a y value of 5.5. If this is done for all of the points, we get something like this:

![Abs function to points](https://user-images.githubusercontent.com/12601671/124830506-9921e080-df3f-11eb-9e37-f7ec557f9818.PNG)

So in essence, applying a function over a series of points allows us to create some interesting shapes. What if instead of using "**f(x) = abs(x)**", we try "**f(x) = sin(x)**" instead? The shape we get is this:

![Sin to Points](https://user-images.githubusercontent.com/12601671/124830806-0897d000-df40-11eb-8f59-9c31031d3412.PNG)

Looks alot like a wave doesn't it? But there's one more piece to this puzzle, and that is to make it move. Doing this is pretty simple, we just add another variable to the function: "**f(x) = sin(x + t)**".

What's special about "t" here is that it changes over time. It increases by 1 every second. Now if we look at the wave, this happens:

![Wave Motion](https://user-images.githubusercontent.com/12601671/124831930-86101000-df41-11eb-8f0f-5febf5e67bb4.gif)

Nice! We can even have multiple functions by adding them together, creating even wilder effects. Here's the example "**f(x) = sin(x) + abs(x/10)**"

![Wacky Wave Motion](https://user-images.githubusercontent.com/12601671/124832619-85c44480-df42-11eb-837a-fb976ee43aeb.gif)

All of this is essentially how the waves are created, where instead of functions, they are referred to as **Generators**.

## Generators


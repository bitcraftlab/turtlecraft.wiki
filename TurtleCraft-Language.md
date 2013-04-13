
# TurtleCraft Language #

The TurtleCraft language is really just Javascript spiced up with a couple of turtle commands.  
If you already know how to program in Javascript check out the [[Command Reference]].

## Intro to Turtle Programming #

Programming Languages, can roughly be separated into imperative and declarative programming languages.
In declarative programming you specify a problem, and then leave it to the computer to figure out
how to solve it. In imperative programming you are in total control.

TurtleCraft is an imperative language:  
The little turtles will always do *exactly* what you tell them to do.  
If you want the turtles to stitch a curled line, you must talk turtlish,
that is:  
you must be able to break everything down to simple commands that 
the turtles can understand.

**Beware:**  
Turtles are not only extremly cute, they are also extremely simple minded.

### Turtle Commands ###

There are two kinds of turtle commands: *relative* and *absolute* turtle commands.  
If you want a cheat sheet of all turtle commands,
please check out the [[Command Reference]].


#### Simple Turtle Commands ####

These commands tell the turtle to change its position or orientation,
based on where it is located and where it is looking right now.

Examples:

	right(1/4);  // Rotate 90° to the right
	forward(10); // Walk 10 units forward
	left(1/4);   // Rotate 90° degrees to the left
	forward(10); // Walk 10 units forward

To make your life easier, you can use shortcuts for each of those functions:

	r(1/4); f(10); l(1/4); f(10);


#### Absolute Turtle Commands ####

These commands tell the turtle to directly walk to a certain position on the plane,
or change its orientation towards a certain direction.
They are especially useful in the beginning of your program, when you want
to control the exact starting position of your turtle.

Examples:

	goto(100, 100);   // Walk to position 100, 100
	turn(1/4);		  // Look in upwards direction


#### Turtle Tool Commands ####

Traditionally each turtle is equipped with a pen that has a color.
The turtle only leaves a trace if the pen is down.

	penUp();
	forward(10);
	penDown();
	forward(10);

You can also change the color of the current pen using the color command:

	color("#ff0000");
	color("red");
	color("rgb(255,0,0)");

All three commands yield the same result:  
The turtle picks up a red pen.

### Comments

The most important part of any programming language are *comments*.  
While turtles will totally ignore all of your comments, those are very helpful,
if human beings are trying to understand what you are trying to achieve.

You should use comments excessively, even if you are the only person who
is ever gonna read them, because one day you may stumble upon an old piece of code,
and have huge problems deciphering it.

In Javascript there's two kinds of comments.  
Single line comments look like this:

	// I am a single line comment

You can also designate a whole paragraph as comment like this:

	/*  
	I'm a comment
	that is spanning
	several lines 
	*/

### Using Parameters ###

A parameter or a variable is really just a placeholder.  
So if you want to use a certain value in your code over and over,
variables are your friends.

Assigning variables works like this:

    var d = 10;
    var alpha = 1/4;

Once you have assigned the variables, you can simply refer to them by name.

    r(alpha);
    f(d);
    l(alpha);
    f(d);

To be on the secure side you should always prefix a variable declaration
with the ``var`` keyword, unless you really know what you are doing.
The good thing about variables is that they allow you to define values that are used
repeatedly in a single place of your code.

So if you want to change the angle or stitch width at a later time,
you only need to change the variable assignment and you are set!
This approach is also known as the **DRY** principle.
It means **Don't repeat Yourself** and it was invented by programmers,
who a really very lazy ;)


### Grouping Commands ###

You can group several commands into a single command using *functions*.  
Here is a simple example of a *function definition*:

	function mystitch() {
	    r(alpha);
	    f(d);
	    l(alpha);
	    f(d);
	}

Now any time you want to perform this sequence of commands, all you need to
do is call the ``xstitch`` function like this:

	mystitch();
	mystitch();
	mystitch();

### Commands with Parameters ###

But, what if you want to create stitches of variable size?  
Of course you could simply reassign variables before you call the ``xstitch`` function:

	var d = 10; 
	var alpha = 1/4;

	mystitch();
	d = 20; 
	mystitch();
	d = 40;
	mystitch();

But there is a more elegant way to achieve this.  
Javascript Functions can take one more parameters, very much like
mathematical functions:
	
	function mystitch(d, alpha) {
	    r(alpha);
	    f(d);
	    l(alpha);
	    f(d);
	}

	mystitch(10, 1/4);
	mystitch(20, 1/4);
	mystitch(30, 1/4);


### Functions ###


Javascript comes prepacked with a whole lot of built-in functions.  
The ones we you are probably going to use most, are the ones which can be
accessed by using ``Math`` prefix.

	var d = Math.sqrt(2);

Note that in future versions of TurtleCraft Sandbox, those functions
can be accessed directly.

	var d = sqrt(2);

We already learned how to use functions to group commands, but if
you want your functions to behave like real mathematical functions,
they must return a value.

This is how you do it:

	function square(x) {
		return x*x;
	}

Once you defined your function, you can use it like this:

	var d = square(10);


### Repeating Commands ###

Now, If you want to repeat something over and over, like we did above
you would simply use a *loop*
The standard way to do this in javascript is the ``for`` loop.  
It's written like this:

	for(var i = 0; i < 10; i++) {
		// do something here ...
	}

The for loop definition is basically made up of three parts.  
A *declaration*:

	var i = 0;

A *condition*:
   
	i < 10 

And an *increment*:

	i++

The computer keeps repeating what is between the brackets, as long as the loop condition is satisfied.
The increment `i++` is a nifty way of telling javascript to add 1 to i.



### Putting it all together ###

Now lets create a simple program that combines everything we have learned.  
We want the turtle to create 50 stitches.
The stitch size should slowly increase in size and then decrease again.


	// parameters
	var alpha = 1/8;       // let's use a 45° angle
	var stitches = 50;     // let's use 50 stitches

	// function to scale a stitch
	function scale(x, xmax) {
		return Math.sin(x / xmax * Math.PI) * 10;
	}
	
	// parametric command to create  stitch
	function mystitch(d, alpha) {
	    r(alpha);
	    f(d);
	    l(alpha);
	    f(d);
	}

	// create 50 stitches in a row
	for(var i = 0; i < stitches; i++) {
		var d = scale(i, stitches);  // compute the stitch scale
		mystitch(d, alpha);          // stitch it!
	}


### That's it! ###

If you have worked your way through this tutorial, 
you have mastered the basics of programming. 
Now check out the examples to learn more!











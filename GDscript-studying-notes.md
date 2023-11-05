**functions **always with () - these are **instructions**

show() - makes something visible like a character or an item
hide() - hides it

rotate(0.0) - rotate something in radiants 0.0 , it is called **arguments**

move_local_x() - move char to left or right
move_local_y() - move up or down

move_forward(pixels) - move forward
turn_right(degrees) - turn clockwise
turn_left(degrees) - turn counter clockwise
![image](https://github.com/GenrikhPronin/GDscript-study/assets/118107904/72d7986b-4ea0-49cd-b9fc-6e9060ae665e)

In functions we have an instructions. Every line is an instruction. So we can create a lot of functions. 
AND FUNCTIONS INSIDE FUNCTIONS!
![image](https://github.com/GenrikhPronin/GDscript-study/assets/118107904/c62c07b5-2ac4-4a26-8983-aa5f292a75fe)


How to write functions
func functionname():
    All instructions with TAB

We can input parameter into func, which can reuse then
func name(parameter_name):
Also we can create multiple parameters(use space for readibility)
func name(parameter_1, parameter_2, ...):

Using 2 parameters looks like this
![image](https://github.com/GenrikhPronin/GDscript-study/assets/118107904/151e9826-3af5-452a-a2b8-ff25daee5910)

To access x and y we use dot (".") like position.x = 250 or position.y = 200 and we use "=" to assign numbers or the right to the variables on the left

We need to define a variable. by writing for example:  var health = 100  (health and Health are different)

How to show anything(function):
print 

print means to send information to display

Shortning the script
![image](https://github.com/GenrikhPronin/GDscript-study/assets/118107904/33ba3751-20f3-40cc-9be8-d796158f6c65)

we can add or minus the variables

Function to process something
_process

delta represents the time difference. its the time passed since previous frame
delta makes consistent experience for everyone

multiplying by delta makes time dependent instead of frame dependent

![image](https://github.com/GenrikhPronin/GDscript-study/assets/118107904/658a481d-6191-438b-991e-23bab3cfebdc)

IF WE DEFINE VARIABLES OUTSIDE OF THE FUNCTIONS - we can later use them inside all functions

EXAMPLE of variables set

![image](https://github.com/GenrikhPronin/GDscript-study/assets/118107904/032d6fc6-534f-4a8b-b9f7-66b8e9673c9d)

CONDITIONS!!!

we set rules using "**if**"

for eample. if we heal, and hp goes over 100, we use
 if health >100
 health = 100

so we reset health to 100

**pass** is a filler code to not get an error

**!** means NOT equal

After if we can add **else** to run any condition that isnt met
![image](https://github.com/GenrikhPronin/GDscript-study/assets/118107904/8db4fdec-3b8d-4f88-b06d-88afa31caf6f)

**if** should be put before the initial damage. like this
![image](https://github.com/GenrikhPronin/GDscript-study/assets/118107904/90ee6e00-8cd9-49d2-bbbb-62d554175062)


VECTORS

Vector2 is main vector in godot and have two arguments x and y





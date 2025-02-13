This week and next we continue revising our knowledge of Python by taking a look at functions and conditionals such as if and else.

You should remember that functions execute a block of code, for example:

`def draw_a_circle()`

[Chapter 4 ](https://replit.com/@L3python2023/Chapter-4-Functions)has a series of exercises to help you revise functions. 


    1. Write a void (non-fruitful) function to draw a square. Use it in a program to draw the image shown below. Assume each side is 20 units. (Hint: notice that the turtle has already moved away from the ending point of the last square when the program ends.) 

![Five Squares](https://learnpythontherightway.com/chapter/Chapter-4/04-04-five_squares.png)

Five Squares

    2. Write a program to draw this. Assume the innermost square is 20 units per side, and each successive square is 20 units bigger, per side, than the one inside it.


![Nested Squares](https://learnpythontherightway.com/chapter/Chapter-4/04-05-nested_squares.png)

Nested Squares


    3. Write a void function draw_poly(t, n, sz) which makes a turtle draw a regular polygon. When called with draw_poly(tess, 8, 50), it will draw a shape like this:


![Regular polygon](https://learnpythontherightway.com/chapter/Chapter-4/04-06-regularpolygon.png)

Regular polygon

    4. Draw this pretty pattern.


![Regular Polygon](https://learnpythontherightway.com/chapter/Chapter-4/04-07-pretty-pattern.png)

Regular Polygon

    5. The two spirals in this picture differ only by the turn angle. Draw both.


![Spirals](https://learnpythontherightway.com/chapter/Chapter-4/04-08-tess_spirals.png)

Spirals

    6. Write a void function draw_equitriangle(t, sz) which calls draw_poly from the previous question to have its turtle draw a equilateral triangle.

    7. Write a fruitful function sum_to(n) that returns the sum of all integer numbers up to and including n. So sum_to(10) would be 1+2+3…+10 which would return the value 55.

    8. Write a function area_of_circle(r) which returns the area of a circle of radius r.

    9. Write a void function to draw a star, where the length of each side is 100 units. (Hint: You should turn the turtle by 144 degrees at each point.)


![Star](https://learnpythontherightway.com/chapter/Chapter-4/04-09-star.png)

Star

    10. Extend your program above. Draw five stars, but between each, pick up the pen, move forward by 350 units, turn right by 144, put the pen down, and draw the next star. You’ll get something like this:

![Five Stars](https://learnpythontherightway.com/chapter/Chapter-4/04-10-five_stars.png)

Five Stars

What would it look like if you didn’t pick up the pen?

Conditionals - if and else's should also be very familiar to you.

[Chapter 5 ](https://replit.com/@L3python2023/Chapter-5-Conditionals#main.py)has a series of exercises to help you revise these essential parts of programming.

[Chapter 6 ](https://replit.com/@L3python2023/Chapter-6-Fruitful-functions#main.py)continues the work on functions by including return values and unit testing.
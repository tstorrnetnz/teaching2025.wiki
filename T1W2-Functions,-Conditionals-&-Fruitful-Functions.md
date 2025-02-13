This week and next we continue revising our knowledge of Python by taking a look at functions and conditionals such as if and else.

You should remember that functions execute a block of code, for example:

`def draw_a_circle()`

Chapter 4 has a series of exercises to help you revise functions.

## Chapter 4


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

<h2> Chapter 5 Exercises</h2>
<ol type="1">
<li><p>Assume the days of the week are numbered <code>0,1,2,3,4,5,6</code> from Sunday to Saturday. Write a function which is given the day number, and it returns the day name (a string).</p></li>
<li><p>You go on a wonderful holiday (perhaps to jail, if you don’t like
 happy exercises) leaving on day number 3 (a Wednesday). You return home
 after 137 sleeps. Write a general version of the program which asks for
 the starting day number, and the length of your stay, and it will tell 
you the name of day of the week you will return on.</p></li>
<li><p>Give the logical opposites of these conditions</p>
<pre class=" language-python" tabindex="0"><code class=" language-python">a <span class="token operator">&gt;</span> b
a <span class="token operator">&gt;=</span> b
a <span class="token operator">&gt;=</span> <span class="token number">18</span>  <span class="token keyword">and</span>  day <span class="token operator">==</span> <span class="token number">3</span>
a <span class="token operator">&gt;=</span> <span class="token number">18</span>  <span class="token keyword">and</span>  day <span class="token operator">!=</span> <span class="token number">3</span></code></pre></li>
<li><p>What do these expressions evaluate to?</p>
<pre class=" language-python" tabindex="0"><code class=" language-python"><span class="token number">3</span> <span class="token operator">==</span> <span class="token number">3</span>
<span class="token number">3</span> <span class="token operator">!=</span> <span class="token number">3</span>
<span class="token number">3</span> <span class="token operator">&gt;=</span> <span class="token number">4</span>
<span class="token keyword">not</span> <span class="token punctuation">(</span><span class="token number">3</span> <span class="token operator">&lt;</span> <span class="token number">4</span><span class="token punctuation">)</span></code></pre></li>
<li><p>Complete this truth table:</p>

p | q | r | (not (p and q)) or r
--- | --- | --- | ---
F | F | F | ?
F | F | T | ?
F | T | F | ?
F | T | T | ?
T | F | F | ?
T | F | T | ?
T | T | F | ?
T | T | T | ?
</li>

<li><p>Write a function which is given an exam mark, and it returns a string — the grade for that mark — according to this scheme:</p>


| Mark | Grade |
| --- | --- |
| >= 75 | First |
[70-75) | Upper Second
[60-70) | Second
[50-60) | Third
[45-50) | F1 Supp
[40-45) | F2
< 40 | F3


<p></p>
<p>The square and round brackets denote closed and open intervals. A 
closed interval includes the number, and open interval excludes it. So <code>39.99999</code> gets grade <code>F3</code>, but <code>40</code> gets grade <code>F2</code>. Assume</p>
<pre class=" language-python" tabindex="0"><code class=" language-python">xs <span class="token operator">=</span> <span class="token punctuation">[</span><span class="token number">83</span><span class="token punctuation">,</span> <span class="token number">75</span><span class="token punctuation">,</span> <span class="token number">74.9</span><span class="token punctuation">,</span> <span class="token number">70</span><span class="token punctuation">,</span> <span class="token number">69.9</span><span class="token punctuation">,</span> <span class="token number">65</span><span class="token punctuation">,</span> <span class="token number">60</span><span class="token punctuation">,</span> <span class="token number">59.9</span><span class="token punctuation">,</span> <span class="token number">55</span><span class="token punctuation">,</span> <span class="token number">50</span><span class="token punctuation">,</span>
                    <span class="token number">49.9</span><span class="token punctuation">,</span> <span class="token number">45</span><span class="token punctuation">,</span> <span class="token number">44.9</span><span class="token punctuation">,</span> <span class="token number">40</span><span class="token punctuation">,</span> <span class="token number">39.9</span><span class="token punctuation">,</span> <span class="token number">2</span><span class="token punctuation">,</span> <span class="token number">0</span><span class="token punctuation">]</span></code></pre>
<p>Test your function by printing the mark and the grade for all the elements in this list.</p></li>
<li><p>Modify the turtle bar chart program so that the pen is up for the small gaps between each bar.</p></li>
<li><p>Modify the turtle bar chart program so that the bar for any value
 of 200 or more is filled with red, values between [100 and 200) are 
filled with yellow, and bars representing values less than 100 are 
filled with green.</p></li>
<li><p>In the turtle bar chart program, what do you expect to happen if 
one or more of the data values in the list is negative? Try it out. 
Change the program so that when it prints the text value for the 
negative bars, it puts the text below the bottom of the bar.</p></li>
<li><p>Write a function <code>find_hypot</code> which, given the length of two sides of a right-angled triangle, returns the length of the hypotenuse. (<em>Hint: <code>x ** 0.5</code> will return the square root.</em>)</p></li>
<li><p>Write a function <code>is_rightangled</code> which, given the 
length of three sides of a triangle, will determine whether the triangle
 is right-angled. Assume that the third argument to the function is 
always the longest side. It will return <code>True</code> if the triangle is right-angled, or <code>False</code> otherwise.</p>
<p><em>Hint: Floating point arithmetic is not always exactly accurate, 
so it is not safe to test floating point numbers for equality. If a good
 programmer wants to know whether <code>x</code> is equal or close enough to <code>y</code>, they would probably code it up as:</em></p>
<pre class=" language-python" tabindex="0"><code class=" language-python"><span class="token keyword">if</span>  <span class="token builtin">abs</span><span class="token punctuation">(</span>x<span class="token operator">-</span>y<span class="token punctuation">)</span> <span class="token operator">&lt;</span> <span class="token number">0.000001</span><span class="token punctuation">:</span>    <span class="token comment"># If x is approximately equal to y</span>
    <span class="token punctuation">.</span><span class="token punctuation">.</span><span class="token punctuation">.</span></code></pre></li>
<li><p>Extend the above program so that the sides can be given to the function in any order.</p></li>
<li><p>If you’re intrigued by why floating point arithmetic is sometimes
 inaccurate, on a piece of paper, divide 10 by 3 and write down the 
decimal result. You’ll find it does not terminate, so you’ll need an 
infinitely long sheet of paper. The representation of numbers in 
computer memory or on your calculator has similar problems: memory is 
finite, and some digits may have to be discarded. So small inaccuracies 
creep in. Try this script:</p>
<pre class=" language-python" tabindex="0"><code class=" language-python"><span class="token keyword">import</span> math
a <span class="token operator">=</span> math<span class="token punctuation">.</span>sqrt<span class="token punctuation">(</span><span class="token number">2.0</span><span class="token punctuation">)</span>
<span class="token keyword">print</span><span class="token punctuation">(</span>a<span class="token punctuation">,</span> a<span class="token operator">*</span>a<span class="token punctuation">)</span>
<span class="token keyword">print</span><span class="token punctuation">(</span>a<span class="token operator">*</span>a <span class="token operator">==</span> <span class="token number">2.0</span><span class="token punctuation">)</span></code></pre></li>
</ol>
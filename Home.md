Welcome to the calculator- wiki!
# **App - Scientific Calculator**

# Team Structure and Roles

*  Haozhuo&emsp;Zhang&emsp;u6632727 - *Team Leader, Major Coding, Orgniser*
*  Youshang&ensp;Wang&emsp; u6646184 - *Test Writer, Bug Detector, Meeting-note taker*
*  Pengbo&emsp;&ensp;Wei&emsp;&emsp; u6547246 - *Help Page Code, Morale builder, Graphics rendering, Tricky Code Thinker&Writer*
*  Yu&emsp;&emsp;&emsp;&emsp;Zhang&emsp;u6609592 - *Choreman, UI editer, Tester*

# App Overview

After all of these developments, our calculator is not perfect in our perspective. 

However, it indeed can be regarded as qualified to perform many functionalities.
The process and ideas about our development is in the Design page. So here, I am just going to show some of the functionalities with screen shots, while listing others in words.

**Major Functionalities:**
1. Scientific keyboard support: Including (trigonometric functions, log, exponential, pi and etc.)
![1_a](uploads/6b578f7f2fd30baf35d89afe5a801cfa/1_a.png)


2. Parsing & execution equation with brackets: Apparently, we only have one type of bracket, which is enough for all sorts of calculation.
![2_a](uploads/2c7bc05b8eded282fdc5c384b66064f6/2_a.png)


3. Equation editing: After a calculation by pressing the “Res” button, the original expression will not be deleted, instead, we will have a separate textview to show the result, which makes the former expression still be editable. If with the same expression, and press the “Res” again, the result will then become the expression.
![3_a](uploads/52d0cd15c1d9d50fdfa15472eda33489/3_a.png)

![3_b](uploads/49cf2b58952989d19c51933d2398ff74/3_b.png)

![3_c](uploads/e4d7405b63f7ad12ac150b1527c23c56/3_c.png)


4. Defining function: By using the menu on the top-right corner in the landscape vision, users can create self-defined functions.
![4_a](uploads/3d680d261d90935894af0f1486804184/4_a.png)

![4_b](uploads/8ac2e6422771ebc8e3c02cd5a633b585/4_b.png)

![4_c](uploads/daf2a8c5b9b54782768545e6b603a99b/4_c.png)


5. Saving and loading functions: Defined function will still be available after shutting down the app or even the operating system.
![5_a](uploads/77ade697371027ec19e3fcb7efda4d3f/5_a.png)

![5_b](uploads/2757489a80c4efbe4adf7b1a2cb90389/5_b.png)

![5_c](uploads/c5dcd4ea87e94ba0fb11812b45cb8735/5_c.png)

![5_d](uploads/c71b3defbf82deabb09d680163fb52e0/5_d.png)

![5_e](uploads/a24f64e4eeb6034691b77490eb20a36d/5_e.png)


6. Function plots: By the format of “y=…” or “z=…”in the landscape vision, the calculator will automatically graph the function with a graph that is zoomable. 
![6_a](uploads/0221dd3360eca693ae59768cfc82807c/6_a.png)

![6_b](uploads/61337dda3ffeefb795932c0198c45a3f/6_b.png)


**Additional Features:**
1. If your expression is wrong or the result is way too big, there will be a “Mathematical Error” shown on the screen.

3. Turn your phone to landscape, it should automatically transform to the advanced mode.

4. You can write expression in format “3(5-2)” to represent “3x(5-2)”, our parser will be able to handle it, but this is not recommended. 

5. You can move the current focusing by using the arrows on the provided key board.

6. There will be a small triangle pointing at the current focusing.

7. We have a user notification page to show some important things to user.

8. Many more to discover…


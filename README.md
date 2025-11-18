# MEAN_AND_VARIANCE
# Simulation of Mean and Variance Using Scilab

## Aim
To write a program for **mean**, **variance**, and **cross-correlation** in Scilab and verify the output.
 
---

## Equipment Needed
- Computer with i3 Processor  
- Scilab Software

---

## Algorithm
1. **Define the Function:** Specify the function you want to simulate.  
2. **Generate Sample Points:** Decide on the range and the number of sample points. Generate these sample points within the desired range.  
3. **Evaluate the Function:** Compute the function values at each of these sample points.  
4. **Compute Mean, Variance, and Cross-Correlation:** Use Scilab's functions to calculate the mean and variance of the computed function values.  
5. **Display Results:** Output the computed mean, variance, and cross-correlation.

---

## Procedure
1. Refer to the algorithm and write code for the experiment.  
2. Open **Scilab** on your system.  
3. Type your code in a new editor.  
4. Save the file.  
5. Execute the code.  
6. If any errors occur, correct the code and execute again.  
7. Verify the generated results.

---

## Program

```scilab

clc;
clear;

deff('y=f(x)', 'y = 2*x'); 

a = 0;
b = 1;

deff('y=g(x)', 'y = x*f(x)');
EX = intg(a, b, g);
deff('y=h(x)', 'y = x^2*f(x)');
EX2 = intg(a, b, h);
VarX = EX2 - EX^2;

disp(EX, "Mean of X =");
disp(VarX, "Variance of X =");


x_seq = input("Type in the reference sequence (X) = "); 
y_seq = input("Type in the second sequence (Y) = "); 

n1 = max(size(y_seq)) - 1;
n2 = max(size(x_seq)) - 1;

r = corr(x_seq, y_seq, n1);

plot2d3('gnn', r);

```
# OUTPUT
---
<img width="811" height="474" alt="image" src="https://github.com/user-attachments/assets/13bc0917-2c7f-4874-bf56-a455cd0d0251" />


<img width="762" height="727" alt="image" src="https://github.com/user-attachments/assets/d17e6cb2-a473-499d-841b-08cc38b2b47a" />
---

## MANUAL CALCULATION:

![WhatsApp Image 2025-11-18 at 21 01 14_27d195bf](https://github.com/user-attachments/assets/d2da2a3e-5bb2-4904-bc17-56b41b67ccb0)

![WhatsApp Image 2025-11-18 at 21 01 13_33c7854f](https://github.com/user-attachments/assets/084feb8c-6f79-4fa9-ba3f-d0e6c1b453aa)

---

## RESULT:

Thus the mean , variance and cross correlation are executed in Scilab and output is verified.
---

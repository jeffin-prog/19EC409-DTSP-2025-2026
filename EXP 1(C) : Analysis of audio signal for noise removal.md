# EXP 1(C) : Analysis of audio signal for noise removal

# AIM: 

# To analyse an audio signal and remove noise

# APPARATUS REQUIRED:  
PC installed with SCILAB. 

# PROGRAM: 


// DISCRETE FOURIER TRANSFORM 
clc;
clear;
x = [1 1 1 1];
h = [1 2 3 4];
m = length(x);
n = length(h);
a=0:1:m-1;
b=0:1:n-1;
subplot(3,1,1);
plot2d3(a,x);
xlabel('Time');
ylabel('Amplitude');
title('Graphical Representation of Input Signal X');
subplot(3,1,2);
plot2d3(b,h);
xlabel('Time');
ylabel('Amplitude');
title('Graphical Representation of Impulse Signal h');
for i = 1: n+m-1
conv_sum = 0;
for j = 1:i
if (((i-j+1) <= n)&(j <=m))
conv_sum = conv_sum + x(j)*h(i-j+1);
end;
y(i) = conv_sum;
end;
end;
disp(y,'Convolution Sum using Direct Formula Method = ')
subplot(3,1,3);
plot2d3(y)
title('Graphical Representation of output Signal y');

# OUTPUT
<img width="322" height="615" alt="image" src="https://github.com/user-attachments/assets/16505179-dde7-4520-8a2e-3226d0948898" />
<img width="327" height="596" alt="image" src="https://github.com/user-attachments/assets/8d26d204-3a9f-43c6-bbe4-243b7de9162d" />
<img width="346" height="377" alt="image" src="https://github.com/user-attachments/assets/370bfd1d-7180-44b6-bd24-aa3f7e4eff04" />


# RESULT: 
Thus, the linear convolution of the two given sequences were performed and its result was verified.


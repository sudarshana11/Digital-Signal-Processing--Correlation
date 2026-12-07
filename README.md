# Digital-Signal-Processing--Correlation
## AIM:
To generate discrete auto correlation and cross correlation of signals using MATLAB.
## APPARATUS REQUIRED:
MATLAB R2012.
## ALGORITHM:
Step 1: Open matlab. Write the program.

Step 2: Read the input sequence 1 and input sequence 2 sequence.

Step 3: Perform auto correlation and cross correlation for both the sequences. 

Step 4: Plot the output sequence with x-label and y-label with suitable title.

Step 5: Terminate the program.


## PROGRAM: 
```
clc; % clear screen
clear all; % clear screen
close all; % close all figure windows

% INPUT SIGNAL-1
a=input('enter the starting x(n)');
x=input('Enter the x(n) sequence');
n=a:1:length(x)+a-1;

figure(1)
stem(n,x)
xlabel('Time')
ylabel('Amplitude')
title('Input Signal-1')

% INPUT SIGNAL 2
b=input('enter the starting y(n)');

y=input('Enter the y(n) sequence');
m=input('enter the ending y(n)');
n1=b:1:length(y)+b-1;

figure(2)
stem(n1,y)
xlabel('Time')
ylabel('Amplitude')
title('Input signal-2')

% DISCRETE AUTO CORRELATED SIGNAL
out1=xcorr(x,x)
n2=a-m:1:length(out1)+a-m-1;

figure(3)
stem(n2,out1)
xlabel('Time')
ylabel('Amplitude')
title('Discrete auto correlated waveform')

% DISCRETE CROSS CORRELATED SIGNAL
% DISCRETE CROSS CORRELATED SIGNAL
Out2=conv(x,fliplr(y));

n3=a-m:1:a-m+length(Out2)-1;

figure(4)
stem(n3,Out2)
xlabel('Time')
ylabel('Amplitude')
title('Discrete cross correlated waveform')
```
## OUTPUT:
<img width="1600" height="775" alt="image" src="https://github.com/user-attachments/assets/b9dfebdf-e7b7-4774-9ae1-d6f69ead2df8" />

<img width="1600" height="793" alt="image" src="https://github.com/user-attachments/assets/ce971620-aba4-461a-a9f5-c3001de42708" />

<img width="1600" height="844" alt="image" src="https://github.com/user-attachments/assets/d6eb41eb-b18d-4cd0-b7e2-9a07741ed266" />

<img width="1600" height="831" alt="image" src="https://github.com/user-attachments/assets/1f318d37-b861-4225-b5f7-ac79d63e1bee" />

## RESULT:
<img width="1599" height="588" alt="image" src="https://github.com/user-attachments/assets/7258589a-1311-41ff-ae33-c616b8083c79" />

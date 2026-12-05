# EXP 5 : SPEECH RECOGNITION USING SCILAB

## AIM: 

To perform and verify speech recognition using SCILAB. 

## APPARATUS REQUIRED: 
PC installed with SCILAB. 

## PROGRAM : 

//  SPEECH RECOGNITION USING SCILAB
clc;
clear;
close;

// --------------------------------
// SPEECH RECOGNITION USING SCILAB
// --------------------------------

// STEP 1: Read speech signals

[y1,fs1] = wavread("yes.wav");
[y2,fs2] = wavread("no.wav");
[xt,fs3] = wavread("test.wav");

// STEP 2: Convert stereo into mono

if size(y1,2)>1 then
    y1 = y1(:,1);
end

if size(y2,2)>1 then
    y2 = y2(:,1);
end

if size(xt,2)>1 then
    xt = xt(:,1);
end

// STEP 3: Check sampling frequency

if fs1<>fs2 | fs1<>fs3 then
    error("Sampling frequencies must be equal");
end

// STEP 4: Feature extraction settings

F = 10;

// Initialize feature arrays

f1 = zeros(1,2*F);
f2 = zeros(1,2*F);
ft = zeros(1,2*F);

// --------------------------------
// STEP 5: YES SIGNAL FEATURES
// --------------------------------

for k = 1:F

    a = floor((k-1)*length(y1)/F)+1;
    b = floor(k*length(y1)/F);

    s = y1(a:b);

    // Energy calculation
    f1(k) = sqrt(mean(s.^2));

    // Zero crossing rate
    z = 0;

    for i = 2:length(s)
        if s(i)*s(i-1)<0 then
            z = z+1;
        end
    end

    f1(F+k) = z/length(s);

end

// --------------------------------
// STEP 6: NO SIGNAL FEATURES
// --------------------------------

for k = 1:F

    a = floor((k-1)*length(y2)/F)+1;
    b = floor(k*length(y2)/F);

    s = y2(a:b);

    // Energy calculation
    f2(k) = sqrt(mean(s.^2));

    // Zero crossing rate
    z = 0;

    for i = 2:length(s)
        if s(i)*s(i-1)<0 then
            z = z+1;
        end
    end

    f2(F+k) = z/length(s);

end

// --------------------------------
// STEP 7: TEST SIGNAL FEATURES
// --------------------------------

for k = 1:F

    a = floor((k-1)*length(xt)/F)+1;
    b = floor(k*length(xt)/F);

    s = xt(a:b);

    // Energy calculation
    ft(k) = sqrt(mean(s.^2));

    // Zero crossing rate
    z = 0;

    for i = 2:length(s)
        if s(i)*s(i-1)<0 then
            z = z+1;
        end
    end

    ft(F+k) = z/length(s);

end

// --------------------------------
// STEP 8: NORMALIZATION
// --------------------------------

f1(1:F) = f1(1:F)/(max(f1(1:F))+%eps);
f2(1:F) = f2(1:F)/(max(f2(1:F))+%eps);
ft(1:F) = ft(1:F)/(max(ft(1:F))+%eps);

// --------------------------------
// STEP 9: EUCLIDEAN DISTANCE
// --------------------------------

d1 = 0;
d2 = 0;

for i = 1:2*F

    d1 = d1+(ft(i)-f1(i))^2;
    d2 = d2+(ft(i)-f2(i))^2;

end

d1 = sqrt(d1);
d2 = sqrt(d2);

// --------------------------------
// STEP 10: SPEECH CLASSIFICATION
// --------------------------------

disp("--------------------------------");
disp("SPEECH RECOGNITION SYSTEM");
disp("--------------------------------");

disp("Distance from YES:");
disp(d1);

disp("Distance from NO:");
disp(d2);

if d1<d2 then

    disp("Recognized Word: YES");

else

    disp("Recognized Word: NO");

end

// --------------------------------
// STEP 11: PLOT SPEECH SIGNALS
// --------------------------------

n1 = 0:length(y1)-1;
n2 = 0:length(y2)-1;
nt = 0:length(xt)-1;

scf(1);

subplot(3,1,1);
plot(n1,y1);
xlabel("Samples");
ylabel("Amplitude");
title("YES Speech Signal");

subplot(3,1,2);
plot(n2,y2);
xlabel("Samples");
ylabel("Amplitude");
title("NO Speech Signal");

subplot(3,1,3);
plot(nt,xt);
xlabel("Samples");
ylabel("Amplitude");
title("Test Speech Signal");

// --------------------------------
// STEP 12: DISPLAY FEATURES
// --------------------------------

disp("YES Features:");
disp(f1);

disp("NO Features:");
disp(f2);

disp("TEST Features:");
disp(ft);

disp("--------------------------------");
disp("SIMULATION COMPLETED");
disp("--------------------------------");

## OUTPUT: 
<img width="720" height="402" alt="image" src="https://github.com/user-attachments/assets/a224ea37-a198-4b9a-841b-ae732754febb" />



## RESULT: 
Thus the speech recognition using SCILAB was performed and verified.

# EXP4BDesign-of-FIR-Filters-using-Hamming-window-DESIGN-OF-FIR-DIGITAL-FILTERS-USING-HAMMING-WINDOW
# EXP 4B: DESIGN OF FIR DIGITAL FILTERS USING HAMMING WINDOW

## AIM

To design and analyze FIR digital filters using the Hamming Window method in Scilab and obtain the frequency responses of Low Pass, High Pass, Band Pass and Band Stop filters.

## SOFTWARE REQUIRED

- Scilab 6.1.1
- Computer or Laptop

## THEORY

A Finite Impulse Response (FIR) filter is a digital filter whose impulse response has a finite duration.

The Hamming Window is a windowing technique used to design FIR digital filters. It reduces spectral leakage and provides better side-lobe attenuation than the Rectangular Window.

The Hamming Window is mathematically represented as:

\[
w(n)=0.54-0.46\cos\left(\frac{2\pi n}{N-1}\right)
\]

Where:

- \(w(n)\) = Hamming Window function
- \(N\) = Window length
- \(n\) = Sample index

The FIR filter impulse response is:

\[
h(n)=h_d(n)\times w(n)
\]

Where:

- \(h(n)\) = Actual impulse response
- \(h_d(n)\) = Ideal impulse response
- \(w(n)\) = Hamming Window

## TYPES OF FIR FILTERS

1. **Low Pass Filter (LPF):** Allows low-frequency signals and attenuates high-frequency signals.
2. **High Pass Filter (HPF):** Allows high-frequency signals and attenuates low-frequency signals.
3. **Band Pass Filter (BPF):** Allows signals within a specified frequency range.
4. **Band Stop Filter (BSF):** Rejects signals within a specified frequency range.

## DESIGN SPECIFICATIONS

| Parameter | Value |
|---|---|
| Filter type | FIR |
| Window type | Hamming |
| Filter order parameter (N) | 21 |
| Sampling frequency | 1000 Hz |
| LPF cut-off frequency | 100 Hz |
| HPF cut-off frequency | 100 Hz |
| BPF lower cut-off | 100 Hz |
| BPF upper cut-off | 300 Hz |
| BSF lower cut-off | 100 Hz |
| BSF upper cut-off | 300 Hz |

## PROGRAM 1: LOW PASS FIR FILTER (LPF)

```scilab
clc;
clear;
close;

// FIR LOW PASS FILTER USING HAMMING WINDOW

N = 21;
Fs = 1000;
Fc = 100;

Wn = Fc/(Fs/2);

h = wfir("lp",N,Wn,"hm",[0 0]);

disp("LPF Filter Coefficients:");
disp(h);

[H,f] = frmag(h,512);

Hdb = 20*log10(abs(H)+%eps);

plot(f*Fs/2,Hdb);
xlabel("Frequency (Hz)");
ylabel("Magnitude (dB)");
title("FIR Low Pass Filter - Hamming Window");
xgrid();
```

## PROGRAM 2: HIGH PASS FIR FILTER (HPF)

```scilab
clc;
clear;
close;

// FIR HIGH PASS FILTER USING HAMMING WINDOW

N = 21;
Fs = 1000;
Fc = 100;

Wn = Fc/(Fs/2);

h = wfir("hp",N,Wn,"hm",[0 0]);

disp("HPF Filter Coefficients:");
disp(h);

[H,f] = frmag(h,512);

Hdb = 20*log10(abs(H)+%eps);

plot(f*Fs/2,Hdb);
xlabel("Frequency (Hz)");
ylabel("Magnitude (dB)");
title("FIR High Pass Filter - Hamming Window");
xgrid();
```

## PROGRAM 3: BAND PASS FIR FILTER (BPF)

```scilab
clc;
clear;
close;

// FIR BAND PASS FILTER USING HAMMING WINDOW

N = 21;
Fs = 1000;
Fc1 = 100;
Fc2 = 300;

Wn = [Fc1/(Fs/2) Fc2/(Fs/2)];

h = wfir("bp",N,Wn,"hm",[0 0]);

disp("BPF Filter Coefficients:");
disp(h);

[H,f] = frmag(h,512);

Hdb = 20*log10(abs(H)+%eps);

plot(f*Fs/2,Hdb);
xlabel("Frequency (Hz)");
ylabel("Magnitude (dB)");
title("FIR Band Pass Filter - Hamming Window");
xgrid();
```

## PROGRAM 4: BAND STOP FIR FILTER (BSF)

```scilab
clc;
clear;
close;

// FIR BAND STOP FILTER USING HAMMING WINDOW

N = 21;
Fs = 1000;
Fc1 = 100;
Fc2 = 300;

Wn = [Fc1/(Fs/2) Fc2/(Fs/2)];

h = wfir("sb",N,Wn,"hm",[0 0]);

disp("BSF Filter Coefficients:");
disp(h);

[H,f] = frmag(h,512);

Hdb = 20*log10(abs(H)+%eps);

plot(f*Fs/2,Hdb);
xlabel("Frequency (Hz)");
ylabel("Magnitude (dB)");
title("FIR Band Stop Filter - Hamming Window");
xgrid();
```

## EXPECTED OUTPUTS

| Filter | Expected frequency response |
|---|---|
| LPF | Passes frequencies below 100 Hz |
<img width="1535" height="815" alt="image" src="https://github.com/user-attachments/assets/7fad4112-2aa6-4e3d-91c4-c5ef2f045cc3" />

| HPF | Passes frequencies above 100 Hz |
<img width="1530" height="807" alt="image" src="https://github.com/user-attachments/assets/41d98574-df60-40a9-b303-5cdaeb624db1" />

| BPF | Passes frequencies between 100 Hz and 300 Hz |
<img width="1535" height="811" alt="image" src="https://github.com/user-attachments/assets/b82d33fe-fb45-4f12-ad5f-14a9a68b75c8" />

| BSF | Rejects frequencies between 100 Hz and 300 Hz |
<img width="1535" height="816" alt="image" src="https://github.com/user-attachments/assets/cb18133f-3b71-46f2-a904-bdac91b74b92" />


The Scilab output displays the filter coefficients and the magnitude response in decibels.

## ADVANTAGES

- Reduces spectral leakage.
- Provides better side-lobe attenuation than the Rectangular Window.
- Produces a smooth frequency response.
- Linear phase response can be achieved using symmetric coefficients.
- Easy to implement in digital signal processing applications.

## DISADVANTAGES

- Wider transition band than some other window functions.
- Requires more filter coefficients for sharper frequency separation.
- Does not provide a perfectly sharp cut-off frequency.

## RESULT

Thus, FIR digital Low Pass, High Pass, Band Pass and Band Stop filters were designed using the Hamming Window method in Scilab, and their frequency responses were obtained successfully.




**NOTE:** Run each `.sce` program separately in Scilab 6.1.1 to generate the corresponding filter coefficients and frequency response graph.

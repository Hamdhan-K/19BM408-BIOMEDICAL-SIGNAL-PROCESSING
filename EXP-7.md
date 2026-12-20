# RECTANGULAR WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Rectangular Window and analyze its magnitude and phase response using MATLAB.
# Theory :
Rectangular Window
The Rectangular window is defined as:
        w(n)=1≤n≤N
Characteristics:
Narrowest main lobe

Highest side lobes

High ripple (Gibbs phenomenon)

Sharp transition width

It simply truncates the ideal impulse response.

Design Equations
Ideal Low Pass Impulse Response:

h_d (n)=(sin⁡ω_c (n-α))/(π(n-α))

Where:

α=N/2

Actual filter:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Choose filter order N
2.	Choose cutoff frequency ωc
3.	Generate ideal impulse response
4.	Generate rectangular window
5.	Multiply both
6.	Plot frequency response

# MATLAB CODE :
<img width="1080" height="1920" alt="image" src="https://github.com/user-attachments/assets/98e5e7bc-3029-408a-99dd-6c0a054f16bf" />
<img width="1080" height="1920" alt="image" src="https://github.com/user-attachments/assets/6d8a4c3b-dcb0-42b5-9836-e74d7f9312c6" />

# OUTPUT GRAPH :
<img width="1080" height="1920" alt="image" src="https://github.com/user-attachments/assets/84c1ca0f-c0b1-4f55-abe4-07a42c377874" />

# RESULT :
The FIR filter was designed using Rectangular window.

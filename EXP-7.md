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
<img width="1080" height="1920" alt="WhatsApp Image 2026-12-20 at 10 27 38 PM" src="https://github.com/user-attachments/assets/2fff489f-5fca-4b97-a7b2-79276334aa7b" />
<img width="1080" height="1920" alt="WhatsApp Image 2026-12-20 at 10 27 43 PM" src="https://github.com/user-attachments/assets/04382fb1-c66a-40d7-b491-434e06991488" />

# OUTPUT GRAPH :
<img width="1080" height="1920" alt="WhatsApp Image 2026-12-20 at 10 27 51 PM" src="https://github.com/user-attachments/assets/9f622513-3105-4ffd-a32c-4f93024bd056" />

# RESULT :
The FIR filter was designed using Rectangular window.

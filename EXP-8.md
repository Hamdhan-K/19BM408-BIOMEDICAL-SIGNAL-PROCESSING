# HAMMING WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Hamming Window and study its frequency characteristics.
# THEORY:

Hamming window is defined as:

w(n)=0.54-0.46cos⁡(2πn/N)

Characteristics:
Reduced side lobes

Better stopband attenuation (~41 dB)

Slightly wider main lobe than rectangular

Reduced ripple

Design Equation:

h(n)=h_d (n)⋅w(n)

Where hd(n) is ideal impulse response.

# ALGORITHM:
1.	Choose N and ωc
2.	Compute ideal impulse response
3.	Generate Hamming window
4.	Multiply and obtain h(n)
5.	Plot magnitude & phase

# MATLAB CODE :
<img width="1080" height="1920" alt="WhatsApp Image 2026-12-20 at 10 29 05 PM" src="https://github.com/user-attachments/assets/5e3b8125-2b60-4806-a516-d6feaa280327" />
<img width="1080" height="1920" alt="WhatsApp Image 2026-12-20 at 10 29 11 PM" src="https://github.com/user-attachments/assets/a3f779a2-15a7-4635-b509-083d0c30966f" />

# OUTPUT GRAPH :
<img width="1080" height="1920" alt="WhatsApp Image 2026-12-20 at 10 29 19 PM" src="https://github.com/user-attachments/assets/1b27a6bc-7fee-41c0-9579-c6665273ef4c" />

# RESULT :
The FIR filter was designed using Hamming window .


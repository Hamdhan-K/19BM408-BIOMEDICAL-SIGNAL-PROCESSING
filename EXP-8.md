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
<img width="1080" height="1920" alt="image" src="https://github.com/user-attachments/assets/7c536011-a789-4136-911d-0a2cb03ee12f" />

<img width="1080" height="1920" alt="image" src="https://github.com/user-attachments/assets/7d49cd68-0202-42e3-ad8e-9e4c29914a7e" />

# OUTPUT GRAPH :
<img width="1080" height="1920" alt="image" src="https://github.com/user-attachments/assets/2ff66687-2234-47b4-a652-e1ec01af13b9" />


# RESULT :
The FIR filter was designed using Hamming window .


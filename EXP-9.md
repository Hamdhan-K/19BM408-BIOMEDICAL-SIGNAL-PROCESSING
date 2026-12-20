# HANNING WINDOW BASED FIR FILTER DESIGN

# AIM:

To design a Low Pass FIR filter using Hanning (Hann) Window and analyze its response.
# THEORY :

Hanning window is defined as:

w(n)=0.5-0.5cos⁡(2πn/N)

Characteristics:

1)Smooth tapering at ends

2)Reduced spectral leakage

3)Moderate stopband attenuation (~31 dB)

4)Wider main lobe than Hamming

Design Equation:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Select N and ωc
2.	Compute ideal response
3.	Generate Hanning window
4.	Multiply and obtain FIR coefficients
5.	Plot response

# MATLAB CODE :
<img width="1080" height="1920" alt="WhatsApp Image 2026-12-20 at 10 30 22 PM" src="https://github.com/user-attachments/assets/ae0a1965-9b11-4621-978f-1fd3a293756f" />
<img width="1080" height="1920" alt="WhatsApp Image 2026-12-20 at 10 30 31 PM" src="https://github.com/user-attachments/assets/e1cd54fb-53ff-4254-abaa-2f54a619be87" />

# OUTPUT GRAPH :
<img width="1080" height="1920" alt="WhatsApp Image 2026-12-20 at 10 30 37 PM" src="https://github.com/user-attachments/assets/872cab8b-c24d-489d-b855-b524b27f5d0e" />

# RESULT :
The FIR filter was designed using Hanning window.

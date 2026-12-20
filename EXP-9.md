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
<img width="1080" height="1920" alt="image" src="https://github.com/user-attachments/assets/a26953d4-a943-4a36-a44f-4ebfacc5a652" />
<img width="1080" height="1920" alt="image" src="https://github.com/user-attachments/assets/565df4bc-a0d1-4797-a0f2-1cd570432bfd" />


# OUTPUT GRAPH :
<img width="1080" height="1920" alt="image" src="https://github.com/user-attachments/assets/b92346cc-a30e-42c9-8d4d-f177699fcd9c" />


# RESULT :
The FIR filter was designed using Hanning window.

# DIF–FAST FOURIER TRANSFORM (FFT) USING RADIX-2 ALGORITHM
 
# Aim :
To compute the Fast Fourier Transform (FFT) of a discrete-time signal using the Radix-2 Decimation-in-Frequency (DIF) algorithm using MATLAB.
  
# Apparatus / Software Required :
Computer / Laptop

MATLAB software

# Theory :
The Fast Fourier Transform (FFT) is an efficient algorithm used to compute the Discrete Fourier Transform (DFT).
In the Radix-2 Decimation-in-Frequency (DIF) FFT:
	The frequency components are split first
	The input signal is combined initially
	Decimation happens in the frequency domain
	Butterfly operations start with larger blocks and proceed to smaller blocks
The Radix-2 DIF FFT requires the signal length to be a power of 2:

N=2^m

Key Difference from DIT:

DIT → decimation in time, bit-reversed input
  
DIF → decimation in frequency, bit-reversed output

 Key Features of DIF-FFT:
 
Decimation is done in frequency domain

Input is in natural order

Output is in bit-reversed order

FFT computation is done in log₂N stages

Twiddle factors are applied after subtraction

#  Algorithm :
1)Start the program

2)Define a discrete-time signal with length N=2^m

3)Perform FFT using Radix-2 DIF method

4)Compute the magnitude spectrum

5)Plot the FFT output

6)Stop the program

# MATLAB CODE :
<img width="1080" height="1920" alt="WhatsApp Image 2026-12-20 at 8 59 43 PM" src="https://github.com/user-attachments/assets/40989bc5-eeae-46c4-9087-eac4695f63fc" />
<img width="1080" height="1920" alt="WhatsApp Image 2026-12-20 at 8 59 55 PM" src="https://github.com/user-attachments/assets/2bf0cc39-9666-4dd3-ab93-cd6f798628e5" />


# OUTPUT GRAPH :
<img width="1080" height="1920" alt="WhatsApp Image 2026-12-20 at 9 00 07 PM" src="https://github.com/user-attachments/assets/f59597a4-f14b-4c99-8758-90ef89555fda" />
<img width="1080" height="1920" alt="WhatsApp Image 2026-12-20 at 9 00 27 PM" src="https://github.com/user-attachments/assets/15c0328f-9237-4401-99a7-96681430a4c1" />

# RESULT :
Thus, the Fast Fourier Transform of the given discrete-time signal was successfully computed using the Radix-2 Decimation-in-Frequency (DIF) FFT algorithm in MATLAB.


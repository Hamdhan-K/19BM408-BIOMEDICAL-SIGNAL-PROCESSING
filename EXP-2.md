# COMPUTATION OF DISCRETE FOURIER TRANSFORM (DFT) OF A DISCRETE-TIME SIGNAL
#  Aim :
To compute and plot the Discrete Fourier Transform (DFT) of a given discrete-time signal using MATLAB.
# Apparatus / Software Required:
•	Computer / Laptop

•	MATLAB software
# Theory :
A discrete-time signal may contain multiple frequency components.
The Discrete Fourier Transform (DFT) converts a signal from the time domain into the frequency domain and shows the strength of each frequency present in the signal.
MATLAB computes DFT efficiently using the Fast Fourier Transform (FFT) algorithm.

Mathematical Expression:
X(k)=∑_(n=0)^(N-1)▒〖x(n)" " 〗 e^(-j2πkn/N)

Where:
	x(n)→ input signal.
  X(k)→ frequency spectrum.
  N→ number of samples.

# Algorithm :
	1) Start the program
	2) Define the discrete-time signal x(n)
	3) Find the length of the signal
	4) Compute the DFT using fft()
	5) Calculate magnitude spectrum using abs()
	6) Plot the DFT using stem()
	7)Stop the program

# MATLAB CODE :
<img width="1080" height="1920" alt="WhatsApp Image 2026-12-20 at 8 38 35 PM" src="https://github.com/user-attachments/assets/92f596ba-77bf-4b86-81dc-315d15202e78" />
<img width="1080" height="1920" alt="WhatsApp Image 2026-12-20 at 8 38 41 PM" src="https://github.com/user-attachments/assets/4e2a8caa-605e-4180-a6b1-4c647997f820" />



# OUTPUT GRAPH :
<img width="1080" height="1920" alt="WhatsApp Image 2026-12-20 at 8 38 52 PM" src="https://github.com/user-attachments/assets/9f4eae64-83ce-4087-b69e-f8692d50d533" />
<img width="1080" height="1920" alt="WhatsApp Image 2026-12-20 at 8 38 56 PM" src="https://github.com/user-attachments/assets/fddf6f12-e4a7-4f18-8e57-a73e8a026455" />


# Result :
Thus, the Discrete Fourier Transform of the given discrete-time signal was successfully computed and plotted using MATLAB.




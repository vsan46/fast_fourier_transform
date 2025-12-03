# **Python Implementation of the Cooley-Tukey FFT**

This repository contains my implementation of the Fast Fourier Transform (FFT) in Python, specifically written from scratch using the recursive Cooley-Tukey algorithm.

I wrote this project to move beyond simply calling numpy.fft and actually understand the "divide and conquer" logic that makes the algorithm so efficient.

## **What is an FFT?**

<img width="2048" height="982" alt="image" src="https://github.com/user-attachments/assets/2660d8c3-02a1-4b98-adc7-ebf4114120de" />

In simplest terms, the Fourier Transform is a mathematical tool that breaks a signal down into its constituent frequencies.

I like to use the "smoothie analogy":

**Time Domain (The Signal)**: This is the smoothie. It's a complex blend of flavors mixed together over time.

**Frequency Domain (The Transform)**: This is the receipt. It tells you exactly how much of every ingredient (strawberries, bananas, kale) went into the mix.

Mathematically, the Discrete Fourier Transform (DFT) transforms a sequence of $N$ numbers $x_n$ into another sequence of complex numbers $X_k$:

$$X_k = \sum_{n=0}^{N-1} x_n e^{-\frac{2\pi i}{N} kn}$$

## **Why "Fast"?**

A naive calculation of the formula above requires a nested loop (calculating the sum for every single output $k$). This results in a time complexity of $O(N^2)$. If you double your data, the processing time quadruples.

The FFT is an algorithm that computes the exact same result but in $O(N \log N)$ time. For large datasets (like audio processing or image compression), the difference is massive.

## **How My Code Works**

I chose the Cooley-Tukey algorithm, which relies on recursion.

**1. The Setup**

The core idea is that a DFT of size $N$ can be rewritten as the sum of two smaller DFTs of size $N/2$: one for the even-indexed numbers and one for the odd-indexed numbers.

**2. Divide and Conquer**

In simple_fft.py, you'll see this logic right at the start of the function:

even = cooley_tukey_fft(x[0::2])
odd =  cooley_tukey_fft(x[1::2])

I recursively split the array until I hit the base case (an array of length 1), which is its own transform.

**3. The Butterfly Operation**

<img width="3998" height="2906" alt="image" src="https://github.com/user-attachments/assets/90ea7f6f-7b1c-431a-a89b-c163f5ed0bb7" />

Once the recursive calls return, I combine them using "twiddle factors" (complex roots of unity). This step is often called the "butterfly" because of the shape the data flow makes in diagram form.

$$X_k = E_k + e^{-\frac{2\pi i}{N}k} O_k$$

$$X_{k + N/2} = E_k - e^{-\frac{2\pi i}{N}k} O_k$$

In my code, this allows me to compute two output values in a single loop iteration, drastically cutting down the computational cost.

## **Usage**

You can run the script directly to see a demonstration. I've set up a test case that generates a combined sine wave (5Hz and 50Hz) and runs the FFT on it to recover those frequencies.

python simple_fft.py

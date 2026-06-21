CommLink-BPSK · Batch 7
Hardware Constraint Analysis: Sampling Rate & BER

Project Overview
This project analyzes the effect of limited sampling rates on Binary Phase Shift Keying (BPSK) performance under Additive White Gaussian Noise (AWGN) channels.
The focus is on Bit Error Rate (BER), aliasing effects, and the Shannon capacity gap when sampling rates approach the Nyquist limit.


System Parameters
Carrier Frequency (fc): 10 kHz
Bit Rate (Rb): 1 kbps
Total Bits: 10,000
Sampling Rates Tested: 15 kHz – 25 kHz
Modulation: BPSK
Channel: AWGN


Course Outcomes Implemented (CO1 – CO6)


CO1: Signal Representation
BPSK symbols defined with 180° phase shift.
Baseline sampling at 100 kHz.

CO2: Spectrum Analysis
FFT and Power Spectral Density computed.
Peaks at ±10 kHz.
Aliasing risk when fs < 2fc = 20 kHz.


CO3 & CO4: AWGN Channel and Matched Filter
Noise added based on Eb/N0.
Matched filter correlates with carrier.\
Decision logic detects bits.


CO5: BER and Aliasing Study
Severe aliasing at fs = 15 kHz.
Nyquist boundary (fs = 20 kHz) shows degradation.
Safe zone: fs ≥ 25 kHz tracks theoretical BER.


CO6: Shannon Capacity and Gap
Shannon-Hartley theorem applied.
Shannon limit: –1.59 dB.
Practical BPSK requirement: ~9.6 dB for BER = 10⁻⁵.
Shannon gap: ≈ 11.2 dB.


Key Results
BER degrades significantly near the Nyquist limit.
Aliasing occurs when fs < 2fc, corrupting the signal.
Safe operating zone is fs ≥ 2.5fc (25 kHz).
Practical BPSK requires ~11.2 dB more than the theoretical Shannon limit.


Conclusion
BPSK provides robust communication under AWGN, but hardware sampling constraints critically affect BER performance.
Minimum safe sampling rate: fs ≥ 20 kHz (Nyquist).
Recommended operating rate: fs ≥ 25 kHz for reliable performance.
Shannon capacity defines the theoretical ceiling, but practical systems show a gap due to noise and implementation limits.

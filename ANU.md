# The Australian National University - Quantum Random Numbers

ANU generates QRNG using a method based on quantum vacuum fluctuations.

## How ANU’s QRNG Works

### Vacuum Flux:

In the quantum world, even a perfect vacuum is not truly empty. It’s filled with random fluctuations of electromagnetic fields, which occur due to the uncertainty principle. These fluctuations are unpredictable and truly random.

### Photon Detection:

ANU's QRNG system shines a laser into a specially designed crystal to amplify these quantum vacuum fluctuations. The fluctuations cause variations in the intensity of the light, which is then detected by sensitive photodetectors.

### Conversion to Random Numbers:

The photodetectors convert the intensity variations into an electrical signal. This signal is digitized into binary numbers (0s and 1s). Since the vacuum fluctuations are fundamentally random, the resulting binary numbers are also random.

### Post-Processing:

Raw data may contain some biases due to imperfections in the detection system. ANU applies cryptographic hashing (such as SHA-256) to remove any potential biases, ensuring that the output is uniformly random.

### Web API:

ANU offers a public web API that allows users to access these quantum-generated random numbers in real time. You can request binary sequences, hexadecimal values, or even random integers through this API one per 2 minutes.

---

## More information

[ANU QRNG Homepage](https://qrng.anu.edu.au/)

### The technical details

[Appl. Phys. Lett. 98, 231103 (2011)](https://pubs.aip.org/aip/apl/article-abstract/98/23/231103/340404/Real-time-demonstration-of-high-bitrate-quantum?redirectedFrom=fulltext)

[Phys. Rev. Applied 3, 054004 (2015)](https://dx.doi.org/10.1103/PhysRevApplied.3.054004)

---

I just want to clarify that I have no affiliation with ANU, they are not sponsoring me, nor have I ever been associated with them. However, I truly wish that were the case. Personally, I have a deep interest in quantum entanglement, which is somewhat like instantly teleporting information across space. Later, I discovered the concept of quantum internet as I was writing this app, and I can’t help but wish I could be there in person to contribute.
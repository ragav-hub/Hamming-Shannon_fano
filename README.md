# Huffman-Shannon_fano
# Aim:
Consider a discrete memoryless source with symbols and statistics {0.125, 0.0625, 0.25, 0.0625, 0.125, 0.125, 0.25} for its output. 
Apply the Huffman and Shannon-Fano to this source. 
Show that by drawing the tree diagram, and 
Calculate the average code word length, entropy, variance, redundancy, and efficiency.
# Tools Required:
# Program:
```
#Huffman and Shannon-Fano coding
import numpy as np
import math
L  = 0
hs = 0
p = []
lk = []
n = int(input("Enter the number of Samples : "))
for i in range (n):
    pr = float(input(f"Enter the probability of sample values {i + 1}: "))
    p.append(pr)
for j in range (n):
    l = float(input(f"Enter the length of the sample values {j + 1}: "))
    lk.append(l)
# Avg length of the code word
for k in range (n):
    Avg1 = p[k] * lk[k]
    L = L + Avg1
# Entropy
for k in range (n):
    e = p[k] * math.log(1 / p[k], 2)
    hs = hs + e
hs = round(hs,3)
# Efficiency
eff =  hs / L
eff = round(eff,3)
# Redundancy
red =  round(1 - eff,3)
# Variance
var = 0
for k in range(n):
    var1 = p[k] * (lk[k]-L)**2
    var = var + var1
var = round(var,3)
print(f"Average Codeword Length is : {L}")
print(f"Entropy is : {hs}")
print(f"Efficiency is : {eff}")
print(f"Redudancy is : {red}")
print(f"Variance is : {var}")
```
# Calculation:

<img width="1200" height="1600" alt="WhatsApp Image 2026-12-04 at 10 18 27" src="https://github.com/user-attachments/assets/1bf2d865-bb16-43fa-8108-c360a5f78350" />


<img width="1200" height="1600" alt="WhatsApp Image 2026-12-04 at 10 18 27 (1)" src="https://github.com/user-attachments/assets/3b2199e1-ec52-469d-afee-c3c729d182f7" />

# Output

<img width="616" height="452" alt="image" src="https://github.com/user-attachments/assets/24cf8cbc-334c-4832-af04-4f8cd7091adf" />


# Results:
```
The Huffman and Shannon-Fano of the given statistics {0.4, 0.19, 0.16, 0.15, 0.15} using python are verified.
```

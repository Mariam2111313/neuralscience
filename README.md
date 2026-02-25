# neuralscience
import numpy as np

def tanh(x):
    return np.tanh(x)
x = np.array([0.6, -0.3])   
w1 = np.random.uniform(-0.5, 0.5, size=2)  
w2 = np.random.uniform(-0.5, 0.5)           

b1 = 0.5
b2 = 0.7

z1 = np.dot(x, w1) + b1
a1 = tanh(z1)

z2 = a1 * w2 + b2
output = tanh(z2)

print("Network Output:", output)

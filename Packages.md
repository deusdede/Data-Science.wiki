install package (pip)  
pip3 install numpy  

import package  
import numpy  
import numpy as np  

np.array([1,2,3])

_General imports, like import math, make all functionality from the math package available to you. However, if you decide to only use a specific part of a package, you can always make your import more selective:_
_from math import pi_
_(evitar usar pois fica difícil identificar pelo código o pacote)_

from scipy.linalg import inv as my_inv  

**NumPy - permite operações com list. operações com listas não são permitidas com python list.**

listas com diferentes types tem behaviour diferentes

\# Create list baseball  
baseball = [180, 215, 210, 210, 188, 176, 209, 200]

print(baseball)  

\# Import the numpy package as np  
import numpy as np  

\# Create a numpy array from baseball: np_baseball  
np_baseball = np.array(baseball)  
print(np_baseball)  

\# Print out type of np_baseball  
print(type(np_baseball))  

\# Create list baseball  
baseball = [180, 215, 210, 210, 188, 176, 209, 200]  

print(baseball)  

\# Import the numpy package as np  
import numpy as np  

\# Create a numpy array from baseball: np_baseball  
np_baseball = np.array(baseball)  
print(np_baseball)  

\# Print out type of np_baseball  
print(type(np_baseball))  

operações realizadas diretamente nas listas  

\# height and weight are available as a regular lists  

\# Import numpy  
import numpy as np  

\# Create array from height with correct units: np_height_m  
np_height_m = np.array(height) * 0.0254  

\# Create array from weight with correct units: np_weight_kg  
np_weight_kg = np.array(weight) * 0.453592  

\# Calculate the BMI: bmi  
bmi = np_weight_kg/np_height_m**2  

\# Print out bmi  
print(bmi)  

bmi menor que 21  

\# height and weight are available as a regular lists  

\# Import numpy  
import numpy as np  

\# Calculate the BMI: bmi  
np_height_m = np.array(height) * 0.0254  
np_weight_kg = np.array(weight) * 0.453592  
bmi = np_weight_kg / np_height_m ** 2  

\# Create the light array  
light = bmi<21  

\# Print out light  
print(light)  

\# Print out BMIs of all baseball players whose BMI is below 21  
print( bmi[bmi < 21])  

este tipo de construção retorna todos os elementos que forem True na posição do array.  
se não informar todos os elementos dá erro.  

ex:  

IndexError: 
boolean index did not match indexed array along dimension 0; dimension is 5 but corresponding boolean  dimension is 2  

np.array([True, 1, 2]) + np.array([3, 4, False])  
array([4, 5, 2])  

\# height and weight are available as a regular lists  

\# Import numpy  
import numpy as np  

\# Store weight and height lists as numpy arrays  
np_weight = np.array(weight)  
np_height = np.array(height)  

\# Print out the weight at index 50  
print(weight[50])  

\# Print out sub-array of np_height: index 100 up to and including index 110  
print(np_height[100:111])  
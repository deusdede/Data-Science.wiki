\# Create baseball, a list of lists


baseball = [[180, 78.4],
            [215, 102.7],
            [210, 98.5],
            [188, 75.2]]

\# Import numpy  
import numpy as np  

\# Create a 2D numpy array from baseball: np_baseball  
np_baseball = np.array(baseball)  

\# Print out the type of np_baseball  
print(type(np_baseball))  

\# Print out the shape of np_baseball  
print(np_baseball.shape)  

<class 'numpy.ndarray'>  
(4, 2)  

indicando que np_basebal é um array(4,2)  

\# baseball is available as a regular list of lists  

\# Import numpy package  
import numpy as np  
\#print(baseball)  

\# Create np_baseball (2 cols)  
np_baseball = np.array(baseball)  
\#print(np_baseball)  

\# Print out the 50th row of np_baseball  
print(np_baseball[49])  

\# Select the entire second column of np_baseball: np_weight  
np_weight = np_baseball[:,1]  
print(np_weight)  

\# Print out height of 124th player  
print(np_baseball[123,0])  

[ 70 195]  
[180 215 210 ..., 205 190 195]  
75  

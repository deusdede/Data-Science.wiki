Numpy array permite fazer os cálculos entre as listas.


\# baseball is available as a regular list of lists  
\# updated is available as 2D numpy array  

\# Import numpy package  
import numpy as np  

\# Create np_baseball (3 cols)  
np_baseball = np.array(baseball)  

\# Print out addition of np_baseball and updated  
print(np_baseball+updated)  

\# Create numpy array: conversion  
conversion = np.array([0.0254, 0.453592, 1])  

\# Print out product of np_baseball and conversion  
print(np_baseball*conversion)  

_no array np_baseball temos peso,altura e idade.  _
_Ao multiplicarmos por conversion (pol to cm, libra to kg, 1), multiplicamos cada linhas do array pela linha do array conversion._

\# Create histogram of life_exp data  
plt.hist(life_exp)  

\# Display histogram  
plt.show()  

o valor default de bins=10 (caixas no histógrama)  

\# Build histogram with 5 bins  
plt.hist(life_exp, bins=5)  

\# Show and clean up plot  
plt.show()  
plt.clf()  

\# Build histogram with 20 bins  
plt.hist(life_exp, bins=20)  

\# Show and clean up again  
plt.show()  
plt.clf()  

neste caso temos dois histogramas plotados.
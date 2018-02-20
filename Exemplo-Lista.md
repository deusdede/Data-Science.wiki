exemplos:

x = ["a", "b", "c"]

y = x

y[1]=”z”

altera em x e em y

x = ["a", "b", "c"]

y =list( x) //cria uma nova lista

z = x[:]

y[1]=”z”

print(x)

print(y)

print(z)

só altera o elemento na lista y

areas = ["hallway", 11.25, "kitchen", 18.0, "chill zone", 20.0, "bedroom", 10.75, "bathroom", 10.50]

\# Add poolhouse data to areas, new list is areas_1

areas_1 = areas + ["poolhouse", 24.5]

\# Add garage data to areas_1, new list is areas_2

areas_2 = areas_1 + ["garage", 15.45]

Delete list elements

areas = ["hallway", 11.25, "kitchen", 18.0, "chill zone", 20.0, "bedroom", 10.75, "bathroom", 10.50, "poolhouse", 24.5,
        "garage", 15.45]

excluir dados da poolhouse

del(areas[-4:-2])

<iframe src="https://trinket.io/embed/python3/6db1926840" width="100%" height="356" frameborder="0" marginwidth="0" marginheight="0" allowfullscreen></iframe>
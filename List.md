Lists []

areas = ["hallway", hall, "kitchen", kit, "living room", liv, "bedroom", bed, "bathroom", bath]

print(areas)

lista de listas

house = [["hallway", hall],

        ["kitchen", kit],

        ["living room", liv],

        ["bedroom", bed],

        ["bathroom", bath]]

Subsetting lists - zero based index [start(included): end(excluded)]

house[0]

list slicing :

house{2:5} - 5 não incluído

house[-1]

house{-3:]

house[-1][1]

> se fizermos uma lista exatamente igual a outra ao alterar um elemento de uma, como elas apontam para o mesmo endereço alteramos também a outra.

> se precisamos de listas independente ou usamos o slice ou usamos o método list.

[Exemplo](Exemplo-Lista)
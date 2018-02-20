## Primeiro contato com Python

### Python basics

IPython - interactive python

\# - comentário

** - Exponenciação

print()

% - módulo

type()

soma de strings (aspas simples ou duplas), multiplicação também;

tipos de variáveis

int, float, str e bool

type conversion

str(), int(), float() e bool()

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

se fizermos uma lista exatamente igual a outra ao alterar um elemento de uma, como elas apontam para o mesmo endereço alteramos também a outra.

se precisamos de listas independente ou usamos o slice ou usamos o método list.

exemplo:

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

areas = ["hallway", 11.25, "kitchen", 18.0, "chill zone", 20.0,

        "bedroom", 10.75, "bathroom", 10.50]

\# Add poolhouse data to areas, new list is areas_1

areas_1 = areas + ["poolhouse", 24.5]

\# Add garage data to areas_1, new list is areas_2

areas_2 = areas_1 + ["garage", 15.45]

Delete list elements

areas = ["hallway", 11.25, "kitchen", 18.0,
       "chill zone", 20.0, "bedroom", 10.75,
        "bathroom", 10.50, "poolhouse", 24.5,
        "garage", 15.45]

excluir dados da poolhouse

del(areas[-4:-2])

[Link Text](URL_to_wiki)
## Practica Inicial - Identificar errores en el código
Se presentan a continuación unas sentencias con errores, el objetivo es que las corrijan :

***

dict1 = ['name' : ['Munir','Carles','Dorian'], ages : [9,27,87]]

***

platforms = ['PS4', 'iOS', 'Android','PC'] <br>
versions = [1.2,1.2,1.1,1.0] <br>
database = dict{platforms : versions}

***

users = {'ID' : [123321,8976321], 'username': ['lamb018','xix112']} <br>
drop users['ID']

***

integer_numbers = {-5,-4,-3,-2,-1,0,1,2,3,4,5} <br>
positive_numbers = {1,2,3,4,5} <br>
negative_numbers = {-5,-4,-3,-2,-1} <br>
integer_numbers.is_superset(positive_numbers)

***

-5 is in integer_numbers

***

numbers = x for x in range(10)

***

def function: <br>
    print('This is a function')

***

def sum(a,b=0,c): <br>
    return a+b+c

***

f = lambda : len(x) <br>
f(['PS4', 'iOS', 'Android','PC'])


***
open('lista_compra.txt') as f: <br>
for line in f: <br>
    print(line)


***

Asumir que existe un archivo 'lista_compra.txt' en donde reside el notebook <br>
names = ['Alfred','James','Peter','Harvey'] <br>
with open('lista_compra.txt','r') as f: <br>
    for name in names: <br>
        f.write(name)


##STRING

rua = 'Rua do Catete, '

numero = "153, "

bairro = 'Catete, '

cidade ='Rio de Janeiro, '

estado = 'RJ, '

cep = '22220-000'

print(rua)

#Concatenar

endereco = rua+numero+bairro+cidade+estado+cep

print(endereco)

endereco_maiuscula = endereco.upper()

print(endereco)

print(endereco_maiuscula)

print(endereco_maiuscula.title()) #Primeira letra maiuscula

print('xxxxxxxxxxxxxxxxxx')



##INTEGER

x = 50

numero_alunos = int(round(8.5))

print(numero_alunos)

print(type(numero_alunos)) #Saber o Tipo da variável

print('xxxxxxxxxxxxxxxxxx')


## Float

b=-23.8

print(b)

print(type(b))

c=23,4  # É uma tupla

print(c)

print(type(c))

d = 53e3 #numero cientifico

print(d)

print(type(d))

print('xxxxxxxxxxxxxxxxxx')

## Operacoes de Tipos

print(5==5)

print(5==4)

print('Python'=='Python')

print('python'=='Python')

print('AB'>'BC')

print('AB'<'BC')

print('pão'.encode()) #Como foi em memória

print('xxxxxxxxxxxxxxxxxx')


## List

    #Usa Colchetes

    #Permite valores duplicado

    #São Mutáveis - Pode Mudar de lugar

##Tuple

    #Usa Parênteses

    #Ordenada

    #Imutável -> Não permite mudar a ordem

##Sets

    #Escritos em Chaves

    #Não é ordenado

    #Não permite valores duplicados

    #Não é indexado

##Dictionary

    #Escritos em Chaves, e usa ":" para separar as chaves ao valores

    
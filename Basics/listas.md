[Página Inicial](Home)|[Tipos de Dados](tipos_de_dados)|[Entrada de Dados](input)|[**Listas**](listas)|[For](for)|[While](while)|[if/else](if_else)|[Funções](funcoes)
|---|---|---|---|---|---|---|---|

# TRABALHANDO COM LISTAS

* As listas permitem armazenar conjuntos de informações em um só lugar
* As listas possuem uma organização em espaços de **posição de 0 á quanto for necessário**
* Podemos colocar **qualquer tipo de informação** dentro de uma lista
* é importante colocar o **nome da lista no plural** para facilitar o trabalho com for

### Criando uma Lista

* Podemos criar 3 tipos de listas:
  * **Lista Vazia**: é uma lista que foi criada sem nenhum elemento dentro
  * **Lista de tipo Único**: é uma lista que possui somente um tipo de dado(inteiro ou float ou String)
  * **Lista de vários tipos**: é uma lista que armazena valores de vários tipos de dados diferentes 

* Exemplo:
```python
# CRIANDO UMA LISTA VAZIA
valores = []

# CRIANDO UMA LISTA DE TIPO UNICO
valores = [1,2,3,4,5,6]

# CRIANDO UMA LISTA DE VÁRIOS TIPOS
valores = ['Nome',12,3.5]

```

### Percorrendo uma Lista

* Podemos percorrer uma lista de 2 formas:
  * **Chamando uma posição especifica da lista**: toda lista começa com a `posição zero`, e se queremos pegar um elemento de uma posição especifica da lista temos que chamar a posição entre colchetes uma por uma 
  * **Criando um Laço For para imprimir o valor das posições**: desta forma criamos um laço que definimos um `range()` a uma variavel que ira andar pela lista ou iremos criar uma variavel que chama elemento por elemento

* Exemplo:

```python
# PERCORRENDO UMA LISTA POSICAO POR POSICAO E IMPRIMINDO
valores = [1,2,3,4]

print(valores[0]) # SAIDA: 1
print(valores[1]) # SAIDA: 2
print(valores[2]) # SAIDA: 3

# PERCORRENDO UMA LISTA E SALVANDO O VALOR DA POSICAO

valores = [1,2,3,4]

primeira_posicao = valores[0]
print(primeira_posicao) # SAIDA: 1



# USANDO UM LAÇO FOR PARA PERCORRER A LISTA COM UMA VARIAVEL CRIADA 
valores = [1,2,3,4]

for valor in valores:
    print(valor)


# USANDO A FUNÇÃO RANGE() PARA PODER ANDAR POR TODA A LISTA

valores = [1,2,3,4]

for i in range(len(valores)):
    print(valores[i])

```

### Adicionando valores na Lista

* Em uma lista tem algumas formas de adicionar novos valores, sendo 4 formas básicas de se fazer:
  * 1) **Adicionando valores com a função append(valor)**: essa função serve para adicionar o novo elemento no final da lista
  * 2) **Adicionando valores com a função insert(posicao,valor)**: essa função serve para adicionar o novo elemento na lista na posição que desejamos
  * 3) **Adicionando valores com a função input()**: é uma forma de adicionar elementos deixando que o usuário defina quais ele deseja
  * 4) **Adicionando valores com uma função criada**: podemos criar uma funcao que ira adicionar elementos

* Exemplos
```python
# MÉTODO 1: ADICIONANDO VALORES COM APPEND(VALOR)

valores = [] # criacao de uma lista vazia

valores.append(1)
valores.append(2)
valores.append(3)

print(valores) # SAIDA: [1,2,3]

# MÉTODO 2: ADICIONANDO VALORES COM INSERT(POSICAO,VALOR)

valores = [1,3,4,5] # lista já com valores

# queremos colocar o valor 2 depois do valor 1 na lista
# dizemos que queremos colocar o valor 2 na posicao 1 da lista

valores.insert(1,2)

print(valores) # SAIDA: [1,2,3,4,5]

# MÉTODO 3: ADICIONANDO VALORES COM INPUT()
# o usuario vai adicionar valores
numeros = []

numero = input('Adicione um numero na lista: ') # exemplo: usuario coloca 1

numeros.append(numero) # adicionando no fim da lista
numeros.insert(0,numero) # adicionando na lista na primeira posicao 

# MÉTODO 4: CRIANDO UMA FUNÇÃO PARA ADICIONAR VALORES

# criamos uma função para adicionar no final da lista

def adiciona_final(valor,lista):
    lista.append(valor)
    print('Adicionado um valor!!')

# criamos uma função para adicionar um valor em uma posição especifica

def adicina_posicao(lista,valor,posicao):
    lista.insert(int(posicao),valor)
    print('Adicionado um valor!')


# Chamando as funções
numeros = []

adiciona_final(1,numeros)

```





```python


# 2) ADICIONANDO ELEMENTOS NA LISTA

# Concatenando um novo elemento no fim da lista
nomes = ['nome1','nome2']
nomes.append('nome3')
# lista fica: lista2 = ['nome1','nome2','nome3']

# 3) RETIRANDO ELEMENTOS DA LISTA

# Com o método pop() podemos retirar elementos da lista
nomes = ['nome1','nome2','nome3']

# 3.1) RETIRANDO SEMPRE O ULTIMO ELEMENTO
retirando_elemento = nomes.pop()
# lista2 fica: lista2 = ['nome1','nome2']
# podemos imprimir o elemento retirado
print(retirando_elemento)

# 3.2) RETIRANDO QUALQUER ELEMENTO
retirando_primeiro_elemento = nomes.pop(0)
# lista fica: lista2 = ['nome2','nome3']
retirando_segundo_elemento = nomes.pop(1)
# lista fica: lista2 = ['nome3']
# em um vetor e lista a posição começa em zero

# 3.3) REMOVENDO UM ELEMENTO ESPECIFICO
nomes_2 = ['nome1','nome2','nome3']
nomes_2.remove('nome1')
# lista fica: lista3 = ['nome2','nome3']

# 4) ORDENANDO UMA LISTA

# 4.1) ORDENANDO DE FORMA DEFINITIVA EM ORDEM ALFABETICA
# usamos o método sort() para ordenar a lista

letras = ['b','a','d','c']
letras.sort()
# lista fica: letras = ['a','b','c','d']

# 4.2) EXIBINDO UMA LISTA EM ORDEM INVERSA
# usamos o metodo reverse() para inverter a lista
letras_reversas = ['d','c','b','a']
letras_reversas.reverse()
# lista fica: letras_reversas = ['a','b','c','d']

# 5) DESCOBRINDO O TAMANHO DA LISTA
# usamos o metodo len(lista) para descobrir o tamanho
numeros_2 = ['1','2','3','4']
tamanho = len(numeros_2)
print(tamanho)
# saida vai ser: 4

# 6) PERCORRENDO A LISTA COM UM LAÇO FOR

# o laço for funciona da seguinte forma:
#     a) colocamos a palavra for no inicio
#     b) criamos uma variavel que ira extrair um elemento da lista
#     c) dizemos de qual lista queremos retirar um elemento
#     d) enquanto existir elementos na lista, ele vai continuar na lista
magicos = ['merlin','gandalf','saruman']
for magico in magicos:
    print(magico)
# se lê: para cada mágico da lista mágicos, imprima o mágico desejado


# 7) TRABALHANDO COM PARTE DE UMA LISTA


# Podemos definir os limites de uma lista com [:]
# Estrutura: lista[PosicaoInicial:PosicaoFinal]
numeros = ['1','2','3','4','5']
print(numeros[0:3]) # Saída: ['1','2','3']
# se não definir a posição inicial, ele começa do inicio
print(numeros[:3]) # Saída: ['1','2','3']
# se não definir a posição final, ele vai até o final
print(numeros[0:]) # Saída: ['1','2','3','4','5']
print(numeros[3:]) # Saída: ['3','4','5']

# 8) COPIANDO UMA LISTA INTEIRA

# podemos copiar uma lista inteira com o limitador da lista
numeros = ['1','2','3','4']
numeros_2 = numeros[:] # ele irá copiar toda a lista para a outra
# não podemos fazer a copia de outra forma
```
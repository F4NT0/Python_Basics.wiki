### Trabalhando com Strings

```python
# Concatenação de Strings
# usando o + podemos concatenar strings, mas elas se tornam juntas
nome = 'gabriel'
sobrenome = 'fanto'
tudo_junto = nome + sobrenome # fica gabrielfanto

tudo_junto_arrumado = nome + " " + sobrenome # fica gabriel fanto
print(tudo_junto)
print(tudo_junto_arrumado)

# usando a função str() podemos colocar numero dentro de uma string
string1 = 'mellhor de ' 
numero = 3
tudo_junto = string1 + str(numero)

# podemos colocar tudo junto usando virgulas no print
print(string1,numero) # saida: 'melhor de 3'

# podemos colocar espaços e novas linhas
print("\tPython") #coloca um tab no texto
print("\nPython") #colocao texto numa nova linha
```

**Formatando Strings**

* até agora se queremos colocar um valor, temos que transformar em String
* usamos `{}` para que quando os valores forem formatados, ele saem na chamada

```python
valor = 10
print(str(valor))
```
* Agora podemos transformar usando a função `format()`
```python
numero = [1,2,3]
mensagem = 'Numeros: {0},{1},{2}'.format(numero[0],numero[1],numero[2])
print(mensagem) # Saida: Numeros: 1,2,3
```
* Podemos definir o valor dentro da formatação

```python
saida = '{x} , {y}'.format(x = 5, y = 12)
print(saida)
```

**Funções com Strings**

* Existem várias funções para poder interagir com Strings

Nome|Função
|---|---|
join()|une duas listas de Strings com outras Strings com separador
replace()|troca uma substring com outra substring
startswith(),endswith()|Verifica se a String especifica existe no inicio ou no fim
lower(),upper() | altera a situação da String para maiuscula ou minuscula
  
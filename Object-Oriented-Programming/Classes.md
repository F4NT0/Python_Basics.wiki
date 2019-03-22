## Criando Classes em Python

* No paradigma Orientado a Objetos, trabalhamos com objetos, que precisam ser criados, então criamos `Classes` para podermos **Instanciar** objetos (criar um objeto do _blueprint_ que é a Classe)

* Uma `Classe` descreve como o objeto deve ser, mas ele ainda não é um objeto, ele é somente como o objeto vai ser, suas definições e descrições

* **Podemos criar multiplos objetos de uma única Classe**

* todas as `Funções` são `Métodos` dentro de uma classe

* Abaixo se encontra uma construção básica de uma classe

```python
# arquivo gato.py

class Gato: # Definimos o nome da classe
    def __init__(self,cor,patas,raca): # criação do método __init__
        self.cor = cor
        self.patas = patas
        self.raca = raca
```

* Agora com a classe feita, podemos criar quantos objetos quisermos

```python
gato_tom = Gato("Cinza",4,"Mestiço")
gato_felix = Gato("Preto",2,"Persa")
```

#### Entendo o Método __init__

* **Esse método é o método mais importante de uma classe**
* Todos os métodos deve possuir o `self` como seu primeiro _Parâmetros_
* Python adiciona o argumento `self` na chamada por você, não precisando chamar quando utilizar os métodos, mas é necessário na construção da classe em todos os métodos
* `Instâncias` de uma Classe possui Atributos, que são peças de dados associados a elas
* No Caso da Classe Gato, possui os atributos `cor`,`patas`,`raca`
* `Atributos` pode ser acessado chamando da seguinte forma:
    * [`nome_objeto.nome_atributo`]()
* Exemplo:

```python
felix = Gato("Preto",2,"Persa")
print(felix.cor) # Preto
print(felix.patas) # 2
print(felix.raca) # Persa
```

* Usamos o `self` principalmente para poder atualizar os valores de variaveis criadas na hora do `__init__`, onde pegamos os atributos e colocamos seus novos valores nas variaveis

```python
felix = Gato("Preto",2,"Persa")

# como funciona a criação do objeto

# 1) Depois de criado a chamada os valores são colocados  automaticamente no init

def __init__(self,cor = "preto" , patas = 2 , raca = "Persa"):
    self.cor = cor # a de entrada: "Preto"
    self.patas = patas # a de entrada: 2
    self.raca = raca # a de entrada: "Persa"

print(felix.cor) # "Preto"
print(felix.patas) # 2
print(felix.raca) # "Persa"
```



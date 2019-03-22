### Métodos das Classes

* Podemos criar vários métodos em uma Classe, todos eles precisando ter o self como primeiro Parâmetro
* Os Métodos podem ser acessados usando o `nome_classe.metodo`

* A Classe inicial é assim

```python
class Calculadora:
    # Método Construtor
    def __init__(self,valor_1,valor_2):
        self.valor_1 = valor_1
        self.valor_2 = valor_2
```

* Adicionamos mais abaixo um Método de soma e multiplicação, diferentes

```python
    # Métodos da Calculadora

    def soma(self):
        """ Método de soma de valores."""
        soma = self.valor_1 + self.valor_2
        return soma

    def multi(self,valor_1,valor_2):
        """ Métodos de multiplicação de valores."""
        multi = valor_1 * valor_2
        return multi

```

* E adicionamos um Método só para imprimir o valor do Método acima

```python
    # Método de Print de valores

    def imprime(self):
        print("Multiplicacao: ",multi(2,2))
        print("Soma: ",soma())
```

* A Classe toda se encontra nos testes do Repositório

* Agora podemos chamar os métodos como abaixo

```python
valor_1 = 2
valor_2 = 2

calculo = Calculadora(valor_1,valor_2) # criando um objeto
calculo.imprime() # vai fazer os dois métodos 
```

# O QUE É PROGRAMAÇÃO FUNCIONAL

* Programação Funcional é um estilo de programação baseada encima de `Funções`
* Programação Funcional utiliza um sistema de `Funções de Alta Ordem`, onde chamamos funções dentro de funções

* Exemplo:

```python
def add_cinco(x):
    return x + 5

def applicar_dupla(funcao,argumento):
    return funcao(funcao(argumento))

print(applicar_dupla(add_cinco,5))

# COMO FUNCIONA
# applicar_dupla() -> add_cinco(add_cinco(5))
# add_cinco(5) = 5 + 5 = 10
# add_cinco(10) = 10 + 5 = 15
# Saida: 15
```
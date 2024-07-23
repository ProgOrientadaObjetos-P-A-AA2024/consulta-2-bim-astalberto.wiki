# Polimorfismo y Herencia en python
![pythonLogo](https://elcodigoperfecto.blog/wp-content/uploads/2023/04/imagen-1.png?w=640)

## Herencia
La herencia es un mecanismo en la programación orientada a objetos que permite que una clase derive de otra clase. Esto facilita la reutilización de código y la creación de jerarquías de clases.<br><br>
![herencia](https://pythones.net/wp-content/uploads/2019/01/Organizacion-min-1-1024x615.jpg)

Por ejemplo, considera las siguientes clases en Python:

```python
class Vehiculo:
    def __init__(self, marca, modelo):
        self.marca = marca
        self.modelo = modelo

    def descripcion(self):
        return f"Vehículo de marca {self.marca} y modelo {self.modelo}"

class Coche(Vehiculo):
    def __init__(self, marca, modelo, num_puertas):
        super().__init__(marca, modelo)
        self.num_puertas = num_puertas

    def descripcion(self):
        return f"Coche de marca {self.marca}, modelo {self.modelo} y {self.num_puertas} puertas"

class Moto(Vehiculo):
    def __init__(self, marca, modelo, tipo):
        super().__init__(marca, modelo)
        self.tipo = tipo

    def descripcion(self):
        return f"Moto de marca {self.marca}, modelo {self.modelo} y tipo {self.tipo}"
```
En este ejemplo, Coche y Moto heredan de Vehiculo. Ambas clases derivadas sobrescriben el método descripcion de la clase base Vehiculo:

```python

mi_coche = Coche("Toyota", "Corolla", 4)
mi_moto = Moto("Yamaha", "MT-07", "Deportiva")

print(mi_coche.descripcion())
print(mi_moto.descripcion())
```
La salida será:

Coche de marca Toyota, modelo Corolla y 4 puertas
Moto de marca Yamaha, modelo MT-07 y tipo Deportiva

## Polimorfismo
El polimorfismo es un concepto fundamental en la programación orientada a objetos que permite que los objetos de diferentes clases puedan ser tratados de la misma manera. En otras palabras, el polimorfismo permite usar una interfaz común para diferentes tipos de objetos.
<br><br>
![polimorfismo](https://pythones.net/wp-content/uploads/2020/05/Untitled-Diagram-1-min.png)

Por ejemplo, considera las siguientes clases en Python:

```python

class Animal:
    def hacer_sonido(self):
        pass

class Perro(Animal):
    def hacer_sonido(self):
        return "Guau"

class Gato(Animal):
    def hacer_sonido(self):
        return "Miau"
```
En este ejemplo, tanto Perro como Gato heredan de Animal y sobrescriben el método hacer_sonido. A pesar de ser instancias de diferentes clases, ambos objetos pueden ser tratados como instancias de Animal y utilizar el método hacer_sonido:

```python

animales = [Perro(), Gato()]

for animal in animales:
    print(animal.hacer_sonido())
```
La salida será:


Guau
Miau

# Glosario
## super()
La función super() en Python se usa para llamar a métodos de la clase base dentro de una clase derivada. Es útil para acceder a métodos y atributos de la clase base desde la clase derivada.

```python

class ClaseBase:
    def metodo(self):
        print("Método de ClaseBase")

class ClaseDerivada(ClaseBase):
    def metodo(self):
        super().metodo()
        print("Método de ClaseDerivada")

objeto = ClaseDerivada()
objeto.metodo()
```
La salida será:

Método de ClaseBase
Método de ClaseDerivada
## class
La palabra clave class en Python se usa para definir una nueva clase.

```python

class MiClase:
    pass
```
## def
La palabra clave def se usa para definir una función o un método.

```python
def mi_metodo():
    pass
```
## init
En Python, __init__ es un método especial llamado constructor que se ejecuta cuando se crea una nueva instancia de una clase. Se usa para inicializar los atributos del objeto.

```python

class Persona:
    def __init__(self, nombre, edad):
        self.nombre = nombre
        self.edad = edad
```
## self
self representa la instancia de la clase y se usa para acceder a los atributos y métodos de la clase en Python.

```python

class Persona:
    def __init__(self, nombre):
        self.nombre = nombre
```

## isinstance()
La función isinstance() se usa para verificar si un objeto es una instancia de una clase o de una subclase de ella.

```python

print(isinstance(5, int))  # True
```
## issubclass()
La función issubclass() se usa para verificar si una clase es una subclase de otra clase.

```python

class A:
    pass

class B(A):
    pass

print(issubclass(B, A))  # True
```
## Clase Base (Superclase)
Una clase de la cual otras clases derivan. Proporciona atributos y métodos comunes que pueden ser heredados por las clases derivadas.

```python

class Animal:
    def __init__(self, nombre):
        self.nombre = nombre

    def describir(self):
        return f"Soy un {self.nombre}"
```
## Clase Derivada (Subclase)
Una clase que hereda de otra clase (clase base). Puede sobrescribir o extender los métodos y atributos de la clase base.

```python
class Perro(Animal):
    def hacer_sonido(self):
        return "Guau"

mi_perro = Perro("Perro")
print(mi_perro.describir())  # Heredado de Animal
print(mi_perro.hacer_sonido())  # Definido en Perro
```
## Sobrescritura de Métodos
La sobrescritura de métodos permite a una subclase proporcionar una implementación específica de un método que ya está definido en su superclase.

```python

class Animal:
    def hacer_sonido(self):
        return "Sonido genérico"

class Perro(Animal):
    def hacer_sonido(self):
        return "Guau"

mi_animal = Animal()
mi_perro = Perro()
print(mi_animal.hacer_sonido())  # Sonido genérico
print(mi_perro.hacer_sonido())  # Guau
```
## super()
La función super() se utiliza para llamar a métodos de la clase base desde la clase derivada. Es útil para acceder a métodos y atributos de la clase base desde la clase derivada.

```python
class Vehiculo:
    def __init__(self, marca, modelo):
        self.marca = marca
        self.modelo = modelo

class Coche(Vehiculo):
    def __init__(self, marca, modelo, num_puertas):
        super().__init__(marca, modelo)
        self.num_puertas = num_puertas

mi_coche = Coche("Toyota", "Corolla", 4)
print(mi_coche.marca)  # Toyota
print(mi_coche.modelo)  # Corolla
print(mi_coche.num_puertas)  # 4
```
## Método de Instancia
Un método que está asociado con una instancia de una clase. En Python, los métodos de instancia toman self como su primer argumento, que representa la instancia del objeto.

```python
class Persona:
    def __init__(self, nombre, edad):
        self.nombre = nombre
        self.edad = edad

    def saludar(self):
        return f"Hola, me llamo {self.nombre} y tengo {self.edad} años."

p = Persona("Ana", 30)
print(p.saludar())  # Hola, me llamo Ana y tengo 30 años.
```
## Método Estático
Un método que no requiere una instancia de la clase para ser llamado. Se define con el decorador @staticmethod y no toma self como argumento.

```python
class Matematica:
    @staticmethod
    def sumar(a, b):
        return a + b

print(Matematica.sumar(5, 3))  # 8
```
## Método de Clase
Un método que toma la clase como su primer argumento en lugar de la instancia. Se define con el decorador @classmethod y toma cls como argumento.

```python
class Persona:
    contador = 0

    def __init__(self, nombre):
        self.nombre = nombre
        Persona.contador += 1

    @classmethod
    def total_personas(cls):
        return cls.contador

p1 = Persona("Ana")
p2 = Persona("Luis")
print(Persona.total_personas())  # 2
```
## MRO (Method Resolution Order)
El MRO es la secuencia en la que Python resuelve los métodos y atributos en caso de herencia múltiple. Puedes ver el MRO de una clase usando el atributo __mro__.

```python
class A:
    pass

class B(A):
    pass

class C(A):
    pass

class D(B, C):
    pass

print(D.__mro__)  # (<class '__main__.D'>, <class '__main__.B'>, <class '__main__.C'>, <class '__main__.A'>, <class 'object'>)
```
## from abc import ABC, abstractmethod (ABC)
Cuando una clase hereda de ABC, se convierte en una clase abstracta. No se puede crear una instancia directa de esta clase, pero se puede heredar de ella.

```python

from abc import ABC, abstractmethod

class Figura(ABC):
    def __init__(self):
        self.caracteristicas = ""
        self.area = 0.0
    
    @abstractmethod
    def calcular_area(self):
        pass
```
### Métodos Abstractos:

El decorador @abstractmethod se usa para indicar que un método debe ser implementado por cualquier subclase concreta.

```python

from abc import ABC, abstractmethod

class Figura(ABC):
    def __init__(self):
        self.caracteristicas = ""
        self.area = 0.0

    @abstractmethod
    def calcular_area(self):
        pass
```
### Implementación en Subclases:

Las subclases deben implementar los métodos abstractos definidos en la clase base. Si no lo hacen, también se considerarán abstractas y no se podrán instanciar.

```python
class Cuadrado(Figura):
    def __init__(self):
        super().__init__()
        self.lado = 0.0

    def calcular_area(self):
        self.area = self.lado * self.lado
```

# Bibliografia
https://docs.python.org/es/3.8/tutorial/classes.html<br>
https://docs.python.org/es/3/tutorial/classes.html#method-objects<br>
https://docs.python.org/es/3/tutorial/classes.html#inheritance<br>
https://ellibrodepython.com/polimorfismo-en-programacion<br>
https://ellibrodepython.com/herencia-en-python<br>
https://www.guru99.com/es/polymorphism-in-python.html<br>
https://docs.python.org/es/3/tutorial/classes.html#multiple-inheritance<br>
https://docs.python.org/es/3/library/functions.html#staticmethod<br>
https://docs.python.org/3/library/abc.html
**CONSTRUCTORES EN PYTHON**

_Los constructores se utilizan generalmente para crear instancias de un objeto. La tarea de los constructores es inicializar (asignar valores) a los miembros de datos de la clase cuando se crea un objeto de la clase. En Python, el método __init__() se llama constructor y siempre se llama cuando se crea un objeto._
_Sintaxis de la declaración constructora:_

![image](https://github.com/ProgOrientadaObjetos-P-A-AA2023/consulta01-1bim-ALISrj/assets/115765816/6c2bfd8a-32e4-4c4c-a863-1bd55992e299)

***


**Tipos de constructores :**

* _Constructor predeterminado: El constructor predeterminado es un constructor simple que no acepta ningún argumento. Su definición tiene un solo argumento que es una referencia a la instancia que se está construyendo, vale aclarar que self no se pasa al constructor explícitamente:_

![image](https://github.com/ProgOrientadaObjetos-P-A-AA2023/consulta01-1bim-ALISrj/assets/115765816/be786b0a-d134-4ab2-8e80-f84dda86949b)


* _Constructor parametrizado: El constructor con parámetros se conoce como constructor parametrizado. El constructor parametrizado toma su primer argumento como referencia a la instancia que se está construyendo conocida como self y el resto de los argumentos son proporcionados por el programador. Los parámetros los pasamos al momento de crear el objeto:_

![image](https://github.com/ProgOrientadaObjetos-P-A-AA2023/consulta01-1bim-ALISrj/assets/115765816/c01f82dc-e0e2-4bb0-8288-0a588e67aa52)

***

**Ventajas de usar constructores en Python:**

* _Fácil de implementar: Los constructores son fáciles de implementar en Python y se pueden definir utilizando el método __init__()._
* _Mejor legibilidad: los constructores mejoran la legibilidad del código al dejar claro qué valores se están inicializando y cómo se están inicializando._
* _Encapsulación: Los constructores se pueden utilizar para aplicar la encapsulación, asegurándose de que los atributos del objeto se inicializan correctamente y de forma controlada._

**Desventajas de usar constructores en Python:**

* _Sobrecarga no soportada: A diferencia de otros lenguajes orientados a objetos, Python no admite la sobrecarga de métodos. Esto significa que no puede tener varios constructores con diferentes parámetros en una sola clase._
* _Los constructores pueden ser innecesarios: En algunos casos, los constructores pueden no ser necesarios, ya que los valores predeterminados de los atributos pueden ser suficientes. En estos casos, el uso de un constructor puede agregar complejidad innecesaria al código._

***

**Método __str__**

El método __str__ en Python representa los objetos de clase como una cadena: se puede usar para clases. El método debe definirse de una manera que sea fácil de leer y que genere todos los miembros de la clase. Este método también se utiliza como herramienta de depuración cuando es necesario comprobar los miembros de una clase.__str__

Se llama al método cuando se invocan las siguientes funciones en el objeto y se devuelve una cadena:__str__

print()
str()


***


Referencias bibliográficas:

* Khan, S. (n.d.). What is the __str__ method in Python? educative.io. Retrieved May 16, 2023, from https://www.educative.io/answers/what-is-the-str-method-in-python
* GeeksforGeeks. (2023). Constructors in Python. GeeksforGeeks. https://www.geeksforgeeks.org/constructors-in-python/
* uniwebsidad. (n.d.). 14.4. Métodos especiales (Algoritmos de Programación con Python). Uniwebsidad. https://uniwebsidad.com/libros/algoritmos-python/capitulo-14/metodos-especiales#:~:text=Un%20m%C3%A9todo%20para%20mostrar%20objetos%20Para%20mostrar%20objetos%2C,El%20m%C3%A9todo%20__str__%20tiene%20un%20solo%20par%C3%A1metro%2C%20self.
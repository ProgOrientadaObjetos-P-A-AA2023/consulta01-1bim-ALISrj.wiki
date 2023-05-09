# **Clases**


![image](https://user-images.githubusercontent.com/115765816/236960853-10e99459-e95c-41cc-9f24-c1f342b6c1de.png)

> **Python es un lenguaje orientado a objetos, es decir que cuando asignamos valores o creamos variables, estamos creando objetos a partir de modelos de datos ya predefinidos por python.**
> **Estos modelos de datos son clases, podemos crear nuestras propias clases, las cuales funcionan como moldes, para crear objetos. Una clase es una entidad que define una serie de atributos que determinan un estado (datos) y un comportamiento, operaciones sobre los datos que modifican su estado(métodos).**
> **Así es como se ve una clase en Python:**
      
![image](https://user-images.githubusercontent.com/115765816/236967609-e47c1aeb-24a5-4199-a383-70d816451c33.png)

¿Qué son los Atributos?

Los atributos no son más que variables, que pertenecen a un objeto.

¿Qué son los atributos de Clase?

Son atributos que se digitan en una clase con un valor por defecto, para que al momento de crear un objetos, todos estos objetos, tengan el mismo valor por defecto, en el caso del ejemplo, todos los coches que creemos, tendrán 4 puertas y 4 ruedas y estarán apagados, esto no significa que no podamos cambiar su valor después.

![image](https://user-images.githubusercontent.com/115765816/236967648-e596a2bf-d2c4-4182-b2d1-36af22835e2a.png)

¿Qué son los métodos?

Al igual que los atributos son variables que pertenecen a un objeto, los métodos son funciones que pertenecen a un objeto. Los métodos se digitan en la clase y al crear objetos nos permiten configurar un comportamiento de los objetos creados según el contexto, en el ejemplo los comportamientos que tienen nuestros coches son encenderse o apagarse.

![image](https://user-images.githubusercontent.com/115765816/236967677-61d1ecd5-40ef-4ee2-acb8-b201486d6cb9.png)

Existe una palabra importante que reciben los métodos en el ejemplo, la palabra "self" este palabra hace referencia a los propios atributos del objeto, si no incluimos esta palabra y digitamos `encendido = True` estaríamos creando una variable llamada "encendido", con self, cuando el objeto llama al método le dice cambia mí mismo atributo encendido y asígnale tal valor.

Modificadores de acceso:
Python usa el símbolo ‘_’ para determinar el control de acceso para un miembro de datos específico o una función miembro de una clase. Los especificadores de acceso en Python tienen un papel importante que desempeñar en la protección de los datos contra el acceso no autorizado y en la prevención de su explotación.
Una clase en Python tiene tres tipos de modificadores de acceso:

* Modificador de acceso público = ruedas = 4
* Modificador de acceso protegido = _ruedas = 4
* Modificador de acceso privado = __ruedas = = 4

En Python, cuando un atributo es privado, no significa que esté totalmente restringido acceder el valor de la variable, al declarar una atributo privado, acceder al atributo fuera de la clase es permitido, pero queda a total responsabilidad del programador, usualmente si vemos código de alguien más y tiene atributos "privados" debemos tomar en cuenta que, la persona que desarrolló el código decidió que el atributo debe ser privado, y nosotros debemos tratarlo como tal.

En resumen:
Una clase es una plantilla genérica de un objeto. La clase proporciona variables iniciales de estado (donde se guardan los atributos) e implementaciones de comportamiento (métodos)


Fuentes bibliográficas:
* Guzman, H. C. (n.d.). Atributos y métodos | Curso de Python | Hektor Profe. https://docs.hektorprofe.net/python/programacion-orientada-a-objetos/atributos-y-metodos/

* J2logo. (2022, January 16). Programación orientada a objetos (POO) en Python. J2LOGO. https://j2logo.com/python/tutorial/programacion-orientada-a-objetos/#poo-python
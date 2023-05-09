# **OBJETOS EN PYTHON**

_Un objeto representa una instancia única de alguna clase(a través de los valores de sus atributos) e interactúa con otros objetos (o consigo mismo) a través de sus métodos. Cuando creamos un objeto, dentro de él existirán todos los atributos y métodos de la clase con la que fue creado un objeto consta de:_

* Estado: Está representado por los atributos de un objeto. También refleja las propiedades de un objeto.
* Comportamiento: Está representado por los métodos de un objeto. También refleja la respuesta de un objeto a otros objetos.
* Identidad: Da un nombre único a un objeto y permite que un objeto interactúe con otros objetos.

***
**Un Objeto en python se ve así**:

![image](https://user-images.githubusercontent.com/115765816/236973587-eb0368ba-d54e-433b-8afd-b7793f98aa7f.png)
***
**Ahora podemos hacer referencia a sus atributos `.` así: `car1.puertas`:**

![image](https://user-images.githubusercontent.com/115765816/236977609-6a4cc335-7a23-4ec7-ae91-727abc9e08ae.png)
![image](https://user-images.githubusercontent.com/115765816/236977656-f7346b23-efee-4579-b0c7-e3dd3e8b4cf2.png)

**También podemos hacer referencia a sus métodos `.` así: `car1.encender`:**

![image](https://user-images.githubusercontent.com/115765816/236977903-7d67eaa9-4589-4ba4-9656-bfaff996d313.png)
![image](https://user-images.githubusercontent.com/115765816/236977919-8ee155b7-e06a-400a-9776-6d55528ec2e3.png)

**Podemos saber de que clase viene un objeto con type():**

![image](https://user-images.githubusercontent.com/115765816/236979219-46d9402f-cae3-4171-95ac-068a61f931c3.png)
![image](https://user-images.githubusercontent.com/115765816/236979237-fcc5cf70-3bc1-4d0a-b081-c92db389f381.png)
***
**Modificadores de acceso:**

Python usa el símbolo ‘_’ para determinar el control de acceso para un miembro de datos específico o una función miembro de una clase. Los especificadores de acceso en Python tienen un papel importante que desempeñar en la protección de los datos contra el acceso no autorizado y en la prevención de su explotación.
Una clase en Python tiene tres tipos de modificadores de acceso:

* Modificador de acceso público = ruedas = 4
* Modificador de acceso protegido = _ruedas = 4
* Modificador de acceso privado = __ruedas = = 4

En Python, cuando un atributo es privado, no significa que esté totalmente restringido acceder el valor de la variable, al declarar una atributo privado, acceder al atributo fuera de la clase es permitido, pero queda a total responsabilidad del programador, usualmente si vemos código de alguien más y tiene atributos "privados" debemos tomar en cuenta que, la persona que desarrolló el código decidió que el atributo debe ser privado, y nosotros debemos tratarlo como tal.
***
Referencias Bibliográficas:
* Objetos y Clases - Aprende Python. (n.d.). Aprende Python. https://aprendepython.es/core/modularity/oop/
* Greyrat, R. (2022, July 5). Modificadores de acceso en Python: público, privado y protegido – Barcelona Geeks. https://barcelonageeks.com/modificadores-de-acceso-en-python-publico-privado-y-protegido/
* GeeksforGeeks. (2023). Python Classes and Objects. GeeksforGeeks. https://www.geeksforgeeks.org/python-classes-and-objects/

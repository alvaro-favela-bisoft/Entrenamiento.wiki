## Tipo de Datos.

Los tipos de datos que representan números enteros se expresan con una cantidad determinada de bits. Para los núemros sin signo, el rango va de 0 a 2ⁿ⁻¹, y para los números con signo, de -2ⁿ⁻¹ a 2ⁿ⁻¹ - 1. Por lo tanto, si el tipo de dato tiene un tamaño de 8 bits, como el tipo de dato sbyte, podemos representar su rango de la siguiente manera: de -2⁷ a 2⁷⁻¹ = > de -128 a 127.

En la tabla nos muestra diferentes tipos de datos que representan números enteros:

<img width="506" height="178" alt="image" src="https://github.com/user-attachments/assets/a3f5d7ad-9a85-4ccb-a93c-8f5fdd33c575" />

Los que contienen la letra u que aparece delante del tipo indica que ese tipo puede contener números negativos; es un tipo sin signo.

Tambien tenemos de tipo flotante:

<img width="509" height="78" alt="image" src="https://github.com/user-attachments/assets/e30377a1-ea90-408a-b1ff-d05ac360f0f7" />

Y tambien tipos de datos más basicos como char y bool:

<img width="504" height="53" alt="image" src="https://github.com/user-attachments/assets/35733e0e-c586-4ff7-ab9b-e94d9c18eae2" />

## Variables

Una variable es el nombre de una ubicación de memoria donde la aplicación almacena valores.

Debemos crear nuestras variables siguiendo los siguientes ejemplos:

* nombre del estudiante
* sujeto
* jornada laboral

Los ejemplos incorrectos serían

* Nombre del estudiante
* jornada laboral
* 1er lugar

C# es un lenguaje sensible a mayúsculas y minúsculas, por lo que studentName no es lo mismo que StudentName.

Pero si por alguna razón queremos nombrar nuestra variable con una palabra clave, para evitar conflictos, podemos usar el @ delante del nombre ejemplo:

```csharp
int @int; //valid
string @return; //valid
decimal decimal; //not valid
```

## Tipo de valor y referencia

En C#, las variables se dividen en dos categorías: de tipo **valor** y de tipo **referencia**. La diferencia radica en que las variables de tipo valor almacenan sus valores en sus propias ubicaciones de memoria, mientras que la ubicación de memoria para las variables de tipo referencia solo contiene la dirección a la ubicación de memoria dinámica donde se almacena el valor.

Un ejemplo gráfico seria:

Tipo valor:

<img width="481" height="145" alt="image" src="https://github.com/user-attachments/assets/bd4a9088-f496-4b77-b62d-47c0090afd67" />

Tipo Referencia:

<img width="528" height="167" alt="image" src="https://github.com/user-attachments/assets/f814aa83-1435-4881-a335-347a6e4c9ade" />

## Declaraciones y expresiones de variables en C#

Debemos declarar nuestras variables de la siguiente manera:

`<data type> <variable name> ;  or <data type> <variable name>, <variable name>...;`

Algunos ejemplos serían:

```csharp
class Program
{
    static void Main(string[] args)
    {
        int age;
        double temperature, change;
        Student student;
    }
}
```

Con la simple declaración no podemos asignar un valor a una variable de tipo valor. Para ello, necesitamos usar expresiones adicionales:

`<data type> <variable name> = <expression> ;`

Un ejemplo sería:

```csharp
class Program
{
    static void Main(string[] args)
    {
        int x = 5;
        int y = 145 + x;
        char p = 'p';
        p = 'A';
    }
}
```

Para agregar valor a la variable tipo referencia, necesitamos usar la palabra clave `new` en la parte de la expresión (string es una excepción a esta regla):

```csharp
class Program
{
    static void Main(string[] args)
    {
        Student student = new Student("John", 25);
    }
}
```
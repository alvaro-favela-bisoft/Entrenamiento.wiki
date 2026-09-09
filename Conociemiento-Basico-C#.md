# Tipo de Datos.

Los tipos de datos que representan números enteros se expresan con una cantidad determinada de bits. Para los núemros sin signo, el rango va de `0` a `2ⁿ⁻¹`, y para los números con signo, de `-2ⁿ⁻¹` a `2ⁿ⁻¹ - 1`. Por lo tanto, si el tipo de dato tiene un tamaño de 8 bits, como el tipo de dato sbyte, podemos representar su rango de la siguiente manera: de `-2⁷` a `2⁷⁻¹ = >` de `-128` a `127`.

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

Pero si por alguna razón queremos nombrar nuestra variable con una palabra clave, para evitar conflictos, podemos usar el `@` delante del nombre ejemplo:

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

# Tipos de Operadores en C#

Existen muchos operadores diferentes pero los operadores más utilizados son:

* Aritmética: `+`, `-`, `*`, `/`, `%`
* Relacional: `==`, `!=`, `<`, `<=`, `>`, `>=`
* Lógico: `!`, `&&`, `||`
* Incremento/Decremento: `++`, `--`

## Operadores Aritméticos

Los operadores aritméticos están definidos para todos los tipos de datos numericós e incluyen +, -, * y / para las operaciones aritméticas binarias básicas (suma, resta, multiplicación y división), y % para el resto de la división.

El operador `+` tiene un comportamiento diferente para números y cadenas de texto. Cuando se usa con números, la expresión 5+5 da como resultado 10, pero cuando se usa con cadenas de texto, la expresión "5" + "5" da como resultado "55", que es una concatenación de cadenas, no una suma.

## Operadores relacionales

Todos los operadores relacionales devuelven un resultado verdadero o falso. Se utilizan para comparar expresiones o variables a ambos lados del operador. Estos operadores tienen menor prioridad que los aritméticos. En el ejemplo: `x*a-8*b > y+5*z;`, primero se realiza el cálculo del lado izquierdo del operador mayor que, seguido del cálculo del lado derecho, y luego se comparan.

Para variables de **tipo valor** y cadenas de caracteres, el operador de igualdad `(==)` devuelve falso. Sin embargo, si las variables son de **tipo referencia**, el operador `==` devuelve verdadero solo si hacen referencia a la misma ubicación de memoria; de lo contrario, devuelve falso.

Un ejemplo sería:

```csharp
class Program
{
    static void Main(string[] args)
    {
        int a = 15;
        int b = 15;
        string s1 = "This is a string";
        string s2 = "This is a string";
        var student1 = new Student("John", 25);
        var student2 = new Student("John", 25);
        Console.WriteLine(a == b); // true
        Console.WriteLine(s1 == s2); // true
        Console.WriteLine(student1 == student2); // false
    }
}
```

Podemos ver que ambas variables `a` y `b` son iguales, al igual que  `s1` y `s2`.

Sin embargo, `student1` y `student2` no son iguales ya que se refieren a diferentes ubicaciones de memoria. Si creamos otra variables del tipo Student y le asignamos el valor de `student1`, el `==` operador devolverá `true`:

```csharp
var student1 = new Student("John", 25);
var student2 = new Student("John", 25);
var student3 = student1;
Console.WriteLine(student1 == student3); // true
```

## Operadores Lógicos

Los operadores lógicos `&&`(y) y `||`(o)  sirven para conectar valores lógicos. Una expresión `<expression1>&&<expression2>` es verdadera solo si ambas expresiones son falsas; de lo contrario, es verdadera.

El `!` operador de negación niega el valor lógico sobre el que se aplica. Tiene la máxima prioridad de toso los operadores mencionados. Por lo tanto, la expresión `!logicalValue` será falsa solo si el valor lógico es verdadero, y viceversa.

Un ejemplo:

```csharp
class Program
{
    static void Main(string[] args)
    {
        int a = 14;
        int b = 30;
        int c = 20;

        if(a < b && a < c)
        {
            Console.WriteLine($"min number is {a}");
        }

        if(a < b || a < c)
        {
            Console.WriteLine("The a variable is smaller then b or c");
        }

        if(!(a > b))
        {
            Console.WriteLine("a is less than b");
        }
    }
}
```

## Operadores de incremento y decremento

Podemos usar operadores que incrementan y decrementan el valor de la variable en 1. Estos operadores son `++` y `--`, y son muy útiles en muchos casos. Por lo tanto, la mejor manera de escribir este código es:

```csharp
static void Main(string[] args)
{
     int a = 15;
     a = a + 1; //now it is 16
}
```

Sería:

```csharp
static void Main(string[] args)
{
    int a = 15;
    a++; //now it is 16
}
```

Lo mismo se aplica al `--` operador.

Estos dos operadores tienen las notaciones de prefijo: `--variable`, `++variable` y las notaciones de sufijo: `variable--`, `variable++`. Aunque ambas notaciones cambiarán el valor en 1, el resultado será diferente.

Un ejemplo práctico sería:

```csharp
class Program
{
    static void Main(string[] args)
    {
        int a = 15;
        int b = --a;

        int c = 20;
        int d = c--;

        Console.WriteLine(a); // 14
        Console.WriteLine(b); // 14
        Console.WriteLine(c); // 19
        Console.WriteLine(d); // 20
    }
}
```

Lo que podemos observar es que la notación prefija `a` primero decrementa el valor de la variable y luego le asigna ese valor `b`. Pero la expresión con notación sufija es diferente. Primero `c` se le asigna el valor a la `d` variable y luego se le decrementa en 1.

```csharp
class Program
{
    static void Main(string[] args)
    {
        int a = 15;
        int b = ++a;

        int c = 20;
        int d = c++;

        Console.WriteLine(a); // 16
        Console.WriteLine(b); // 16
        Console.WriteLine(c); // 21
        Console.WriteLine(d); // 20
    }
}
```

# Conversión de Tipos

## Conversión implícita

Se pueden interpretar diferentes tipos de datos. Por ejemplo, el número 74 se puede interpretar como un entero, pero también como un número decimal `(74,0)`. Hay dos situaciones en las que se aplica la conversión implícita.

La primera es cuando calculamos una expresión. El compilador adapta autómaticamente los tipos de datos que usamos en esa expresión:

```csharp
class Program
{
    static void Main(string[] args)
    {
        double b = 12.45;
        int x = 10;
        b = b + x;
    }
}
```

Aquí la `b` variabel es de tipo double y `x` es de tipo int. En la expresión `b + x`, el compilador convierte implicitamente `x` de int a double y luego asigna resultado a la variable `b`.

La segunda situación para la conversión es cuando el compilador almacena el resultado en una variable:

```csharp
class Program
{
    static void Main(string[] args)
    {
        int y = 20;
        int x = 10;
        double b;
        b = y / x;
    }
}
```

<img width="406" height="60" alt="image" src="https://github.com/user-attachments/assets/d1525047-e308-49b9-af8a-8c44cd44c143" />

En el ejemplo, vemos que tanto `x` como `y` son de tipo int, pero el resultado es de tipo double.

Ahora veamos este ejemplo:

```csharp
int x = 21;
int y = 5

double b = x/y;
```

¿Que valor crees que este almacenado en la variable `b`?

"El resultado es 4,2" no es correcta. Por supuesto, ahora surge la pregunta: "¿Pero por qué?".

El compilador calcula primero la expresion del lado derecho y solo después convierte el resultado a un valor de tipo double. Por lo tanto, la expresión del lado derecho `x/y` consta de números enteros; en este ejemplo, es 4 (el valor está truncado). Después de ese cálculo, el compilador convierte el resultado a un valor de tipo double y asigna el valor a la variable b:

```csharp
class Program
{
    static void Main(string[] args)
    {
        int y = 5;
        int x = 21;
        double b = x / y;
    }
}
```

<img width="516" height="84" alt="image" src="https://github.com/user-attachments/assets/f57156e3-83f0-4db0-9067-914e593ae2a3" />

Podemos solucionar esto si queremos, utilizando la conversión explícita en cualquiera `x` de las `y` variables en la expresión.

## Conversión explícita

Para la converión explícita, necitamos escribir código adicional para convertir un tipo en otro. Tenemos dos maneras diferentes: usando un operador de conversión o usando la `Convert` clase.

Veamos el siguiente ejemlo:

<img width="684" height="203" alt="image" src="https://github.com/user-attachments/assets/b138856b-44d0-4b69-8148-9065c1cc3e9c" />

El compilador se queja de una conversión no válida. Lo que nos falta aquí es el operador de conversión, así que vamos a usarlo:

```csharp
class Program
{
    static void Main(string[] args)
    {
        int a;
        double b = 10.7;

        a = (int)b;
    }
}
```

<img width="397" height="81" alt="image" src="https://github.com/user-attachments/assets/7f489779-d410-4b7d-9f18-351f3967dba6" />

Mediante la `(int)` conversión de tipos, podemos convertir nuestros tipos de datos de forma segura y el compilador lo aprueba. Sin embargo, el resultado no es el esperado. Aun así, es el resultado correcto. Es fundamental compreder que el operador de conversión puede reducir el tamaño mayor a uno con un rango menor, como por ejemplo al convertir un tipo de doble precisión a un entero.

Ahora podemos aplicar el operador de conversión a nuestro ejemplo de la parte de Conversión Implícita para obtener el resultado correcto:

```csharp
class Program
{
    static void Main(string[] args)
    {
        int x = 21;
        int y = 5;

        double b = (double)x / y;
    }
}
```

El resultado va ser 4.2

## Uso de la clase Convert

Podemos usar la clase Convert con sus métodos estáticos para convertir explícitamente un tipo base en otro tipo base:

```csharp
class Program
{
    static void Main(string[] args)
    {
        int a = 15;
        string s = a; // this is not allowed

        int c = 15;
        string s1 = Convert.ToString(c); 
        //or
        string s2 = c.ToString();

    }
}
```

# Estructuras lineales en C# con entradas e impresión de resultados.

## Imprimir la suma de dos valores enteros usando estructuras lineales

Primero haremos una aplicación que imprimia la suma de 2 valores enteros donde el usuario introduzca en la ventana de la consola.

Vamos a crear la aplicación de consola y nombrarla `SumGenerator`. Luego, escribamos este código dentro el `Main`:

```csharp
namespace SumGenerator
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Write the first integer:");
            int first = Convert.ToInt32(Console.ReadLine());

            Console.WriteLine("Write the second integer:");
            int second = Convert.ToInt32(Console.ReadLine());

            int result = first + second;
            Console.WriteLine($"The result is {result}");

            Console.ReadKey();
        }
    }
}
```

Con esta `Console.WriteLine()` instrucción, mostramos el mensaje en la consola y pasamos a la siguiente línea. La `Console.ReadLine()` intrucción leerá nuestra entrada, pero es de tipo cadena y necesitamos un entero. Por lo tanto, debemos convertirla con la `Convert.ToInt32()` intrucción. Finalmente, calculamos la suma y la imprimimos. La `Console.ReadKey()` intrucción está aquí solo para mantener abierta la consola.

Iniciamos la aplicación e introduzcamos dos números enteros:

```csharp
Write the first integer:
5
Write the second integer:
The result is 33
```

## Uso de entradas (nombre y apellido) e impresión del nombre completo con estructuras lineales

Escribiremos una aplicación que, para dos entradas proporcionadas (nombre y apellido), imprima el nombre completo en un formato: nombre<espacio>apellido.

```csharp
namespace FullNameGenerator
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("What is your first name:");
            string name = Console.ReadLine();

            Console.WriteLine("What is your last name:");
            string lastName = Console.ReadLine();

            string fullName = name + " " + lastName;
            Console.WriteLine($"Your full name is: {fullName}");

            Console.ReadKey();
        }
    }
}
```

# Trabajar con cadenas de caracteres

El tipo de cadena representa una matriz de caracteres, y su longitud está determinada por la la `Length` propiedad. Todas las posiciones de los caracteres dentro de esa cadena se enumera desde 0 hasta Longitud-1. C# nos proporciona muchos métodos diferentes para trabajar con cadenas y vamos a examinar los que se utilizan con mayor frecuencia.

## Métodos Substring, IndexOf y LastIndexOf para cadenas de caracteres

**Substring(int starIndex)** es el método que devuelve una parte de la cadena desde `startIndex` el principio hasta el final de la misma.

**Substring(int startIndex, int length) es el método que devuelve una parte de la cadena con una longitud definida `startIndex`.

En la práctica seria:

```csharp
class Program
{
    static void Main(string[] args)
    {
        string testString = "this is some string to use it for our example.";

        string partWithoutLength = testString.Substring(10);
        string partWithLength = testString.Substring(5, 10);

        Console.WriteLine(partWithoutLength);
        Console.WriteLine(partWithLength);

        Console.ReadKey();
    }
}
```

**IndexOf()** es el método que devuelve la posición entera de la primera aparición del carácter o de una cadena dentro de la cadena seleccionada. Si ese valor no existe, el método devolverá -1.


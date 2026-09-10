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

Existen diferentes sobrecargas de este método: `IndexOf(char value)`, `IndexOf(string value)`, `IndexOf(char value, int startIndex)`, `IndexOf(string value, int startIndex)` etc. Si utilizamos este método con el `startIndex` parámetro, no buscaremos desde el principio de la cadena, sino desde esa posición hasta el final:

```csharp
int charPosition = testString.IndexOf('i');
int stringPosition = testString.IndexOf("some");
int charPosWithStartIndex = testString.IndexOf('s', 10);
int stringPosWithStartIndex = testString.IndexOf("some", 10);
```

**LastIndexOf()** es el método que devuelve la posición de la última aparición de un carácter o de un valor de cadena. Este método tiene las mismas sobrecargas que el `IndexOf` método:

```csharp
int lastPosition = testString.LastIndexOf('o');
int stringLastPosition = testString.LastIndexOf("is");
```

## Contiene, Comienza con, Termina con

**Contains(String value)** es el método que devuelve verdadero si una cadena contiene el valor; de lo contrario, devolverá falso:

```csharp
bool containsResult = testString.Contains("for");
```

**El método StartsWitch(string value)** devuelve verdadero si una cadena comienza con el valor; de lo contrario, devulve falso. En contraerse, el método **EndsWith(string value)** devulve verdadero si una cadena termina con el valor; de lo contrario, devulve falso.

```csharp
bool startsWithResult = testString.StartsWith("bad");
bool endsWithResult = testString.EndsWith("example");
```

## Retirar, insertar

**El método Remove(int startIndex)** elimina caracteres de la cadena desde la `startIndex` posición hasta el final de la misma y devuelve la nueva cadena. Existe un método sobrecargado, **Remove(int startIndex, int count)**, que elimine un número especifíco de caracteres de la cadena desde la posición del índice inicial. Con el parámetro count, decidimos cuántos caracteres queremos eliminar.

```csharp
string loweredString = testString.Remove(10);
string loweredStringWithCount = testString.Remove(10, 9);
```

**El método Insert(int startIndex, string value)** insert el valor en la cadena desde la `startIndex` posición especificada y devulve una cadena modificada:

```csharp
string stringWithInsert = testString.Insert(13, "UPDATED ");
```

## ToLower, ToUpper

**La Funcion ToLower()** devuelve una nueva cadena con todas las letras en minusculas:

**ToUpper()** devuelve una nueva cadena con todas las letras en mayúscula:

```csharp
string upperCaseString = testString.ToUpper();
```

## Ejemplos de uso de métodos de cadena en C#

Creamos una aplicación que acepte como entrada el nombre y el apellido, separdos por espacios, y que luego imprima el nombre en una fila y el apellido en otra:

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("Enter your full name, blank space separated");
        string fullName = Console.ReadLine();

        int blankPosition = fullName.IndexOf(' ');
        string name = fullName.Substring(0, blankPosition);
        string lastName = fullName.Substring(blankPosition + 1);

        Console.WriteLine(name);
        Console.WriteLine(lastName);

        Console.ReadKey();
    }
}
```

En el segundo ejemplo crear una aplicación que acepte como entrada una oración y elimine la primera y la última palabra de esa oración:

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("Enter your sentence: ");

        string sentence = Console.ReadLine();

        int firstBlankPosition = sentence.IndexOf(' ');
            
        string withoutFirstWord = sentence.Remove(0, firstBlankPosition + 1);

        int lastBlankPosition = withoutFirstWord.LastIndexOf(' ');

        string withoutFirstAndLast = withoutFirstWord.Remove(lastBlankPosition);

        Console.WriteLine(withoutFirstAndLast);

        Console.ReadKey();
    }
}
```

Este es el resultado:

```csharp
Enter your sentence:
This is a new sentence with several words.
is a new sentence with several
```

# Condiciones en C# con sentencias If-Else y Switch-Case

## Condiciones básicas

Si queremos ejecutar alguna expresión pero solo si se cumple alguna condición, entonces necesitamos usar sentencias condicionales. Para crear dicha sentencia necesitamos usar `if` las `else` palabras clave:

```csharp
if (condition)
{
    < expression1 > ;
}
else
{
    < expression2 > ;
}
```

La condición es una expresión lógica que pueda resultar en verdadero o falso. Si es verdadero, se `<expression1>` ejecutará; de lo contrario, `<expression2>` se ejecutará. Después de cada expresión, debemos colocar el `;` signo.

Podemos ejecutar más expresiones si el condición es verdadera o falsa:

```csharp
if (condition)
{
    < expression1 > ;
    < expression2 > ;
}
else
{
    < expression3 > ;
    < expression4 > ;
}
```

Ejemplo 1: Crea una aplicación que determine el mayor de dos números enteros de entrada:

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("Enter the first number: ");
        int first = Convert.ToInt32(Console.ReadLine());
    
        Console.WriteLine("Enter the second number: ");
        int second = Convert.ToInt32(Console.ReadLine());

        if(first > second)
        {
            Console.WriteLine($"The greater number is {first}");
        }
        else
        {
            Console.WriteLine($"The greater number is {second}");
        }

       Console.ReadKey();
    }
} 
```

El resultado:

`Enter the first number:
92
Enter the second number:
36
The greater number is 92`

No es necesario utilizar únicamente `if` palabras `else` clave en las sentencias condicionales, podemos agregar otra condición agregando `else if` una parte de bloque:

```csharp
if(condition1)
{
    < expression 1 > ;
}
else if(condition 2)
{
    < expression 2 > ;
}
else if(condition n)
{
    <expression n>
}
else
{
    < expression k > ;
}
```

Ejemplo 2: Crea una aplicación que recibe como entrada cualquier cadena de texto y el color de la fuente (`r` para rojo, `g` para verde, `o` para otro). A continuación, debe imprimir esa cadena con el color seleccionado:

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("Enter your random string: ");
        string sentence = Console.ReadLine();

        Console.WriteLine("Choose your color: r for Red, g for Green, o for Other");
        char color = Convert.ToChar(Console.ReadLine());

        if(color == 'r')
        {
            Console.ForegroundColor = ConsoleColor.Red;
            Console.WriteLine(sentence);
        }
        else if(color == 'g')
        {
            Console.ForegroundColor = ConsoleColor.Green;
            Console.WriteLine(sentence);
        }
        else
        {
            Console.ForegroundColor = ConsoleColor.Blue;
            Console.WriteLine(sentence);
        }

        Console.ReadKey();
    }
}
```

<img width="445" height="74" alt="image" src="https://github.com/user-attachments/assets/fb8ed678-d2c4-4457-8062-ce1679000c0b" />

## Condiones anidadas en C#

En C#, podemos escribir una instrucción condicional dentro de otra intrucción condicional si ese es uno de los requisitos de nuestro proyecto. Por lo tanto, la sintaxis básica se ve así:

```csharp
if (condition)
{
    if (condition2)
    {
        < expression1 > ;
    }
    else
    {
        < expression2 > ;
    }
}
else
{
    < expression3 > ;
}
```

**
Aunque podemos crear sentencias condicionales anidadas, no las recomendamos demasiado, ya que darían lugar a una baja legibilidad.
**

Ejemplo 3: Crea una aplicación en la que el usuario ingrese un número entre 1 y 100. Si el número es menor que 50, nuestra aplicación mostrará una multiplicación por 5. Pero si el número es mayor que 50, para números impares, una multiplición por 3.

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("Enter your number: ");
        int number = Convert.ToInt32(Console.ReadLine());

        if (number > 50)
        {
            if(number % 2 == 0) //reminder in division with two for even numbers is always a zero.
            {
                Console.WriteLine(number * 2);
            }
            else
            {
                Console.WriteLine(number * 3);
            }
        }
        else
        {
            Console.WriteLine(number * 5);
        }

         Console.ReadKey();
    }
}
```

El resultado:

`Enter your number:
68
136`

## Sentencias Switch-case

En una situación donde necesitamos más de una o dos condiciones para ejecutar alguna expresión, usar ramificaciones múltiples podría ser una ventaja. Para usar ramificaciones múltiples en C#, necesitamos usar `switch` las `case` palabras clave:

```csharp
switch (expression)
{
    case value1:
       <expression 1> ;
       break;
    case value2:
       <expression 2> ;
       break;
    default:
       < expression3>;
       break;
}
```

Ejemplo 4: Crea una aplicación que acepte el número de mes como entrada e imprima el número de días de ese mes:

```csharp
static void Main(string[] args)
{
    Console.WriteLine("Enter the month number from 1 to 12");
    int month = Convert.ToInt32(Console.ReadLine());

    switch (month)
    {
        case 1: case 3: case 5:
        case 7: case 8:
        case 10: case 12:
           Console.WriteLine("Number of days is 31");
            break;
        case 4: case 6:
        case 9: case 11:
            Console.WriteLine("Number of days is 30");
            break;
        case 2:
            Console.WriteLine("Number of days is 28 or 29");
            break;
        default:
            Console.WriteLine("Your number is not between 1 and 12");
            break;
    }

    Console.ReadKey();
}
```

El resultado:

`Enter the month number form 1 to 12
9
Number of days is 30`

# Bucles While, For y Do-While

## Bucle While

El bucle While es un bucle con una precondición. Esto significa que primero verificamos una condición y luego, si la condicion es verdadera, ejecutamos nuestra expresión:

```csharp
while(condition)
{
   < expression > ;
}
```

Ejemplo 1: Creamos una aplicación que calcule la suma de todos los números desde n hasta m (entradas proporcionadas por el usuario):

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("Enter the integer n number:");
        int n = Convert.ToInt32(Console.ReadLine());

        Console.WriteLine("Enter the integer m number");
        int m = Convert.ToInt32(Console.ReadLine());

        int sum = 0;

        while(n <= m)
        {
            sum += n;
            n++;
        }

        Console.WriteLine($"Sum from n to m is {sum}");
        Console.ReadKey();
    }
}
```

El resultado es 
`Enter the integer n number:
5
Enter the integer m number
25
Sum from n to m is 315`

Vamos a explicar el código anterior.

Dado que calculamos la suma de todos los números desde "n" hasta "m", necesitamos una variable para almacenar ese valor. Esta variable debe inicializarse con un cero. De lo contrario, nuestra aplicación no se compilará correctamente, ya que la variable de suma no estará asignada.

En un bucle while, recorremos todos los números desde `n` hasta `m` y sumamos cada número a la variable suma. Usamos esta expresión: `sum += n;` que es una forma más corta de  `sum = sum + n;`

Finalmente, necesitamos incrementar la `n` variable en 1. Sin eso, tendríamos un bucle infinito porque el valor de la `n` variable siempre sería menor el valor de la `m` variable.

Debemos usar bucles while cuando el número de iteraciones es incierto. Esto significa que podríamos repetir la iteración hasta que se cumpla alguna condición, pero no sabemos cuántas iteraciones serían necesarias para que se cumpla dicha condición.

## Bucle for

El bucle for es otro tipo de bucle con una precondición. Usamos la siguiente sintaxis para escribirlo en C#:

```csharp
for (initialization; condition; progression;)
{
    <loop body > ;
}
```

La inicialización se realiza al inicio del bucle para asignar un valor a la variable. La condición determinada cuándo finaliza el bucle. La progresión consiste en incrementar o decrementar la variable inicializada. EL cuerpo del bucle contiene todas las expresiones que se ejecutarán mientras la condición sea verdadera.

Es importante saber el orden de ejecución es: Inicialización, Condición, Cuerpo del bucle, Progresión.

Ejemplo 1: Creamos una aplicación que calcule la suma de todos los números desde n hasta m (entradas proporcionadas por el usuario):

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("Enter the integer n number:");
        int n = Convert.ToInt32(Console.ReadLine());

        Console.WriteLine("Enter the integer m number");
        int m = Convert.ToInt32(Console.ReadLine());

        int sum = 0;

        for(int i = n; i <= m; i++)
        {
            sum += i;
        }

        Console.WriteLine($"Sum from n to m is {sum}");

        Console.ReadKey();

    }
}
```

El resultado es:

`Enter the integer n number:
98
Enter the integer m number:
327
Sum from n to m is 48875`

Ejemplo 2: Creamos una aplicación que imprima todos los números enteros desde n hasta 1:

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("Enter number n that is greater than 1: ");
        int n = Convert.ToInt32(Console.ReadLine());

        for (int i = n; i >= 1; i--)
        {
            Console.WriteLine(i);
        }

        Console.ReadKey();
    }
}
```

resultado:

`Enter number n that is greater than 1:
10
10
9
8
7
6
5
4
3
2
1`

Debemos usar bucles for cuando sabemos cuántas iteraciones vamor a realizar. Esto significa que podamos iterar sobre todos los elementos de una colección o que tenemos un punto final para las iteraciones.

## Bucle Do While

El bucle do-while es un bucle postcondición. Esto significa que el cuerpo se ejecuta primero y la condición comprueba después. Es totalmente opuesto a los ejemplos de bucles anteriores.

Analicemos la implementación de este bucle:

```csharp
do
{
    < expression > ;
} while (condition);
```

Ejemplo 1: Creamos una aplicación que calcule la suma de todos los números desde n hasta m (entradas proporcionadas por el usuario):

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("Enter the integer n number:");
        int n = Convert.ToInt32(Console.ReadLine());

        Console.WriteLine("Enter the integer m number");
        int m = Convert.ToInt32(Console.ReadLine());

        int sum = 0;

        do
        {
            sum += n;
            n++;
        } while (n <= m);

        Console.WriteLine($"The sum from n to m is {sum}");
        Console.ReadKey();
    }
}
```

Resultado:

`Enter the integer n number:
24
Enter the integer m number:
38
The sum from n to m is 465`

Ejemplo 2: Crea una aplicación que imprima la suma de todos los números pares hasta n:

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("Enter the upper border number n: ");
        int n = Convert.ToInt32(Console.ReadLine());

        int sum = 2;
        int startingNumber = 4;

        do
        {
            sum += startingNumber;
            startingNumber += 2;
        }while (startingNumber <= n);

        Console.WriteLine($"Sum of all the even numbers to n is {sum}");
        Console.ReadKey();
    }
}
```

Resultado:

`Enter the upper border number n:
10
Sum of all the even numbers to n is 30`

# Manejo de Excepciones

## ¿Que es una excepción?

Una excepción es un **comportamiento inesperado que pueda interrunpir la ejecución de nuestro programa**. Las excepciones comunes incluyen entradas no válidas, divisiónes por cero y errores de archivo no encontrado.

El manejo de excepciones de C# se difine mediante cuatro palabras clave: `try`, `catch`, `finally`, y `throw`. Usamos estas palabras clave en nuestro código para manejar cualquier excepción que pueda ocurrir durante la ejecución.

Echemos un vistazo a las palabras clave para el manejo de excepciones:

<img width="512" height="407" alt="image" src="https://github.com/user-attachments/assets/77bff3db-c688-42e5-a69c-bb3c8a655ed2" />

## Configuración del proyecto de manejo de excepciones

Vamor a crear una aplicación sencilla. El objetivo de nuestro proyecto es recuperar un usuario de nuestra base de datos.

```csharp
public class User
{
    public int Id { get; set; }
    public required string Name { get; set; }
}
```

Entonces necesitamos crear una `GetUserResult` clase:

```csharp
public class GetUserResult
{
    public bool IsSuccessful { get; set; }
    public string? ErrorMessage { get; set; }
    public User? User { get; set; }

    public static GetUserResult Success(User user)
    {
        return new GetUserResult
        {
            User = user,
            IsSuccessful = true,
        };
    }

    public static GetUserResult Error(string errorMessage)
    {
        return new GetUserResult
        {
            ErrorMessage = errorMessage
        };
    }
}
```

A continueción, vamos a crear una `UserService` clase que gestiones la búsqueda de usuarios:

```csharp
public class UserService
{
    private readonly List<User> _users = new()
    {
        new User { Id = 1, Name = "Code Maze"},
        new User { Id = 2, Name = "John Doe"}
    };

    public User GetById(int id)
    {
        var user = _users.First(x => x.Id == id);

        return user;
    }
}
```

Ahora, veamos una aplicación de ejemplo:

```csharp
var userService = new UserService();
var user = userService.GetById(id);
Console.WriteLine($"Got user with ID: {user.Id}");

return GetUserResult.Success(user);
```

Sin embargo, por muy sencillo que parezca este código, hay muchos factores que podrían provocasr fallos en nuestra aplicación. Debemos asegurarnos de que la búsqueda de usuarios no se bloquee, independientemente de lo que ocurra durante la ejecución.

En C#, logramos esto utilizando los `try-catch`:

El `try` bloque es la sección de codigo **donde podrían ocurrir excepciones**. Cuando se produce una excepción en esta sección, se ejecuta el bloque catch correspondiente. El bloque catch que se ejecuta depende del tipo de excepción que se haya produciodo.

Para **manejar las excepciones que puedan producirse en el** `try` **bloque**, `catch` se utiliza un bloque. El `catch` bloque es la parte que **se ejecuta cuando se produce una excepción en el bloque try correspondiente**.

## Un único bloque Try-Catch para el manejo de excepciones

La unidad de manejo de excepciones más básica es el `try-catch` bloque que consta de un solo `try` bloque `catch`.

Esto suele utilizar cuando necesitamos gestionar todas las excepciones que se produzcan en una parte específica de nuestro código, independientemente del tipo de excepción que se encuentre.

En C#, podemos implementar el manejo de excepciones utilizando el `try-catch` bloque:

```csharp
var userService = new UserService();

try
{
    var user = userService.Get(id);
    Console.WriteLine($"Got user with ID: {user.Id}");

    return GetUserResult.Success(user);
}
catch (Exception ex)
{
    Console.WriteLine("An Unexpected Error has occurred.");
    throw;
}
```

Aquí, envolvemos el código en un `try` bloque precedido por otro `catch` bloque que **maneja todas las excepciones que puedan ocurrir** en dicho `try` bloque.

## Bloques Try-Catch anidados para el manejo de excepciones

En otros casos, podríamos necesitar **diferentes niveles de manejo de excepciones.**  En tales casos, podemos usar `try-catch` bloques anidados, donde el `try-catch` bloque interno **maneja excepciones específicas** `try-catch`, mientras que el bloque externo **se ocupade las excepciones generales**.

Sin embargo, debemos **evitar el uso excesivo de bloques try-catch anidados**, ya que dificulta la lectura y el mantenimiento del código.

Primero, necesitamos extender la `UserService` clase para introducir un método que podría causar una excepción:

```csharp
public class UserService
{
    private readonly List<User> _users = new()
    {
        new User { Id = 1, Name = "Code Maze"},
        new User { Id = 2, Name = "John Doe"}
    };

    public User GetById(int id)
    {
        ValidateID(id);

        var user = _users.First(x => x.Id == id);

        return user;
    }

    private static void ValidateID(int id)
    {
        if (id <= 0 || id >= 1000)
            throw new ArgumentException();
    }
}
```

Aquí, agregamos un `ValidateID()` método que lanzará una excepción `ArgumentException` si el `id` argumento que proporcionamos está fuera de los limites.

Entonces necesitamos actualizar nuestra aplicación de ejemplo para que maneje lo siguiente `ArgumentException`: 

```csharp
var userService = new UserService();

try
{
    try
    {
        var user = userService.GetById(id);
        Console.WriteLine($"Got user with ID: {user.Id}");

        return GetUserResult.Success(user);
    }
    catch (ArgumentException)
    {
        return GetUserResult.Error("User Id should be between 1 and 1000.");
    }
}
catch (Exception)
{
    Console.WriteLine("An Unexpected Error has occurred.");
    throw;
}
```

Aquí, introducimos otro `try-catch` dentro del primero `try` para gestionar cualquier `ArgumentException` excepción que genere nuestro código. De esta forma, podemos gestionar los errores de manera especifíca según el tipo de excepción que se produzca.

## Múltiples bloques catch para el manejo de excepciones

En ocaciones, es posible que necesitemos **gestionar diferentes tipos de excepciones para el mismo** `try`. En tales casos, podemos usar varios `catch` dentro del mismo `try` y, a continuación, **añadir lógica específica para cada tipo de excepción.**

Vamos a actualizar nuestra aplicación de ejemplo para que devulva un mensaje personalizado en caso de que `InvalidOperationException` se produzca una excepción durante la ejecución:

```csharp
var userService = new UserService();

try
{
    try
    {
        var user = userService.GetById(id);
        Console.WriteLine($"Got user with ID: {user.Id}");

        return GetUserResult.Success(user);
    }
    catch (ArgumentException)
    {
        return GetUserResult.Error("User Id should be between 1 and 1000.");
    }
    catch (InvalidOperationException)
    {
        return GetUserResult.Error("User not found.");
    }
}
catch (Exception)
{
    Console.WriteLine("An Unexpected Error has occurred.");
    throw;
}
```

Aquí, agregamos otro `catch` debajo del `try-catch` interno para manejar la excepción `InvalidOperationException`. Debemos **colocar los manejadores de excepciones específicos antes que los generales**; de lo contrario, el compilador mostrará un error.

## Bloque Try-Catch-Finally para el manejo de excepciones

Este `finally` **se ejecuta independientemente de si se ha producido una excepción o no**. En este bloque se **realizan las tareas de limpieza,** como **cerrar las conexiones a la base de datos , liberar recursos y garantizar que se ejecuten los procedimientos necesarios.**

En la mayoría de los casos, el `finally` se asocia a otro `try-catch` para que se ejecute al final de este `try` último, o al final del bloque catch si se produce una excepción. Consideremos que debemos borrar nuestra base de datos al finalizar la operación, independientemente de si se produce una excepción.

Primero, agreguemos un `Clear()` método a nuestra `UserService` clase:

```csharp
public class UserService
{
    private readonly List<User> _users = new()
    {
        new User { Id = 1, Name = "Code Maze"},
        new User { Id = 2, Name = "John Doe"}
    };

    public User GetById(int id)
    {
        ValidateID(id);

        var user = _users.First(x => x.Id == id);

        return user;
    }

    private static void ValidateID(int id)
    {
        if (id <= 0 || id > 1000)
            throw new ArgumentException();
    }

    public void Clear() => _users.Clear();
}
```

Implementamos un `Clear()` método para restablecer el `_users` campo que contiene nuestro datos.

A continuación, en nuestra aplicación de ejemplo, agreguemos un `finally`:

```csharp
var userService = new UserService();

try
{
    var user = userService.GetById(id);
    Console.WriteLine($"Got user with ID: {user.Id}");

    return GetUserResult.Success(user);
}
catch (Exception)
{
    Console.WriteLine("An Unexpected Error has occurred.");
    throw;
}
finally
{
    userService?.Clear();
}
```

En el `finally`, llamamos al `Clear()` método de la `UserService` clase, **asegurándonos de que se llame tanto si nuestro código se ejecuta correctamente como si falla**.

## Uso del bloque Try-Finally

En otros casos, podríamos necesitar **asegurarnos de que ciertas operaciones de limpieza se realicen** independientemente de si se produce una excepción durante la ejecución durante la ejecución, **sin necesidad de gestionarla.** En tales casos, utilizamos **try-finally** sin el catch.

Añadamos un nuevo método que registre el usuario devuelto:

```csharp
private static void LogUserDetails(User user)
{
    var previousColor = Console.ForegroundColor;
    try
    {
        Console.ForegroundColor = ConsoleColor.Green;
        ArgumentNullException.ThrowIfNull(user, nameof(user));
        Console.WriteLine($"ID: {user.Id}");
        Console.WriteLine($"Name: {user.Name}");
    }
    finally
    {
        Console.ForegroundColor = previousColor;
    }
}
```

Aquí, en el `try`, cambiamos `Console.ForegroundColor` para `ConsoleColor.Green` poder distinguirlo de los demás registros. Sin embargo, también agregamos un `finally` para asegurar que la `Console.Foreground` propiedad vuelva al color anterior incluso si ocurre una excepción durante el proceso de registro.

## Excepciones personalizadas

C# tambien nos permite **crear excepciones personalizadas** que se ajusten al dominio de nuestra aplicación. Podemos lograr esto creando una clase que extienda la `Exception` clase.

Vamos a crear una excepción personalizada que será lanzada por el `ValidateID()` método:

```csharp
public class InvalidUserIdException : Exception
{
}
```

Aquí, creamos la clase `InvalidUserIdException` que hereda de la `Exception` clase genérica.

Ahora actualicemos nuestro `ValidateID()` método para que lance nuestra excepción personalizada:

```csharp
private static void ValidateID(int id) 
{ 
    if (id <= 0 || id > 1000) 
        throw new InvalidUserIdException(); 
}
```

Ahora bien, si el `id` argumento proporcionado está fuera de los límites especificados, el entorno de ejecución lanzará nuestra excepción personalizada.

Finalmente, tenemos que actualizar el `GetUserById()` método para **manejar nuestra excepción personalizada:**

```csharp
var userService = new UserService();

try
{
    try
    {
        var user = userService.GetById(id);
        Console.WriteLine($"Got user with ID: {user.Id}");

        return GetUserResult.Success(user);
    }
    catch (InvalidUserIdException)
    {
        return GetUserResult.Error("User Id should be between 0 and 1000.");
    }
    catch (InvalidOperationException) 
    { 
        return GetUserResult.Error("User not found."); 
    }
}
catch (Exception)
{
    Console.WriteLine("An Unexpected Error has occurred.");
    throw;
}
```

Aquí, reemplazamos el `ArgumentException` con nuestro `InvalidUserIdException`, haciendo que nuestro código sea más legible y más fácil de mantener.

## Manejo condicionales de excepciones

A veces necesitamos devolver **mensajes diferentes al usuario ante la misma excepción, dependiendo de distintas condiciones.** En este caso, podemos utilizar **el manejo de excepciones condicionales**, donde trandríamos varios bloques `catch` para  la misma excepción con diferentes condiciones.

Vamos a actualizar nuestro `GetUserById()` método para que devuelva diferentes mensajes de error según el valor del `id` parámetro:

```csharp
var userService = new UserService();

try
{
    try
    {
        var user = userService.GetById(id);
        Console.WriteLine($"Got user with ID: {user.Id}");

        return GetUserResult.Success(user);
    }
    catch (InvalidUserIdException) when (id <= 0)
    {
        return GetUserResult.Error("User Id should be a positive number.");
    }
    catch (InvalidUserIdException) when (id >= 1000)
    {
        return GetUserResult.Error("User ID should be smaller than 1000.");
    }
    catch (InvalidOperationException) 
    { 
        return GetUserResult.Error("User not found."); 
    }
}
catch (Exception)
{
    Console.WriteLine("An Unexpected Error has occurred.");
    throw;
}
```

Utilizando la palabra clave `when`, devolvemos un mensaje de error específico en el caso de que el parámetro `id` sea menor que 1, y otro mensaje de error cuando el parámetro `id` sera mayor que 999.

## Excepciones comunes

<img width="786" height="537" alt="image" src="https://github.com/user-attachments/assets/32edeb7a-d49a-4ce4-bbef-16b88153faef" />

## Manejo global de excepciones

Con el manejo global de excepciones , podemos gestionarlas a nivel global en la aplicación. De esta forma, garantizamos que cualquier excepción, en cualquier parte de la aplicación, se gestione correctamente. Esto nos ayudará a manejar todas las excepciones inesperadas , pudiendo finalizar la aplicación  o utilizar el registro global de excepciones .

Vamos a crear una `GlobalExceptionHandler` clase que incluya un `HandleException()` método:

```csharp
public static class GlobalExceptionHandler
{
    public static void HandleException(object sender, UnhandledExceptionEventArgs e)
    {
        if (e.ExceptionObject is not Exception exception) 
        {
            return;
        }

        Console.WriteLine("Global Exception Handler caught an exception: " + exception.Message);
    }
}
```

Aquí, en nuestro `HandleException()` método, comprobamos si el `ExceptionObject` valor pasado como parámetro del método es un valor `Exceptiono` no, y registramos un mensaje en la consola si lo es.

A continuación, debemos registrar nuestro `HandleException()` método en nuestra aplicación:

`AppDomain.CurrentDomain.UnhandledException += GlobalExceptionHandler;`

Esto se logra mediante el uso del `AppDomain.CurrentDomain.UnhandledExceptionevento` para registrar el `HandleException()` método. Esto permite centralizar la gestión de errores, lo que permite a los desarrolladores manejar los problemas inesperados de manera uniforme e **implementar estrategias consistentes de manejo de errores en toda la aplicación.**

# Modificadores de acceso

Los modificadores de acceso especifican la aceesibilidad de un objeto y de todos sus miembros en un proyecto de c#. Por lo tanto, **ayudan a garantizar la encapsulación al limitar el alcance de los miembros y protegerlos del acceso o la modicación no deseados.** Además, todos los tipos de C# tienen modificadores de acceso implementados, incluso si no se especifican (se aplica el modificador de acceso predeterminado).

Aunque este tema está más relacionado con el concepto de programación orientada a objetos, hablaremos de él ahora, lo que facilitará la comprensión del siguiente artículo sobre métodos, que depende en gran medida de los modificadores de acceso.

## Tipos de modificadores de acceso

C# proporciona cuatro tipos de modificadores de acceso: privado, público, protegido, interno y dos combinaciones: protegido-interno y privado-protegido.

Cada uno de estos modificadores de acceso proporciona un nivel diferente de accesibilidad y visibilidad, y podemos utilizarlos para controlar el comportamiento de nuestra clase y objetos.

Analicemos cada modificadores de acceso con más detalle.

## Modificador de acceso privado

El `private` modificador de acceso es el más restrictivo de los modificadores de acceso. **Los miembros declarados con el modificador de acceso privado solo son accesibles dentro de la clase en la que se declaran.**

**Cuando marcamos una clase como** `private`, **otras clases no pueden heredar de ella.**

Vamos a entender esto con la `BankAccount` clase:

```csharp
public class BankAccount
{
    private int _balance;

    public int GetBalance()
    {
        return _balance;
    }

    public void Deposit(int amount)
    {
        _balance += amount;
    }

    public void Withdraw(int amount)
    {
        if (_balance - amount >= 0)
        {
            _balance -= amount;
        }
    }
}
```

Aquí, el `_balance` campo se declara con un `private` modificador de acceso, lo que significa que solo podemos acceder a él dentro de la `BankAccount` clase.

Los métodos `GetBalance()`, `Deposit()`, y `Withdraw()` son miembros púbicos y, por lo tanto, cualquier clase externa `BankAccount` también puede acceder a ellos:

```csharp
var account = new BankAccount();

account.Deposit(100);
var balance = account.GetBalance();
            
Console.WriteLine(balance);
```

Sin embargo, si intentamos establecer el valor del `_balance` campo, obtenemos un error de compilación que dice "**BankAccount.balance es inaccesible debido a su nivel de protección**":

```csharp
account._balance //compiler error
```

El `private` modificador de acceso se utiliza normalmente cuando un miembros está destinado únicamente para uso interno y no debe ser accesible desde otras partes del programa. De este modo, permite ocultar los detalles de implementación de una clase y proteger a sus miembros del acceso o la modificación no deseados.

## Modificador de acceso público

El modificador de acceso público es el más permisivo de los modificadores de acceso. **Los miembros declarados con el modificador de acceso público son accesibles desde cualquier parte del código, incluidas las clases derivadas.**

**Cuando declaramos una clase** `public`, **cualquier otra clase puede heredar de ella.**

Vamos a crear una clase para entender esto mejor:

```csharp
public class Calculator
{
    public int Value { get; set; }
    public int IncrementValue(int value)
    {
        return value + 1;
    }
}
```

La `Calculator` clase tiene una `Value` propiedad y un `IncrementValue()` método.

Tanto la `Value` propiedad como el `IncrementoValue()` método se declaran con un `public` modificador de acceso, por lo que podemos acceder a ella desde fuera de la `Calculator` clase desde la `Program` clase:

```csharp
var calculator = new Calculator();

calculator.Value = 15;
var result = calculator.IncrementValue(calculator.Value);

Console.WriteLine(result);
```

Por lo tanto, el `public` modificador de acceso permite crear clases con interfaces públicas bien definidas, que podemos usar y probar fácilmente desde otra partes del código.

## Modificador de acceso protegido

La palabra clave `**protected**` implica que el objeto es accesible **dentro de la clase y en todas las clases que derivada de ella**. Hablaremos con más detalle sobre la herencia en el módulo 2 sobre programación orientada a objetos.

Vamos a crear una clase `Shape` para entederlo:

```csharp
public class Shape
{
    protected int Width { get; set; }
    protected int Height { get; set; }

    public virtual int GetArea()
    {
        return Width * Height;
    }
}
```

Aquí, declaramos una propiedad `Width` y una `Height` propiedad con el `protected` modificador de acceso, lo que significa que solo son accesible desde dentro de la `Shape` clase y sus clases derivadas.

El `GetArea()` método es un `public` método y lo marcamos como virtual, para que una clase derivada pueda sobrescribirlo.

Ahora, vamos a crear una clase que herede de `Shape`:

```csharp
public class Rectangle : Shape
{
    public Rectangle(int width, int height)
    {
        Width = width;
        Height = height;
    }
}
```

El uso del `protected` modificador de acceso `Shape` permite que la clase derivada `Rectangle` acceda a los `Width` campos `Height` heredados de la clase base:

```csharp
var rectangle = new Rectangle(10, 5);
            
var area = rectangle.GetArea();
            
Console.WriteLine(area);
```

Por lo tanto, en C# utilizamos el `protected` modificador de acceso para crear clases derivadas especializadas que pueden acceder a los miembros de una clase base.

## Modificador de acceso interno

La palabra clave **interna** especifica que el objeto solo es accesible dentro de su propio ensamblado, pero no en otros ensamblados.

**Los miembros declarados con el `internal` modificador de acceso no son accesibles desde fuera del ensamblado (proyecto). También funciona como valor predeterminado si no se especifica ningún modificador de acceso explícito para una clase o sus miembros.**

Vamos a crear una clase para entender esto:

```csharp
internal class Logger
{
    internal string LogMessage(string message)
    {
        return $"Logged at {DateTime.Now}, Message: {message}";
    }
}
```

Aquí tenemos un `LogMessage()` método declarado con el `interal` modificador de acceso. Esto restringe el acceso al método únicamente dentro del mismo ensamblado:

```csharp
var logger = new Logger();
            
var messageLog = logger.LogMessage("This is a message");

Console.WriteLine(messageLog);
```

Ahora bien, si intentamos acceder al `LogMessage()` método fuera del ensamblado actual, obtenemos un error de compilación.

Añadamos otro proyecto con nombre `AnotherAssembly` a nuestro proyecto existente y creemos una clase para intentar acceder nuestra `Logger` clase:

```csharp
public class ExternalLogger
{
    public void ExternalLogMessage(string message)
    {
        var logger = new AccessModifiersInCsharp.Logger();
        logger.LogMessage(message);
    }
}
```

Aquí, si intentamos instanciar la `Logger` clase o acceder al `LogMessage()` método que existe en el `AccessModifiersInCsharp` ensamblado, obtenemos un error de compilación "**inaccesible debido a su nivel de protección**".

En conclusión, el  internal modificador de acceso permite crear clases que son útiles dentro del mismo ensamblado, pero que no forman parte de la API pública.


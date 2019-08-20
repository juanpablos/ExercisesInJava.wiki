# Inicializando los objetos (WIP)

Los objetos deben iniciar sus variables e iniciar a sus super clases. En particular, todo objeto es una instancia de la clase `Object`. Es importante entender que un objeto no es solo definido por lo implementado en la clase especificamente, sino que tambien viene definido por su herencia, mas detalles de esto se vera en otra pagina.

Un ejemplo muy burdo de esto podria ser que para que usted naciera (existiera), primero debieron haber nacido sus padres, y asi sucesivamente. Con un objeto es algo similar. Antes de que un objeto se inicie, primero se inician sus clases padres, o super clases.

## Como se hace

Similar a un metodo, pero con el nombre de la clase como nombre. Consideremos una clase Persona que tiene un `nombre` y `edad`.

```java
class Persona {
    private int edad;
    private String nombre;

    public Persona() {
        ...
    }
}
```

Para llamar usamos el keyword `new`.

```java
Persona unaPersona = new Persona();
```

En caso de que tuvieramos:

```java
class Persona {
    ...
    public Persona(String nombre) {
        ...
    }
}
```

Lo que hicimos antes para crear nuestro objeto ya no funciona. Esto porque no existe un constructor que no reciba parametros. En este caso tendriamos que hacerlo:

```java
Persona unaPersona = new Persona("John");
```

## Multiples constructores

Tener [Overloading](FAQ#overloading) de constructores.

```java
class Persona {
    ...
    public Persona() {
        ...
    }

    public Persona(String nombre) {
        ...
    }

    public Persona(String nombre, int edad) {
        ...
    }
}
```

Aqui podemos hacer cualquiera de las siguientes y todas funcionan:

```java
Persona unaPersona = new Persona();
Persona otraPersona = new Persona("John");
Persona otraOtraPersona = new Persona("Juan", 25);
```

Un constructor representa como iniciamos nuestro objeto, por lo que no queremos dejar ignoradas nuestras variables de `edad` y `nombre`, pero tampoco repetir tanto codigo. Por ejemplo, para que nuestra clase funcione hasta ahora estamos haciendo lo siguiente, considerando valores por defecto de `nombre` como `S/N` y `edad` como 0.

```java
class Persona {
    private int edad;
    private String nombre;

    public Persona() {
        this.edad = 0;
        this.nombre = "S/N";
    }

    public Persona(String nombre) {
        this.edad = 0;
        this.nombre = nombre;
    }

    public Persona(String nombre, int edad) {
        this.edad = edad;
        this.nombre = nombre;
    }
}
```

Podemos hacer mejor que esto, estamos repitiendo codigo super simple, solo estamos asignando variables, y si tuvieramos no solo 2, sino que 100, seria mucho trabajo innecesario. Podemos reutilizar los constructores haciendo que se llamen entre si:

```java
class Persona {
    private int edad;
    private String nombre;

    public Persona() {
        this("S/N", 0);
    }

    public Persona(String nombre) {
        this(nombre, 0);
    }

    public Persona(String nombre, int edad) {
        this.edad = edad;
        this.nombre = nombre;
    }
}
```

Aqui usamos `this` para llamar a otro constructor de la clase, y solo delegamos la tarea de asignar las variables a uno de estos.

## Llamando a la superclase

Como ya hemos dicho, los objetos no estan definidos por si solos, tambien tienen una jerarquia.

## Constructor default

Si no agregan un constructor manualmente, el compilador les agrega uno vacio, que solo llama al constructor de la super clase sin argumentos.

```java
class Persona {
}
```

Se convierte en:

```java
class Persona {
    public Persona() {
        super();
    }
}
```

## Los constructores no se heredan

eso

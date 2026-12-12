---
titulo: "Structs, enums y *pattern matching*"
curso: "Rust"
posicion: "Capítulo 06 de 11"
url: https://aaramirez.github.io/rust/06-structs-y-enums.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Structs, enums y *pattern matching*

*Una línea del registro de Tienda Ejemplo es, por ahora, un montón de letras. Gonzalo Zambrano necesita convertirla en algo que el compilador entienda: una petición con su método, su ruta y su estado, o un mensaje de texto libre, o un error que diga qué estaba mal. Este capítulo enseña las dos piezas con que Rust modela los datos, `struct` y `enum`, el `match` que obliga a atender cada caso, y los dos enums que reemplazan al puntero nulo y a las excepciones: `Option` y `Result`. Al final, cada línea del registro es un valor de un tipo y el programa no puede olvidarse de ningún caso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/rust/06-structs-y-enums.html.

## Structs y bloques `impl`

En el capítulo anterior, el analizador aprendió a **mirar** el texto de una línea sin copiarlo. Falta decidir en qué se convierte esa línea. Gonzalo Zambrano, el ingeniero de plataforma de Tienda Ejemplo, necesita un tipo propio: una *petición* es un método, una ruta, un estado **HTTP** (*Hypertext Transfer Protocol*, el protocolo de la web; el estado es el número con que el servidor responde, como 200 o 503) y una duración. Ese tipo es un `struct`.

> **Imagínalo así.** Piensa en una **ficha** de papel con casillas con nombre: «método», «ruta», «estado», «duración». Cada ficha que se llena tiene las mismas casillas, y cada casilla guarda un tipo de dato. Eso es un **struct** (*struct*, estructura): un tipo que junta varios valores bajo nombres. Y junto a la ficha va un **instructivo**: «para saber si es un error, mira si el estado es 500 o más». Ese instructivo es un bloque `impl`.

Un `struct` se define con sus campos y se crea dándole un valor a cada uno:

```
struct Peticion {
    metodo: String,
    ruta: String,
    estado: u16,
    ms: u32,
}

let p = Peticion {
    metodo: String::from("POST"),
    ruta: String::from("/api/v1/pedidos"),
    estado: 503,
    ms: 2003,
};
println!("{} {}", p.metodo, p.ms); // los campos se leen con un punto
```

Los campos se leen con un punto. Si falta un campo al crear el valor, el compilador lo dice (`E0063`: «falta el campo `estado`»): una ficha a medio llenar no existe. Los campos de un `struct` quedan uno junto a otro en memoria, y el compilador puede reordenarlos para ahorrar espacio: un `struct` de un `u8`, un `u32` y otro `u8` mide 8 bytes en esta máquina y no 12, porque Rust los acomoda mejor (el programa `cap06_tamanos` lo mide).

El comportamiento va en un **bloque `impl`** (*implementation*, implementación), que agrupa las funciones del tipo:

```
impl Peticion {
    // una función asociada: no recibe self, se llama con ::
    fn nueva(metodo: &str, ruta: &str, estado: u16, ms: u32) -> Peticion {
        Peticion { metodo: metodo.to_string(), ruta: ruta.to_string(), estado, ms }
    }

    // un método: el primer parámetro es self, y se llama con punto
    fn es_error(&self) -> bool {
        self.estado >= 500
    }

    fn marcar(&mut self, estado: u16) {
        self.estado = estado;
    }

    fn into_ruta(self) -> String {
        self.ruta
    }
}
```

Hay dos clases de funciones. Las **funciones asociadas** (*associated functions*) no reciben `self`: se llaman con dos puntos dobles, `Peticion::nueva(...)`, y suelen servir de constructores. Los **métodos** (*methods*) reciben `self` como primer parámetro y se llaman con punto, `p.es_error()`. Y como en el capítulo anterior, la forma de `self` dice qué hace el método con el valor:

| Forma | Qué significa | Ejemplo |
|---|---|---|
| `&self` | presta el valor para **leer** | `p.es_error()` |
| `&mut self` | presta el valor para **modificar** | `p.marcar(503)` |
| `self` | **se lleva** el valor (cambia de dueño) | `p.into_ruta()` |

Esa última forma importa: después de `p.into_ruta()`, `p` ya no existe (ownership, capítulo [4](https://aaramirez.github.io/rust/04-ownership.html)). El compilador lo recuerda con un `E0382` si lo usas de nuevo.

*Diagrama: **Un `struct` y su `impl`.** A la izquierda, los datos: `Peticion` tiene cuatro campos con nombre y tipo (`metodo` y `ruta` son `String`, de 24 bytes; `estado` es `u16` y `ms` es `u32`). A la derecha, el comportamiento: una función asociada sin `self` (`nueva`, se llama con `::`) y tres métodos que muestran las tres formas de `self`: `&self` lee, `&mut self` modifica y `self` se lleva al dueño.* ([ver el diagrama](https://aaramirez.github.io/rust/06-structs-y-enums.html#06-diagrama-1))

Si vienes de Python, JavaScript o Java, un `struct` es parecido a una clase **sin herencia**: junta datos y métodos, pero no hay clases base ni constructores especiales (`nueva` es solo una convención). El comportamiento compartido entre tipos distintos se expresa con *traits*, el tema del [capítulo 7](https://aaramirez.github.io/rust/07-traits-y-genericos.html). Existen otras dos formas de `struct`: la **de tupla** (`struct Metros(f64);`, campos sin nombre) y la **unitaria** (sin campos).

## Enums con datos: cada variante con su forma

Una línea del registro no siempre es una petición. Puede ser también un aviso en texto libre, como `réplica 9 sin conexión a la base de datos`. Son dos formas distintas de una misma cosa, y un `struct` no sirve: tendría casillas que a veces no significan nada. Para eso están los **enums**.

> **Imagínalo así.** Imagina un buzón donde llegan dos clases de sobre: un **sobre de petición**, con cuatro casillas llenas, y un **sobre de mensaje**, con una sola casilla de texto. Lo que sale del buzón es siempre «un sobre», pero antes de abrirlo hay que mirar de qué clase es, porque las casillas son distintas. Un **enum** (*enumeration*, enumeración) es ese tipo: un valor que es **una de varias formas posibles**, y cada forma lleva sus propios datos.

```
enum Evento {
    Peticion { metodo: String, ruta: String, estado: u16, ms: u32 },
    Mensaje(String),
}
```

Cada **variante** (*variant*) tiene su forma: `Peticion` lleva cuatro campos con nombre, `Mensaje` lleva un texto. Un `Evento` es **siempre exactamente una** de las dos, nunca las dos ni ninguna. Se crean con el nombre del enum:

```
let a = Evento::Peticion { metodo: String::from("GET"), ruta: String::from("/salud/lista"), estado: 200, ms: 3 };
let b = Evento::Mensaje(String::from("réplica 9 sin conexión a la base de datos"));
```

En C, Java o Python, un enum es un nombre para un número: `ROJO = 0`, `VERDE = 1`. Los de Rust llevan **datos** dentro de cada variante, y por eso se llaman **tipos suma** (*sum types*) o *tipos algebraicos*: el conjunto de valores posibles es la suma de los de cada variante. Los tipos algebraicos como idea general están en [Lenguajes de programación, capítulo 11](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html). Un enum también puede tener un `impl`, igual que un `struct`.

Un `enum` mide lo que su variante **más grande**, y el compilador deja sitio para una etiqueta que dice cuál variante es (a veces la esconde en un hueco). Con el `Evento` de la biblioteca del analizador, que tiene `&str` en vez de `String`, el programa `cap06_tamanos` mide 40 bytes en esta máquina.

*Diagrama: **Un enum es una sola cosa con varias formas.** Arriba, la definición del `Evento` de la biblioteca, con dos variantes. Abajo, dos valores del mismo tipo en franjas de la misma longitud (a escala de bytes de datos): una `Peticion` llena la franja con sus cuatro campos; un `Mensaje` usa el texto y deja el resto sin usar, porque el tipo mide lo que su variante más grande. Medido en esta máquina, el `Evento` de la biblioteca mide 40 bytes.* ([ver el diagrama](https://aaramirez.github.io/rust/06-structs-y-enums.html#06-diagrama-2))

La primera versión del analizador de Gonzalo, `cap06_propio`, usa exactamente este enum con `String`. Cada campo de texto se copia a un `String` propio: es la versión más fácil de escribir, porque no hay lifetimes. Es la que haces primero; la biblioteca usa `&'a str` por lo que viste en el capítulo 5, y se muestra en la última sección de este capítulo.

## `match` exhaustivo, `if let` y `let else`

Para usar un valor de un enum hay que mirar su variante. Se hace con **`match`**, que compara el valor con una lista de **patrones** (*patterns*) y ejecuta el **brazo** (*arm*) del primero que coincide:

```
fn describir(e: &Evento) -> String {
    match e {
        Evento::Peticion { metodo, ruta, estado: 500..=599, .. } => {
            format!("fallo del servidor en {metodo} {ruta}")
        }
        Evento::Peticion { estado, .. } if *estado >= 400 => String::from("error del cliente"),
        Evento::Peticion { .. } => String::from("petición normal"),
        Evento::Mensaje(texto) => format!("mensaje: {texto}"),
    }
}
```

Los patrones hacen tres cosas a la vez. **Comparan** (¿es una `Peticion`? ¿con estado entre 500 y 599?), **desarman** (`metodo` y `ruta` quedan disponibles como variables dentro del brazo) y, si hace falta, **filtran** con una condición extra (`if`, la *guarda*). `..` significa «y los demás campos, no importan». `500..=599` es un **rango** que incluye los dos extremos.

Lo más importante es la palabra del título: el `match` tiene que ser **exhaustivo** (*exhaustive*). Debe cubrir **todas** las variantes posibles, o el programa no compila. Mira qué pasa cuando alguien agrega una variante `Fatal` al enum `Nivel` y olvida un brazo:

```
error[E0004]: non-exhaustive patterns: `Nivel::Fatal` not covered
  --> src/main.rs:9:11
   |
 9 |     match n {
   |           ^ pattern `Nivel::Fatal` not covered
   |
note: `Nivel` defined here
  --> src/main.rs:1:6
   |
 1 | enum Nivel {
   |      ^^^^^
...
 5 |     Fatal,
   |     ----- not covered
   = note: the matched value is of type `Nivel`
help: ensure that all possible cases are being handled by adding a match arm with a wildcard pattern or an explicit pattern as shown
   |
12 ~         Nivel::Error => "ERROR",
13 ~         Nivel::Fatal => todo!(),
   |
```

El compilador señala **el `match` que falta** (no el enum), nombra la variante y sugiere el brazo. Es la verdadera razón de ser de los enums: cuando el modelo cambia, el compilador te lleva a **todos** los lugares que hay que revisar. En un programa con cien `match` sobre `Nivel`, agregar `Fatal` genera cien errores en cien lugares, y el programa no compila hasta que se atiendan los cien. En lenguajes sin esta comprobación, uno de los cien se olvida y aparece, meses después, en producción.

*Diagrama: **Un `match` exhaustivo.** A la izquierda, las variantes del enum `Nivel`, con `Fatal` agregada después. En el centro, los brazos del `match`: cada una de las tres primeras está unida a su brazo. `Fatal` no tiene brazo, y por eso el compilador da el error `E0004` y el programa no llega a ejecutarse. Un brazo comodín `_` haría que compile, pero a costa de dejar de avisar.* ([ver el diagrama](https://aaramirez.github.io/rust/06-structs-y-enums.html#06-diagrama-3))

> **Laboratorio interactivo: Un `match` que obliga a cubrir cada caso: agrega una variante y mira dónde se queja el compilador**
>
> Sigue la historia con los botones 1 a 5, o arma tu combinación con las casillas: qué variantes tiene el enum, qué brazos tiene el `match` y si hay un comodín `_`. Cada una de las 96 combinaciones se compiló de verdad con Rust 1.100.1, y el laboratorio muestra el mensaje real (con la ruta abreviada). Mira en qué línea se marca el error: el `E0004` aparece en el `match`, y el `E0599`, en el brazo. Prueba el comodín al principio, al final y sin brazos: observa cuándo el compilador avisa y cuándo calla.
>
> Se usa en la página: https://aaramirez.github.io/rust/06-structs-y-enums.html#06-lab-1

El **comodín** `_` es un patrón que acepta cualquier valor. Resuelve el error al instante: `_ => "otro"` y compila. Pero tiene un costo escondido: **si más adelante alguien agrega otra variante, el compilador ya no avisa**, porque el comodín la cubre. Úsalo cuando el «resto» realmente da igual, no para silenciar el error. Y el orden importa: un `_` puesto antes deja a los demás brazos inalcanzables, y el compilador lo avisa (`unreachable pattern`).

Cuando solo importa **un** caso, un `match` completo es mucho ruido. Para eso está **`if let`**:

```
if let Evento::Peticion { ruta, ms, .. } = evento {
    println!("{ruta} tardó {ms} ms");
} // si no es una petición, no pasa nada
```

Y cuando lo que se quiere es «sigue solo si es esto; si no, sal», existe **`let else`** (desde Rust 1.65, noviembre de 2022): el `else` tiene que terminar la función, o el bucle.

```
let Some(primera) = texto.lines().next() else {
    println!("el archivo está vacío");
    return Ok(());
};
// aquí, `primera` es un &str normal, sin Option
```

`if let` y `let else` **no** son exhaustivos, a propósito: dicen «me importa este caso». La macro `matches!(valor, patrón)` devuelve un `bool` y sirve para preguntar «¿es de esta forma?» dentro de un filtro. Los patrones tienen más trucos (alternativas con `|`, ligaduras con `@`, patrones anidados), todos en el [capítulo de patrones del libro](https://doc.rust-lang.org/book/ch19-03-pattern-syntax.html).

### Práctica (en el navegador): Agrega una variante y mira dónde se queja el compilador

Abre el [Rust Playground](https://play.rust-lang.org/) (público, gratuito y sin registro) y pega este programa:

```
enum Nivel {
    Info,
    Aviso,
    Error,
}

fn texto(n: Nivel) -> &'static str {
    match n {
        Nivel::Info => "INFO",
        Nivel::Aviso => "WARN",
        Nivel::Error => "ERROR",
    }
}

fn main() {
    for n in [Nivel::Info, Nivel::Aviso, Nivel::Error] {
        println!("{}", texto(n));
    }
}
```

1. Pulsa *Run*: compila e imprime tres líneas.
2. Agrega `Fatal,` al enum (una línea más) y pulsa *Run*. Lee el error: ¿en qué línea está la flecha `^`?
3. Agrega el brazo `Nivel::Fatal => "FATAL",` y ejecuta otra vez.
4. Cambia el brazo de `Nivel::Fatal` por un `_ => "otro",` al final y borra los otros tres. Ejecuta. Después agrega una cuarta variante `Critico` y ejecuta otra vez.

**Qué observar:** en el paso 2, el error `E0004` apunta al `match` (línea de `match n {`) y nombra `Nivel::Fatal`: nadie tuvo que buscar los usos del enum. En el paso 4, con el comodín compila y sigue compilando al agregar `Critico`: el compilador ya no avisa. Es la ventaja y el riesgo del `_`.

Un `enum` con datos es, además, la herramienta para un problema clásico: **modelar estados**. Piensa en la conexión de una réplica a la base de datos, que es justo lo que falló la noche del incidente **INC-118** (el del viernes de Black Friday, contado completo en [DevOps](https://aaramirez.github.io/devops/10-sre.html)). Una conexión puede estar cerrada, conectando (y en qué intento), abierta (con su identificador y los mensajes enviados) o fallida (con su motivo). Con banderas sueltas (`abierta`, `conectando` y `fallida`, tres `bool`, más un `id: Option<u32>`) hay dieciséis combinaciones y solo cuatro tienen sentido (¿abierta **y** fallida? ¿un `id` sin estar abierta?). Con un enum, solo existen los cuatro estados reales, y cada uno lleva únicamente lo suyo:

```
enum Conexion {
    Cerrada,
    Conectando { intento: u8 },
    Abierta { id: u32, enviados: u32 },
    Fallida { motivo: String },
}
```

No se puede escribir una `Abierta` sin `id` (error `E0063`) ni una `Cerrada` con un `id` (error `E0559`): **los estados imposibles no se pueden construir**. Las transiciones entre estados se escriben con un `match` sobre el estado actual y el suceso: lo que no está permitido (`Enviar` con la conexión cerrada) devuelve un error. El programa `cap06_conexion` lo hace, y el laboratorio siguiente deja probarlo.

> **Laboratorio interactivo: Modela el estado de una conexión con un enum y prueba transiciones imposibles**
>
> Empieza en «Tres banderas y un Option»: marca las casillas y mira cuántas de las 16 combinaciones tienen sentido (solo 4), mientras el compilador acepta las 16. Cambia a «Un enum»: pulsa los sucesos (Conectar, Éxito, Fallo, Enviar, Cerrar) y mira cómo cambia el estado; cuando un suceso no corresponde, la transición devuelve un error y el estado no se mueve. Intenta escribir una «Abierta sin id» o una «Cerrada con id»: el compilador (mensaje real, Rust 1.100.1) no las deja existir.
>
> Se usa en la página: https://aaramirez.github.io/rust/06-structs-y-enums.html#06-lab-2

### Práctica (en la terminal): Recorre los estados de una conexión y agrega una transición

Desde la carpeta del proyecto `analizador-rs` (descárgalo de [analizador-rs.zip](https://aaramirez.github.io/rust/analizador-rs.zip) si no lo tienes; Rust se instala en el [capítulo 3](https://aaramirez.github.io/rust/03-herramientas.html)):

```
cargo run --example cap06_conexion
```

1. Mira la salida: el guion de sucesos tiene dos transiciones imposibles. Encuéntralas.
2. Abre `examples/cap06_conexion.rs`. En `main`, agrega `Suceso::Conectar` después de `Suceso::Cerrar` (antes del último `Enviar`) y corre otra vez.
3. En `aplicar`, borra el brazo `(Conexion::Abierta { .. } | Conexion::Fallida { .. }, Suceso::Cerrar)` y corre. ¿Qué cambia? Vuelve a dejarlo.
4. Agrega un quinto estado `Pausada` al enum. Compila con `cargo build --example cap06_conexion` y mira qué dice el compilador.

**Qué observar:** las dos transiciones imposibles son `Enviar` con la conexión `Fallida` y `Enviar` con la conexión `Cerrada`: no cambian el estado y dicen por qué. El paso 2 agrega una línea nueva, `Cerrada --Conectar--> Conectando { intento: 1 }`. Sin el brazo del paso 3, `Cerrar` pasa a ser imposible y la salida lo muestra. En el paso 4 **no hay error**, solo un aviso de que `Pausada` nunca se construye, porque el `match` de `aplicar` tiene un brazo comodín `_ => Err(…)` al final: el error por la variante nueva no llega. Es la misma lección de antes sobre el `_`.

## `Option`: el fin del puntero nulo

En 1965, Tony Hoare agregó la **referencia nula** al lenguaje ALGOL W (un lenguaje de investigación de la época) «simplemente porque era muy fácil de implementar». En 2009 lo llamó, en una charla en QCon Londres (una conferencia de desarrolladores de software), **«mi error de mil millones de dólares»**: por cada valor que puede ser nulo, un programa tiene que acordarse de comprobarlo, y las veces que alguien se olvida, el programa falla (`NullPointerException` en Java, `TypeError: cannot read properties of undefined` en JavaScript, `None` donde no se esperaba en Python, `nil` en Go). Rust no tiene nulo. Tiene un enum de la biblioteca estándar:

```
enum Option<T> {
    None,
    Some(T),
}
```

Un **`Option<T>`** (*option*, opción) es o bien `Some(valor)` o bien `None` (nada). La clave es que `Option<u16>` **es un tipo distinto** de `u16`: no se puede sumar uno con otro, ni pasar uno donde se pide el otro. Para llegar al valor hay que abrir la caja con un `match`, y el compilador exige atender los dos casos. Un `u16` **siempre** tiene valor; solo lo que está dentro de un `Option` puede faltar.

```
error[E0369]: cannot add `{integer}` to `Option<u16>`
 --> src/main.rs:3:28
  |
3 |     let siguiente = estado + 1;
  |                     ------ ^ - {integer}
  |                     |
  |                     Option<u16>
  |
note: `Option<u16>` does not implement `Add<{integer}>`
```

*Diagrama: **El puntero nulo frente a `Option`.** A la izquierda, con un puntero nulo (C, Java, Python…), una variable puede apuntar a una petición o a `NULL`, y el tipo no dice cuál; usarla sin comprobar falla al ejecutar. A la derecha, `Option<&Peticion>` es una caja con dos formas, `Some` o `None`, y solo se llega al valor con un `match` que atienda las dos. Medido: un `Option<Box<u64>>` mide 8 bytes, igual que un `Box<u64>`.* ([ver el diagrama](https://aaramirez.github.io/rust/06-structs-y-enums.html#06-diagrama-4))

Dos cosas tranquilizan a los programadores que vienen de otros lenguajes. La primera: **no cuesta memoria**. Cuando el tipo guarda una referencia o un `Box`, que nunca valen cero, el compilador usa el cero para representar `None`: el `Option<&str>` mide 16 bytes, igual que `&str`, y el `Option<Box<u64>>` mide 8, igual que el `Box<u64>` (el programa `cap06_tamanos` lo mide). La segunda: no hay que abrir la caja a cada paso. `Option` trae métodos para casi todo: `map` (aplica una función si hay valor), `unwrap_or` (da un valor por omisión), `ok_or` (lo convierte en un `Result`) y el operador `?`, que dentro de una función que devuelve `Option` corta con `None` en cuanto algo falta:

```
fn leer(texto: &str) -> Option<(String, Evento)> {
    let mut palabras = texto.split_whitespace();
    let _hora = palabras.next()?;           // si no hay palabra, devuelve None
    let nivel = palabras.next()?.to_string();
    let _servicio = palabras.next()?;
    // … y así con el resto
}
```

La biblioteca estándar devuelve `Option` donde otros lenguajes devolverían nulo, `-1` o una excepción: `split_once` devuelve `Option`, `strip_suffix` también, buscar en un `Vec` con `.get(i)` también. Es la misma idea: una función que puede no tener respuesta **lo dice en su tipo**.

## `Result`: el patrón Result incorporado al lenguaje

Un `Option` dice «puede que no haya valor». No dice **por qué**. Para las operaciones que pueden fallar de maneras distintas, está el otro enum de la biblioteca:

```
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

Un **`Result<T, E>`** es `Ok(valor)` si salió bien o `Err(error)` si salió mal, y el error es un valor como cualquier otro, con su propio tipo. Es el **patrón Result** (*Result pattern*) que muchos lenguajes imitan con bibliotecas, aquí incorporado al propio lenguaje, y es la alternativa de Rust a las **excepciones** (*exceptions*) de Python, Java o JavaScript: en lugar de un salto invisible que cruza funciones, el error es el valor que **devuelve** la función, y la firma lo anuncia. Cómo se comparan las dos filosofías está en [Ingeniería de software, capítulo 7](https://aaramirez.github.io/desarrollo-de-aplicaciones/07-manejo-de-errores.html); el siguiente capítulo de este curso, [Errores con `Result` y `?`](https://aaramirez.github.io/rust/08-errores.html), enseña a propagarlos.

Y como el `Result` es un enum, **`match` obliga a atender los dos casos**. Más aún: si una función devuelve un `Result` y lo ignoras, el compilador avisa:

```
warning: unused `Result` that must be used
 --> src/main.rs:6:5
  |
6 |     leer("5O3");
  |     ^^^^^^^^^^^
  |
  = note: this `Result` may be an `Err` variant, which should be handled
```

La función que cierra el círculo de esta parte del curso es la de Gonzalo, `leer_linea`. Devuelve un `Result<Linea, ErrorDeLinea>`: o bien la línea interpretada, o bien **qué estaba mal**, en un enum propio con sus datos:

```
pub enum ErrorDeLinea {
    Vacia,
    FaltaCampo(&'static str),
    NivelDesconocido(String),
    EstadoInvalido(String),
    DuracionInvalida(String),
}
```

Cada variante cuenta una clase de error, y las que lo necesitan llevan lo que lo explica: el nivel que no se entendió, el texto del estado, el nombre del campo que falta. El archivo `registros/danado.log` tiene exactamente cuatro líneas así: la 5 trae `5O3` (una letra O en lugar de un cero) en el estado, la 6 está vacía, la 8 tiene el nivel `FATAL` y la 9 termina en `INFO` sin servicio. Con ese archivo, el programa distingue los cuatro casos sin que nada se caiga.

*Diagrama: **El camino de `leer_linea`.** Una línea de texto pasa por seis comprobaciones, una debajo de otra. Cada una que falla sale a la derecha con su propio error (`Vacia`, `NivelDesconocido`, `FaltaCampo`, `EstadoInvalido`, `DuracionInvalida`). Si lo que sigue al servicio no es un método HTTP, la línea es un mensaje y sale a la izquierda como `Ok` con un `Evento::Mensaje`. Si pasan todas, el resultado es `Ok` con una `Linea` cuyo evento es una `Peticion`.* ([ver el diagrama](https://aaramirez.github.io/rust/06-structs-y-enums.html#06-diagrama-5))

## Cada línea del registro convertida en un enum

Ya se tiene todo para armar el corazón del analizador. Lo que sigue es cómo quedó en `src/lib.rs`, el archivo de la biblioteca que el curso va construyendo. Tres tipos, de adentro hacia afuera.

El nivel de una línea, con tres variantes y dos funciones:

```
pub enum Nivel {
    Info,
    Aviso,
    Error,
}

impl Nivel {
    pub fn desde(texto: &str) -> Option<Nivel> {
        match texto {
            "INFO" => Some(Nivel::Info),
            "WARN" => Some(Nivel::Aviso),
            "ERROR" => Some(Nivel::Error),
            _ => None,
        }
    }

    pub fn como_texto(&self) -> &'static str {
        match self {
            Nivel::Info => "INFO",
            Nivel::Aviso => "WARN",
            Nivel::Error => "ERROR",
        }
    }
}
```

`desde` devuelve un `Option`, porque un texto cualquiera puede no ser un nivel, y usa el comodín `_` a propósito: cualquier otro texto es «no es un nivel». Lo que viene de afuera siempre necesita un comodín; el `match` sobre el propio enum, en cambio, no debería tenerlo, y por eso `como_texto` enumera las tres variantes.

El evento y la línea: lo que hace `Evento` aquí es lo mismo que hacía el `Evento` de esta sección, pero con `&'a str` en lugar de `String`, el lifetime del capítulo 5:

```
pub enum Evento<'a> {
    Peticion { metodo: &'a str, ruta: &'a str, estado: u16, ms: u32 },
    Mensaje(&'a str),
}

pub struct Linea<'a> {
    pub hora: &'a str,
    pub nivel: Nivel,
    pub servicio: &'a str,
    pub evento: Evento<'a>,
}
```

Con estos tipos, el resumen del registro se escribe con un `match` sobre cada línea, y se nota lo expresivo del patrón: el `Resumen` cuenta niveles, cuenta estados por rango y suma tiempos en un solo recorrido:

```
match linea.evento {
    Evento::Peticion { estado, ms, .. } => {
        self.peticiones += 1;
        match estado {
            200..=299 => self.estados_2xx += 1,
            400..=499 => self.estados_4xx += 1,
            500..=599 => self.estados_5xx += 1,
            _ => {}
        }
        self.ms_total += u64::from(ms);
        self.ms_max = self.ms_max.max(ms);
    }
    Evento::Mensaje(_) => self.mensajes += 1,
}
```

Con la muestra de 12 líneas el programa produce, de verdad, esta salida (las cifras de la noche completa están en el README del proyecto):

```
líneas        12
peticiones    10
mensajes      2
ilegibles     0
INFO/WARN/ERROR  7 / 3 / 2
2xx/4xx/5xx      7 / 1 / 2
promedio      432.2 ms
más lenta     2003 ms
```

Dos peticiones con estado 5xx (los dos `503` de las 19:40:02 y 19:40:05), una con 4xx (el `403` sobre el pedido 59530) y siete con 2xx: los datos del incidente, ya clasificados por un `match`.

*Diagrama: **Dos líneas del registro, dos formas del mismo tipo.** La función `leer_linea` convierte la línea de las 19:40:02 (un `ERROR` de una petición `POST` con estado 503 y 2003 ms) en una `Linea` con nivel `Error` y evento `Peticion`; y la de las 19:40:01 (el aviso de la réplica 9) en una `Linea` con nivel `Aviso` y evento `Mensaje`. En la biblioteca, los textos son slices que apuntan a la línea original.* ([ver el diagrama](https://aaramirez.github.io/rust/06-structs-y-enums.html#06-diagrama-6))

### Práctica (en la terminal): Mira cada línea del registro convertida en un tipo

Desde la carpeta del proyecto `analizador-rs`:

```
cargo run --example cap06_propio
cargo run --example cap06_registro
cargo run --example cap06_registro -- registros/danado.log
cargo run --example cap06_tamanos
```

1. Corre `cap06_propio` (los enums con `String`, un `Option` por línea) y cuenta: 10 peticiones y 2 mensajes.
2. Corre `cap06_registro` con la muestra. Lee la clasificación de cada línea: ¿cuáles son los dos fallos del servidor?
3. Corre `cap06_registro` con `registros/danado.log`. ¿Qué dice cada línea dañada?
4. Corre `cap06_tamanos` y busca el `Option<Box<u64>>` y el `Option<u32>`.
5. Abre `examples/cap06_registro.rs` y borra el brazo `Err(otro) => …` de `clasificar`. Compila con `cargo build --example cap06_registro`.

**Qué observar:** los dos fallos del servidor son las líneas 5 y 8 (`503` en 2003 y 2001 ms). Con el archivo dañado salen `estado HTTP inválido: "5O3"` (línea 5), `línea vacía` (6), `nivel desconocido: "FATAL"` (8) y `falta el campo servicio` (9). En `cap06_tamanos`, el `Option<Box<u64>>` mide 8 bytes (como el `Box`) y el `Option<u32>` mide 8 (el doble que un `u32`): el compilador solo se ahorra la etiqueta cuando hay un valor que nunca es cero. En el paso 5, el compilador rechaza el `match` por no cubrir `Err(_)`: es el `E0004` de esta sección.

> **En la práctica.** Los enums con datos están en casi cualquier programa que modele «una cosa de varias clases»: los mensajes de un protocolo, los comandos de una consola, los nodos de un árbol de sintaxis, los eventos de una interfaz. Los estados de una conexión son el caso de manual: un protocolo de red lo define como una lista de estados y transiciones, y un enum con un `match` es su traducción casi literal. Lo que cambia respecto de otros lenguajes es la garantía: cuando se agrega un estado nuevo, **el compilador** muestra todos los lugares del programa que hay que tocar.

## Lo que te llevas

**Hacer imposibles los estados imposibles con enums y `match` exhaustivo.** El problema del analizador de Gonzalo era convertir un montón de letras en algo sobre lo que el compilador pudiera razonar. La solución son los **tipos**: un `struct` junta datos con nombre y su `impl` les da comportamiento (`&self` lee, `&mut self` modifica, `self` se lleva al dueño); un **enum** es un valor que es una de varias formas, cada una con sus propios datos, de modo que no existe «petición sin método» ni «conexión abierta sin id»; y un **`match` exhaustivo** obliga a atender cada variante, de manera que al agregar una nueva el compilador señala todos los lugares que hay que revisar. `Option` reemplaza al puntero nulo (el valor que puede faltar lo dice en su tipo y no cuesta memoria) y `Result` reemplaza a las excepciones (el error es un valor que la función devuelve). Con eso, cada línea del registro es una `Linea` o un `ErrorDeLinea`, y el analizador no puede olvidarse de ningún caso. Falta lo que las junta con comportamiento compartido: en el [capítulo 7](https://aaramirez.github.io/rust/07-traits-y-genericos.html) llegan los *traits* y los genéricos.

## Pruébate

### Pruébate

- **¿En qué se diferencia un `enum` de Rust del de C o Java?**
  Respuesta: En Rust, cada variante puede llevar sus propios datos, así que el enum es una sola cosa con varias formas posibles (un tipo suma); en C o Java suele ser solo un nombre para un número.
- **¿Qué significa que un `match` sea exhaustivo y qué pasa si no lo es?**
  Respuesta: Que debe cubrir todas las variantes posibles; si falta alguna, el programa no compila (error `E0004`) y el compilador nombra la variante que falta.
- **¿Cuál es el riesgo del brazo comodín `_`?**
  Respuesta: Que cubre cualquier variante, incluso las que se agreguen después, así que el compilador deja de avisar cuando un `match` queda sin atender un caso nuevo.
- **¿Cuándo conviene `if let` y cuándo `let else`?**
  Respuesta: `if let` cuando solo importa un caso y el resto no hace nada; `let else` cuando hay que seguir solo si el valor tiene cierta forma y, si no, salir de la función o del bucle.
- **¿Cómo evita Rust el error del puntero nulo?**
  Respuesta: No tiene nulo: lo que puede faltar va en un `Option<T>` (`Some(valor)` o `None`), que es un tipo distinto de `T`; para llegar al valor hay que atender el caso `None`.
- **¿En qué se diferencian `Option` y `Result`?**
  Respuesta: `Option` dice si hay valor, sin explicar por qué falta; `Result<T, E>` es `Ok(T)` o `Err(E)` y lleva un error con su propio tipo que explica qué salió mal.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué otros valores, además de las referencias y los `Box`, dejan un «nicho» libre que `Option` aprovecha (`bool`, `char`, `NonZeroU32`)?
   Pista: mide `Option<bool>`, `Option<char>` y `Option<NonZeroU32>` con `size_of` y busca «niche» en la documentación de `std::option`.
2. ¿Qué significa `#[non_exhaustive]` en un enum y cuándo lo usa una biblioteca?
   Pista: busca el atributo en la referencia de Rust.
3. ¿Cuál es la diferencia entre `Box<Evento>` y `&Evento` en un campo de un enum, y cuándo hace falta uno u otro?
   Pista: relaciona esta pregunta con el error `E0072`.
4. ¿Qué son las **ligaduras `@`** (`n @ 400..=499`) en un patrón y para qué sirven?
   Pista: busca «@ bindings» en el capítulo de patrones del libro de Rust.
5. ¿Qué es el patrón **typestate** y cómo se puede usar para que `enviar` solo exista cuando la conexión está abierta?
   Pista: busca «typestate pattern Rust».
6. ¿Cómo representan los lenguajes con recolector de basura un tipo suma, y qué cuesta en memoria?
   Pista: busca «tagged union» y «sum type» en Lenguajes de programación.

## Para saber más

### Para saber más

- [El libro de Rust: structs](https://doc.rust-lang.org/book/ch05-00-structs.html) · definir structs, métodos y funciones asociadas, en inglés
- [El libro de Rust: enums y pattern matching](https://doc.rust-lang.org/book/ch06-00-enums.html) · enum, Option, match e if let, en inglés
- [El libro de Rust: sintaxis de patrones](https://doc.rust-lang.org/book/ch19-03-pattern-syntax.html) · rangos, guardas, ligaduras y patrones anidados, en inglés
- [La documentación de Option](https://doc.rust-lang.org/std/option/index.html) · todos sus métodos y cómo se representa en memoria, en inglés
- [La documentación de Result](https://doc.rust-lang.org/std/result/index.html) · el tipo de los errores recuperables, en inglés
- [Null References: The Billion Dollar Mistake](https://www.infoq.com/presentations/Null-References-The-Billion-Dollar-Mistake-Tony-Hoare/) · la charla de Tony Hoare en QCon Londres (2009), en inglés

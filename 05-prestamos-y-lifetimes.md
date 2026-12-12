---
titulo: "Préstamos, lifetimes y punteros inteligentes"
curso: "Rust"
posicion: "Capítulo 05 de 11"
url: https://aaramirez.github.io/rust/05-prestamos-y-lifetimes.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Préstamos, lifetimes y punteros inteligentes

*El analizador de Gonzalo Zambrano lee un registro de unos 12 MB, 180.096 líneas, y convierte cada una en una `Linea` sin copiar ni una letra: guarda punteros al texto original. Eso es rápido, pero abre una pregunta que en C acaba en fallos de seguridad: ¿qué pasa si el texto original desaparece mientras alguien lo sigue mirando? Este capítulo enseña la regla con la que Rust la responde: muchos lectores o un solo escritor, y ninguna referencia que viva más que su dueño. Al final, `Box`, `Rc` y `RefCell` cubren los casos que la regla simple no alcanza.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/rust/05-prestamos-y-lifetimes.html.

## Referencias: `&` para leer y `&mut` para modificar

En el capítulo anterior, [Ownership y movimientos](https://aaramirez.github.io/rust/04-ownership.html), vimos el **ownership** (*ownership*, propiedad: quién es dueño de un valor): cada valor tiene **un** dueño, y pasar un valor a una función le cambia el dueño. Eso se vuelve incómodo muy rápido. Si una función solo quiere *mirar* una línea del registro, no hace falta que se la lleve: devolverla después sería puro ruido. Gonzalo Zambrano, el ingeniero de plataforma de Tienda Ejemplo, tiene el problema en su analizador: la función `leer_linea` recibe el texto de una línea y devuelve una `Linea` con la hora, el nivel y la ruta. Si `leer_linea` se quedara con el texto, el programa no podría volver a usarlo.

> **Imagínalo así.** Imagina un libro de la biblioteca. Su dueño es la biblioteca. Puede **prestarlo para leer**: a varias personas a la vez, cada una con su fotocopia de la tarjeta de préstamo, porque leer no estropea nada. O puede **prestarlo para anotar en los márgenes**: a una sola persona, y mientras tanto nadie más lo lee, porque encontraría la página a medio rayar. Lo que la biblioteca nunca hace es prestar el libro para que lo anoten y, a la vez, dejar que otro lo lea. Y el libro prestado no puede durar más que la biblioteca: si se incendia, las tarjetas de préstamo no valen.

Una **referencia** (*reference*) es eso: un préstamo. Es una dirección de memoria que apunta a un valor que es de otro, con una garantía del compilador: apunta a algo que existe. Se escribe con un `&` delante. Tomar una referencia se llama **tomar prestado** (*borrow*), y por eso a esta parte de Rust se la llama el sistema de préstamos.

Hay dos clases:

- **`&T`, referencia compartida** (*shared reference*): permite **leer** el valor. Se pueden tener todas las que se quiera a la vez.
- **`&mut T`, referencia exclusiva** (*mutable reference*): permite **leer y modificar**. Solo puede haber una a la vez.

```
fn contar(lineas: &[String], buscado: &str) -> usize {
    lineas.iter().filter(|l| l.contains(buscado)).count()
}

fn agregar_marca(lineas: &mut [String], marca: &str) {
    for l in lineas.iter_mut() {
        l.push_str(marca);
    }
}

fn main() {
    let mut lineas = vec![String::from("GET /api/v1/pedidos 200")];
    println!("{}", contar(&lineas, "200")); // presta para leer
    agregar_marca(&mut lineas, " [revisada]"); // presta para modificar
}
```

Al llamar, el `&` o el `&mut` se escribe a propósito: quien lee el código ve de un vistazo si la función va a mirar o a modificar. Una referencia **no es dueña**: cuando sale de alcance no libera nada, porque el valor sigue siendo de su dueño. Y la referencia compartida es de solo lectura: intentar modificar a través de ella es un error de compilación (`E0596`, con el mensaje completo en la guía del proyecto), que además sugiere el arreglo: cambiar `&String` por `&mut String`.

Si vienes de Python, JavaScript o Java, casi todo lo que usas ya es una referencia, y cualquiera con una referencia puede modificar el objeto sin que nada lo avise. Si vienes de C, una referencia es un puntero, pero sin los peligros: no puede ser nulo y no puede quedar apuntando a memoria liberada. Rust consigue esas garantías con la regla de la sección siguiente.

## La regla: muchos lectores o un solo escritor

La regla cabe en una frase: **en cada momento, un valor tiene o bien cualquier cantidad de referencias `&`, o bien exactamente una referencia `&mut`, pero nunca las dos clases a la vez.**

*Diagrama: **La regla de los préstamos.** Tres casos sobre el mismo valor `lineas`. A la izquierda, tres lectores (`a`, `b` y `c`) apuntan a la vez: está permitido. En el centro, un solo escritor (`w`, con `&mut`): también. A la derecha, un lector y un escritor al mismo tiempo: el compilador lo rechaza con el error `E0502`. Para escribir hay que estar solo; para leer, no.* ([ver el diagrama](https://aaramirez.github.io/rust/05-prestamos-y-lifetimes.html#05-diagrama-1))

¿Por qué esta regla tan estricta? Porque el daño que previene es muy concreto. Mira este programa:

```
fn main() {
    let mut lineas = vec![String::from("a"), String::from("b")];
    let primera = &lineas[0];
    lineas.push(String::from("c"));
    println!("{primera}");
}
```

Un **`Vec`** (*vector*, la lista que crece) guarda sus elementos en un bloque contiguo del montículo, con un tamaño reservado (la **capacidad**, *capacity*). Cuando `push` agrega un elemento y ya no cabe, el `Vec` pide un bloque más grande, **copia** todo allá y libera el bloque viejo. Si `primera` seguía apuntando al bloque viejo, ahora apunta a memoria liberada: es el error de *usar memoria liberada* del capítulo [Por qué Rust](https://aaramirez.github.io/rust/01-por-que-rust.html), el que en C compila y falla en producción. Rust lo detecta por la regla: `primera` es un lector, `push` es un escritor, y los dos están vivos a la vez.

```
error[E0502]: cannot borrow `lineas` as mutable because it is also borrowed as immutable
 --> e0502.rs:4:5
  |
3 |     let primera = &lineas[0];
  |                    ------ immutable borrow occurs here
4 |     lineas.push(String::from("c"));
  |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ mutable borrow occurs here
5 |     println!("{primera}");
  |                ------- immutable borrow later used here
```

Fíjate en que el mensaje cuenta la historia completa con tres marcas: dónde nació el préstamo de lectura, dónde chocó el de escritura y hasta dónde seguía vivo el primero. Con esas tres líneas casi siempre alcanza para arreglarlo.

La misma regla prohíbe **dos escritores a la vez** (`E0499`, «no se puede tomar prestado como mutable más de una vez»). Es la versión sin hilos de una **carrera de datos** (*data race*): dos partes del programa modificando lo mismo sin coordinarse. Rust la impide también cuando hay un solo hilo, y por eso, cuando lleguemos a la [concurrencia](https://aaramirez.github.io/rust/09-concurrencia.html), la misma regla protegerá a los hilos sin más trucos. La biblioteca del analizador la respeta en todas partes: `Resumen::agregar(&mut self, …)` pide acceso exclusivo para sumar una línea al resumen, y `Resumen::ms_promedio(&self)` solo mira.

El programa `cap05_prestamos` reúne las versiones que **sí compilan**: dos lectores a la vez, un escritor cuando los lectores ya terminaron, y la regla funcionando en la función `contar` y en `agregar_marca`.

## El verificador de préstamos (*borrow checker*)

Quien aplica la regla es una parte del compilador, el **verificador de préstamos** (*borrow checker*). Trabaja **al compilar**: no existe en el programa terminado, no gasta memoria ni tiempo de ejecución. Todo lo que ves, de `&` a `&mut`, desaparece al generar el código; lo único que queda es una dirección, igual que un puntero de C. La seguridad se paga en el esfuerzo de escribir el programa, no al correrlo.

El verificador no se fija en las llaves, sino en **cuánto dura de verdad cada préstamo**: desde que nace la referencia hasta su **último uso**. Antes de 2018 era más burdo (el préstamo duraba hasta la llave de cierre) y rechazaba programas correctos. Los **préstamos no léxicos** (*non-lexical lifetimes*, NLL) llegaron con Rust 1.31 (diciembre de 2018, edición 2018) y con Rust 1.36 (julio de 2019) a la edición 2015. Con ellos, este programa compila:

```
let mut lineas = vec![String::from("a"), String::from("b")];
let primera = &lineas[0];
println!("{primera}"); // último uso de primera: su préstamo termina aquí
lineas.push(String::from("c")); // ya nadie lee: se puede escribir
```

Es el mismo código de antes con dos líneas intercambiadas. Antes chocaba porque `primera` se usaba **después** del `push`; ahora no.

*Diagrama: **El préstamo dura hasta el último uso.** El mismo código en dos versiones, con una barra por cada préstamo (azul, de lectura; naranja, de escritura). A la izquierda, la barra de `primera` llega hasta la línea 5 y el `push` de la línea 4 escribe cuando todavía está abierta: las barras se solapan y hay error `E0502`. A la derecha, `println` pasa a la línea 4, la barra de lectura termina ahí y el `push` de la línea 5 ya no choca con nadie.* ([ver el diagrama](https://aaramirez.github.io/rust/05-prestamos-y-lifetimes.html#05-diagrama-2))

> **Laboratorio interactivo: El verificador de préstamos con flechas: elige un escenario y mira dónde chocan los préstamos**
>
> Elige uno de seis escenarios y mueve el control «La ejecución va por la línea» (o usa Paso y Atrás). A la izquierda ves el código real; a la derecha, una barra por cada préstamo, azul si lee, naranja si escribe, verde punteada si se lleva al dueño. Arriba, las flechas van de cada referencia a su dueño, y se ponen en rojo cuando dos préstamos vivos chocan. Los mensajes son los que da el compilador (Rust 1.100.1, con la ruta abreviada). Compara los escenarios 2 y 5: el mismo código con dos líneas cambiadas de orden.
>
> Se usa en la página: https://aaramirez.github.io/rust/05-prestamos-y-lifetimes.html#05-lab-1

Los escenarios 4 y 6 enseñan dos casos que sorprenden. En el 4, **mover** un valor también choca con un préstamo vivo (`E0505`): pasar `texto` a otra función le cambia el dueño, y los que lo tenían prestado quedarían apuntando a un lugar que ya no es suyo. En el 6, `lineas.push(lineas.len().to_string())` compila aunque parezca tener un `&mut` y un `&` a la vez: los **préstamos de dos fases** (*two-phase borrows*) reservan primero el acceso exclusivo y lo activan solo después de evaluar los argumentos. Es un permiso explícito del compilador, no un descuido. Todo lo demás, la regla se cumple a rajatabla.

### Práctica (en el navegador): Rompe y arregla un préstamo en el Rust Playground

Abre el [Rust Playground](https://play.rust-lang.org/) (público, gratuito y sin registro). Borra lo que haya y pega este programa:

```
fn main() {
    let mut lineas = vec![String::from("a"), String::from("b")];
    let primera = &lineas[0];
    lineas.push(String::from("c"));
    println!("{primera}");
}
```

1. Pulsa *Run*. Lee el error completo, sobre todo las tres marcas (`immutable borrow occurs here`, `mutable borrow occurs here` y `immutable borrow later used here`).
2. Intercambia las líneas del `push` y del `println!` y pulsa *Run* otra vez.
3. Quita el `println!` por completo. ¿Compila? ¿Por qué?
4. Cambia `let primera = &lineas[0];` por `let primera = lineas[0].clone();` y vuelve al orden original. En el menú *Tools* puedes pasar el código por *Clippy* (el revisor que avisa de errores comunes y de código poco idiomático) y por *Rustfmt* (el formateador que ordena el estilo).

**Qué observar:** el primer intento da `E0502`; al reordenar compila, porque el préstamo de `primera` termina en su último uso. Sin el `println!` también compila: nadie usa `primera` después del `push`, así que su préstamo ni siquiera llega a vivir lo suficiente para chocar. Con `.clone()` compila en cualquier orden, a cambio de copiar el texto. El Playground puede tener una versión del compilador distinta de la de tu máquina: las palabras del mensaje pueden variar un poco, no la idea.

## Lifetimes: cuánto vive una referencia

La regla de los lectores y el escritor cuida el uso *a la vez*. Falta cuidar lo que pasa cuando el **dueño** desaparece. Un **lifetime** (*lifetime*, tiempo de vida) es la región del programa durante la cual una referencia es válida. Cada valor vive desde que se crea hasta que su dueño sale de alcance; cada referencia vive, como máximo, mientras viva ese valor. La regla de oro es una sola: **una referencia nunca puede vivir más que el valor al que apunta.**

```
fn main() {
    let referencia;
    {
        let linea = String::from("2026-11-27T19:40:02-05:00 ERROR pedidos");
        referencia = &linea;
    }                          // aquí `linea` sale de alcance y se libera
    println!("{referencia}");  // ¿a qué apunta ahora?
}
```

En C, un puntero así se llama **puntero colgante** (*dangling pointer*): sigue guardando una dirección, pero el bloque que había ahí ya no es suyo. Leerlo es el error clásico de *usar memoria liberada*; en un servidor de producción es la clase de fallo detrás de muchas vulnerabilidades, y explotarlo es el tema de [Seguridad informática, capítulo 3](https://aaramirez.github.io/seguridad-informatica/03-errores-de-memoria.html). En Rust, el programa **no compila**:

```
error[E0597]: `linea` does not live long enough
 --> e0597.rs:5:22
  |
4 |         let linea = String::from("2026-11-27T19:40:02-05:00 ERROR pedidos");
  |             ----- binding `linea` declared here
5 |         referencia = &linea;
  |                      ^^^^^^ borrowed value does not live long enough
6 |     }
  |     - `linea` dropped here while still borrowed
7 |     println!("{referencia}");
  |                ---------- borrow later used here
```

El compilador comparó dos regiones: `linea` vive hasta la llave de la línea 6, y `referencia` se usa en la línea 7. Como el préstamo es más largo que el dueño, lo rechaza. El mensaje tiene otra vez tres marcas: dónde se declaró el dueño, dónde murió y dónde se usó de todos modos.

> **Laboratorio interactivo: Una referencia que sobrevive a su dueño: el error que en C sería un fallo en producción**
>
> Elige uno de cuatro programas y avanza con Paso (o Iniciar). A la izquierda está el código; a la derecha, la pila con las variables y el montículo con los bloques; las flechas azules son dueños y las verdes, préstamos. Cuando un bloque se libera, se desvanece con la línea donde ocurrió, y la flecha que sigue apuntando a él se pone naranja y punteada. El texto del bloque se abrevia con «…». Cambia «Quién lo ejecuta» a «El mismo programa en C (simulado)» para ver qué haría el mismo programa sin verificador de préstamos: lee memoria liberada sin aviso. Esa parte es una simulación ilustrativa, no una medición. Los mensajes de Rust son los reales.
>
> Se usa en la página: https://aaramirez.github.io/rust/05-prestamos-y-lifetimes.html#05-lab-2

Hay una variante más sutil, que los programadores nuevos escriben mucho: **devolver una referencia a una variable local**.

```
fn crear<'a>() -> &'a String {
    let s = String::from("hola");
    &s
}
```

`s` vive solo dentro de `crear`; al terminar la función se libera, y la referencia que sale iría a parar a quien llamó, apuntando a un lugar vacío. El compilador lo detiene con `E0515` y un mensaje que lo dice claro: «devuelve una referencia a datos que son de la función actual» (*returns a reference to data owned by the current function*). La solución casi siempre es **devolver el valor y no la referencia**: `fn crear() -> String { … s }` mueve el dueño hacia afuera (programa 4 del laboratorio) y el bloque sigue vivo en manos de quien lo recibe.

## Anotaciones de lifetime y las reglas de elisión

A veces el compilador no puede saber de quién depende una referencia que sale de una función. Este programa de dos entradas y una salida es el ejemplo clásico:

```
fn la_mas_larga(a: &str, b: &str) -> &str {
    if a.len() >= b.len() { a } else { b }
}
```

```
error[E0106]: missing lifetime specifier
 --> e0106.rs:1:38
  |
1 | fn la_mas_larga(a: &str, b: &str) -> &str {
  |                    ----     ----     ^ expected named lifetime parameter
  |
  = help: this function's return type contains a borrowed value, but the signature does not say whether it is borrowed from `a` or `b`
help: consider introducing a named lifetime parameter
  |
1 | fn la_mas_larga<'a>(a: &'a str, b: &'a str) -> &'a str {
  |                ++++     ++          ++          ++
```

La función devuelve **una de las dos** referencias, y la firma no dice cuál. Sin saberlo, el compilador no puede comprobar que el resultado no vivirá más que su dueño. Hay que decirlo con una **anotación de lifetime** (*lifetime annotation*), un nombre con apóstrofo como `'a`:

```
fn la_mas_larga<'a>(a: &'a str, b: &'a str) -> &'a str {
    if a.len() >= b.len() { a } else { b }
}
```

Léelo así: «para algún lifetime `'a`, las dos entradas viven al menos `'a`, y la salida vive como mucho `'a`». En la práctica, `'a` será **el más corto de los dos**. Lo importante es esto: **una anotación no cambia cuánto vive nada.** No alarga ni acorta ningún valor. Solo **describe una relación** entre las referencias, y el compilador la usa para verificar que la relación se cumple en cada llamada. Es documentación que el compilador comprueba.

La mayoría de las veces no escribes lifetimes, porque el compilador aplica tres **reglas de elisión** (*lifetime elision*, omitir): las que completan casi todas las firmas sin que escribas nada. Son tres, y están en el libro oficial de Rust:

1. Cada referencia en los **parámetros** recibe su propio lifetime: `fn f(a: &str, b: &str)` se lee `fn f<'a, 'b>(a: &'a str, b: &'b str)`.
2. Si hay **exactamente un** lifetime de entrada, el resultado recibe ese: `fn primera_palabra(t: &str) -> &str` es `fn primera_palabra<'a>(t: &'a str) -> &'a str`.
3. Si hay varios, pero uno es `&self` o `&mut self` (un método), el resultado recibe el lifetime de `self`.

Si después de las tres reglas queda alguna referencia sin lifetime, es el error `E0106` de arriba y hay que anotar a mano.

*Diagrama: **Cómo deduce el compilador los lifetimes.** Un árbol de decisión sobre una función con referencias en la firma y en el resultado. La regla 1 se aplica siempre. Si hay un solo lifetime de entrada, la regla 2 se lo da al resultado. Si no, y es un método con `&self` o `&mut self`, la regla 3 le da el de `self`. Si ninguna se cumple, error `E0106`: hay que escribir el lifetime, como en `la_mas_larga`.* ([ver el diagrama](https://aaramirez.github.io/rust/05-prestamos-y-lifetimes.html#05-diagrama-3))

Una estructura que **guarda** una referencia también necesita nombrar su lifetime, porque el compilador tiene que saber de quién depende cada instancia. Es exactamente el caso de la `Linea` de Gonzalo, la pieza central del analizador:

```
pub struct Linea<'a> {
    pub hora: &'a str,
    pub nivel: Nivel,
    pub servicio: &'a str,
    pub evento: Evento<'a>,
}

pub fn leer_linea(texto: &str) -> Result<Linea<'_>, ErrorDeLinea> { /* … */ }
```

El `<'a>` dice: «una `Linea` toma prestado un texto, y no puede vivir más que ese texto». En la firma de `leer_linea` hay una sola entrada con referencia, así que la regla 2 conecta el resultado con ella. El `'_` es la forma de decir «el lifetime de siempre, deducido por elisión», que se escribe cuando el tipo lleva un parámetro de lifetime y no quieres nombrarlo. Compila porque el texto vive en el que llama, y `Linea` solo lo mira.

Hay un lifetime especial, **`'static`**, que significa «vive todo el programa». Los literales de texto (`"INFO"`) son `&'static str`: están dentro del propio ejecutable y nunca se liberan. Por eso el error `FaltaCampo(&'static str)` de la biblioteca puede llevar el nombre del campo sin pedir prestado nada a nadie.

*Diagrama: **Una línea del registro y la `Linea` que la toma prestada.** Arriba, el texto de una línea dividido en sus campos: en azul los `&str` que apuntan al texto original (hora, servicio, método y ruta); en verde los valores ya convertidos que no dependen de él (el nivel, el estado 503 y los 2003 ms). Abajo, la estructura que los agrupa, y a la derecha, las barras de duración: el texto vive más que la `Linea`, y por eso el lifetime `'a` nunca la deja sobrevivirlo. Si el texto se suelta antes, el error es `E0505`.* ([ver el diagrama](https://aaramirez.github.io/rust/05-prestamos-y-lifetimes.html#05-diagrama-4))

Hay una consecuencia práctica que conviene entender: mientras exista una `Linea`, **el texto de donde salió no puede soltarse ni modificarse**. Es el mismo préstamo de antes, solo que ahora vive dentro de una estructura:

```
error[E0505]: cannot move out of `texto` because it is borrowed
 --> src/main.rs:6:10
  |
4 |     let texto = String::from("2026-11-27T19:40:02-05:00 ERROR pedidos POST /api/v1/pedidos 503 2003ms");
  |         ----- binding `texto` declared here
5 |     let linea = leer_linea(&texto).unwrap();
  |                            ------ borrow of `texto` occurs here
6 |     drop(texto);
  |          ^^^^^ move out of `texto` occurs here
7 |     println!("{}", linea.servicio);
  |                    -------------- borrow later used here
```

(Ese `unwrap` es de un programa de prueba, no del proyecto: el estilo del analizador, que explica el [capítulo de errores](https://aaramirez.github.io/rust/08-errores.html), no lo usa.) El laboratorio de la sección siguiente deja probarlo con las doce líneas del registro de muestra.

## Slices

Un **slice** (*slice*, rebanada) es una **vista sobre una porción contigua** de datos que son de otro: un trozo de un texto, de un `Vec` o de un arreglo. No es dueño de nada, y no copia nada. Los dos que más verás:

- **`&str`**, un slice de texto. Es lo que son los literales y lo que devuelven `split_whitespace`, `split_once` o `trim`.
- **`&[T]`**, un slice de una lista de elementos de tipo `T`. Una función que acepta `&[String]` funciona igual con un `Vec<String>`, un arreglo o un trozo.

Se crean con un rango sobre un dueño:

```
let linea = String::from("ERROR pedidos");
let nivel: &str = &linea[0..5];     // "ERROR"
let servicio: &str = &linea[6..];   // "pedidos"
```

Por dentro, un slice son **dos números**: un puntero al primer byte y una longitud. Por eso mide 16 bytes en un sistema de 64 bits (lo medimos con `size_of`: 16), sin importar si apunta a 5 bytes o a 5 millones. Un `String`, en cambio, guarda además su **capacidad**: puntero, longitud y capacidad, tres números. El `&str` que se obtiene de un `String` apunta *dentro* del bloque del `String`, sin tocarlo.

*Diagrama: **Un slice es un puntero y una longitud.** Arriba, en el montículo, 13 casillas con `ERROR pedidos`. Abajo, la `String` guarda puntero, longitud 13 y capacidad 13 (la que crea `String::from`: justa, sin casillas libres), y es la dueña del bloque. Los slices `nivel` (puntero al byte 0, longitud 5) y `servicio` (puntero al byte 6, longitud 7) apuntan al mismo bloque: no copian nada, y no son dueños.* ([ver el diagrama](https://aaramirez.github.io/rust/05-prestamos-y-lifetimes.html#05-diagrama-5))

Hay dos detalles que conviene saber. Primero, los índices de un `&str` son **bytes**, no letras, y el texto está en **UTF-8** (*Unicode Transformation Format*, una codificación de texto que usa de 1 a 4 bytes por carácter): una letra como la `é` de «réplica» ocupa 2 bytes. Cortar por la mitad de una letra no es un error de compilación, sino un **pánico** (*panic*, la parada de emergencia de un programa en Rust) al ejecutar: `end byte index 2 is not a char boundary; it is inside 'é' (bytes 1..3 of string)`. Casi siempre los slices se obtienen con funciones que respetan las letras (`split_once`, `trim`, `strip_suffix`), no con números a mano. Segundo, un `&String` se convierte solo en `&str` cuando una función lo pide (es una *conversión por desreferencia*): por eso las funciones reciben `&str` y aceptan las dos cosas, y por eso `leer_linea(&texto)` funciona con un `String`.

Las funciones del analizador las usan todo el tiempo. La que separa la primera palabra del resto de una línea devuelve **dos slices**, sin reservar nada:

```
fn partir(texto: &str) -> (&str, &str) {
    match texto.split_once(' ') {
        Some((a, b)) => (a, b.trim_start()),
        None => (texto, ""),
    }
}
```

Y la prueba de la biblioteca lo comprueba midiendo direcciones de memoria: el texto del servicio empieza exactamente 31 bytes después del inicio del texto original.

```
#[test]
fn no_copia_el_texto() {
    let texto = String::from("2026-11-27T19:39:58-05:00 INFO pedidos GET /api/v1/pedidos 200 41ms");
    let l = leer_linea(&texto).unwrap();
    let inicio = texto.as_ptr() as usize;
    assert_eq!(l.servicio.as_ptr() as usize - inicio, 31);
}
```

El programa `cap05_slices` hace lo mismo con la quinta línea del registro (el 503 de las 19:40:02) y muestra, por cada campo, el desplazamiento y la longitud. Mide además cuánto costaría copiar: las 12 líneas de la muestra necesitarían **46 bloques nuevos** de memoria con `String`; con slices, ninguno. Con el registro completo de la noche (180.000 peticiones, cuatro campos de texto cada una, más los mensajes) serían unos 720.000.

> **Laboratorio interactivo: El analizador sin copias: corta cada línea del registro en slices `&str` y mira que todas apuntan al mismo texto**
>
> Elige una de las 12 líneas de `registros/muestra.log`. El laboratorio la corta igual que `leer_linea` y muestra, en bytes, dónde empieza y cuánto mide cada campo: el desplazamiento dentro del archivo es el puntero del slice. Cambia «Cómo se guardan los campos» a `String` para ver que cada campo de texto pasa a ser un bloque nuevo, con su copia. Y pulsa «Soltar el texto original»: con slices el compilador lo rechaza (`E0505`), con copias es inofensivo. Los desplazamientos salen del archivo real, medidos en UTF-8 (en la línea 4, la `é` de «réplica» pesa 2 bytes).
>
> Se usa en la página: https://aaramirez.github.io/rust/05-prestamos-y-lifetimes.html#05-lab-3

### Práctica (en la terminal): Mide con tu computadora si el analizador copia el texto

Necesitas Rust (lo instala el [capítulo 3](https://aaramirez.github.io/rust/03-herramientas.html)) y el proyecto `analizador-rs`, que se descarga de [analizador-rs.zip](https://aaramirez.github.io/rust/analizador-rs.zip) y se descomprime. Los comandos se corren desde la carpeta del proyecto (la que tiene `Cargo.toml`). La primera vez, `cargo` baja de internet las dependencias de los ejemplos, y tarda unos minutos.

```
cargo run --example cap05_slices
cargo run --example cap05_prestamos
cargo test no_copia
```

1. Corre `cap05_slices`. Anota el desplazamiento de `servicio` (es 326) y compruébalo: la línea 5 empieza en el byte 294, y `servicio` está 32 bytes después, tras la hora, el espacio, `ERROR` y otro espacio.
2. Abre `examples/cap05_slices.rs` y cambia `nth(4)` por `nth(3)` (la línea del aviso de la réplica 9). Corre otra vez. ¿Qué campos salen ahora, y por qué?
3. Corre `cap05_prestamos` y lee su código: busca dónde hay dos lectores a la vez y dónde un escritor. Agrega al final de `main`, después del `if let`, la línea `let otra = &mut lineas;` seguida de `println!("{:?}", lineas);` y una última `otra.push(String::new());`. Corre y lee el error.
4. Corre `cargo test no_copia`: es la prueba de la biblioteca que mide los 31 bytes.

**Qué observar:** `servicio` vale 326 porque es un puntero **dentro** del texto original: nadie copió nada. En la línea 4 (un mensaje), la `é` de «réplica» pesa 2 bytes, y por eso el mensaje mide más bytes que letras. En el paso 2 solo salen `hora` y `servicio`, porque esa línea es un mensaje y no una petición: no tiene método ni ruta. El paso 3 da `E0502`: la última línea necesita `lineas` mientras `otra` sigue viva. La prueba del paso 4 pasa en una fracción de segundo.

## Punteros inteligentes: `Box`, `Rc` y `RefCell`

Las referencias cubren la mayoría de los casos, pero no todos: hay valores que necesitan vivir en el montículo con un tamaño que se decide al ejecutar, valores que **dos dueños** necesitan a la vez y valores que hay que modificar aunque solo haya referencias de lectura. Para eso la biblioteca estándar ofrece **punteros inteligentes** (*smart pointers*): estructuras que se comportan como una referencia pero además **son dueñas** de lo que apuntan, y lo liberan al salir de alcance. Los tres básicos son `Box`, `Rc` y `RefCell`.

*Diagrama: **Tres punteros inteligentes, tres problemas.** A la izquierda, `Box<T>`: un solo dueño en la pila, con el valor en el montículo. En el centro, `Rc<T>`: varios dueños apuntan a un bloque que guarda un contador de dueños (fuertes) y de observadores (débiles); un `Weak` mira sin mantener vivo el valor. A la derecha, `RefCell<T>`: el valor lleva una marca de préstamo que se comprueba al ejecutar, no al compilar.* ([ver el diagrama](https://aaramirez.github.io/rust/05-prestamos-y-lifetimes.html#05-diagrama-6))

**`Box<T>`** (*box*, caja) es el más simple: pone un valor en el montículo y deja en la pila solo un puntero (8 bytes en 64 bits). Tiene un solo dueño, y cuando ese dueño sale de alcance, libera el bloque. Se usa para **tipos que se contienen a sí mismos**, que sin indirección tendrían tamaño infinito. El filtro de líneas de Gonzalo, que combina condiciones con «y» y «no», es un ejemplo:

```
enum Condicion {
    EstadoDesde(u16),
    MasLentaQue(u32),
    Y(Box<Condicion>, Box<Condicion>),
    No(Box<Condicion>),
}
```

Sin los `Box`, el compilador responde `E0072`: «el tipo recursivo `Condicion` tiene tamaño infinito» y sugiere la solución, insertar un `Box`. Con ellos, una `Condicion` mide 24 bytes (lo medimos), porque cada `Box` pesa solo 8. Hablaremos de este tipo `enum` con detalle en el [capítulo siguiente](https://aaramirez.github.io/rust/06-structs-y-enums.html).

**`Rc<T>`** (*reference counted*, de conteo de referencias) permite **varios dueños** de un mismo valor. Guarda el valor en el montículo con un **contador**: `Rc::clone(&a)` no copia el valor, solo suma 1 al contador y entrega otro dueño; cuando un dueño sale de alcance, resta 1; cuando el contador llega a 0, el valor se libera. Es la estrategia que usan Python (con un recolector de ciclos de apoyo) y Swift para su memoria (capítulo [Por qué Rust no necesita recolector](https://aaramirez.github.io/rust/02-memoria.html)); en Rust es **opcional**, para lo que de verdad es compartido, y se nota porque escribes `Rc::clone`.

Dos cosas importantes. Primero, un `Rc` solo da acceso de **lectura**: `a.push('y')` sobre un `Rc<String>` da el error `E0596`. Segundo, no es seguro entre hilos: enviar un `Rc` a otro hilo da `E0277` («`Rc<i32>` cannot be sent between threads safely»), y su versión para hilos, `Arc`, es el tema del [capítulo 9](https://aaramirez.github.io/rust/09-concurrencia.html).

Un `Rc` tiene dos contadores. Los **fuertes** (*strong*) mantienen vivo el valor. Los **débiles** (*weak*, creados con `Rc::downgrade`) no: un `Weak` permite *preguntar* si el valor sigue ahí con `upgrade()`, que devuelve `Some(Rc)` o `None`. Sirven para estructuras con ciclos, como un árbol donde el hijo apunta al padre: si el hijo tuviera un `Rc` fuerte al padre y el padre uno al hijo, ninguno llegaría nunca a 0 y la memoria quedaría **filtrada** (*leaked*): Rust no lo considera un error de seguridad, pero es una pérdida de memoria real.

> **Laboratorio interactivo: `Rc` animado: clona y suelta referencias y mira el contador**
>
> Pulsa «Rc::clone» para sumar dueños, «Rc::downgrade» para crear un `Weak` y haz clic en una variable de la pila para soltarla (`drop`). El bloque del montículo muestra el contador de fuertes y el de débiles. Suelta todos los dueños fuertes: el valor se libera con la línea del programa que lo hizo. Con un `Weak` vivo, `upgrade()` devuelve `None` después de eso. A la izquierda se va escribiendo el programa con tus acciones.
>
> Haz clic en una variable de la pila para soltarla (`drop`). Las clonaciones parten de un dueño que siga vivo.
>
> Se usa en la página: https://aaramirez.github.io/rust/05-prestamos-y-lifetimes.html#05-lab-4

**`RefCell<T>`** resuelve el caso opuesto: modificar un valor aunque solo haya referencias de lectura (se llama **mutabilidad interior**, *interior mutability*). No *salta* la regla de «muchos lectores o un escritor»: la **comprueba al ejecutar** en lugar de al compilar. `borrow()` entrega un lector y `borrow_mut()` un escritor; el `RefCell` cuenta cuántos hay, y si se rompe la regla el programa entra en **pánico** (`RefCell already borrowed`) en vez de dar un error de compilación. Existe `try_borrow_mut()`, que devuelve un `Result` en lugar de entrar en pánico.

Se combinan: `Rc<RefCell<T>>` es un valor con varios dueños **y** modificable, en un solo hilo. Es la solución tentadora, y por eso la sección siguiente aconseja no ir directo a ella.

### Práctica (en la terminal): Mira el contador de `Rc` y el choque de un `RefCell`

Desde la carpeta del proyecto `analizador-rs`:

```
cargo run --example cap05_rc
cargo run --example cap05_box
```

1. Corre `cap05_rc` y sigue los contadores: sube a 4 cuando hay tres peticiones y baja a 1 al soltarlas.
2. Abre `examples/cap05_rc.rs` y pon en comentario la línea `drop(peticiones);`. Corre otra vez. ¿Qué cuenta ahora «tras soltarlas», y qué devuelve `upgrade()` al final de la parte 2?
3. Vuelve a dejar el `drop`. Después, reemplaza todo el bloque `match otro_lector.try_borrow_mut() { … }` por la línea `otro_lector.borrow_mut().push(String::from("tarde"));` y corre. Lee el mensaje de pánico.
4. Corre `cap05_box` y mira los tres tamaños del final.

**Qué observar:** en el paso 1 el contador pasa por 1, 4 y 1. Sin el `drop` del paso 2, las peticiones siguen vivas hasta el final de `main`: el contador sigue en 4, y como todavía hay dueños fuertes, el `upgrade()` de después de `drop(servicio)` devuelve `Some` y no `None`. El paso 3 no falla al compilar: entra en pánico al ejecutar con `RefCell already borrowed`. Con `try_borrow_mut` (el programa original), el mismo choque se trata como un valor normal. En `cap05_box`, un `Box<Condicion>` mide 8 bytes, una `Condicion` mide 24 y una referencia, 8.

## Cómo pelear menos con el verificador de préstamos

Casi todos los que empiezan con Rust se pelean con el verificador de préstamos durante unas semanas. La buena noticia es que sus errores son pocos y se repiten, y hay un puñado de arreglos que sirven casi siempre.

**Lee el mensaje de arriba abajo.** Casi todos los errores de préstamos dan tres marcas: dónde nació el préstamo, dónde chocó otro uso y dónde se usó el primero otra vez. Antes de cambiar nada, mira esas tres líneas. El compilador no se equivoca sobre lo que ve; lo que a veces no ve es tu intención.

**Acorta el préstamo o devuelve el dueño.** Reordena el código para que la referencia muera antes del choque, o encierra el uso en un bloque `{ … }`; y si una función crea el valor, que lo devuelva en vez de devolver una referencia (programa 4 del laboratorio de lifetimes).

**Clona cuando sea barato.** `.clone()` es una copia explícita, y a veces es la solución correcta: copiar una cadena corta no se nota. No es pecado, es una decisión visible. Si el **perfilador** (*profiler*, la herramienta que mide dónde gasta tiempo el programa) dice que es un cuello de botella, entonces se reemplaza por un préstamo.

**Usa índices, no referencias a elementos.** En lugar de guardar `&lineas[0]` mientras modificas la lista, guarda la posición `0` y vuelve a mirar cuando la necesites. Para modificar dos elementos a la vez, `split_at_mut` entrega dos slices exclusivos que no se solapan.

**Que la estructura sea dueña por ahora.** Un `String` en un campo es más fácil que un `&'a str`, porque no arrastra lifetimes por todas las firmas. La `Linea` del analizador usa slices porque el costo medido de copiar importa; la mayoría de las estructuras de una aplicación no lo necesitan.

**Comparte de verdad solo cuando el dato es compartido.** `Rc` y `RefCell` son útiles, pero rehuir la regla con `Rc<RefCell<…>>` en todas partes suele ser señal de que el diseño se puede cambiar. En C++ o en Python ese estilo es normal; en Rust, es la excepción que se justifica.

Con asistentes de inteligencia artificial, desconfía del «arreglo» que agrega `.clone()`, `Rc` o `RefCell` por todas partes: compila, pero a veces es peor. Pídele que **explique** qué préstamo chocaba, y decide tú. El método general está en [Ingeniería de software](https://aaramirez.github.io/desarrollo-de-aplicaciones/07-manejo-de-errores.html) y el [capítulo 11](https://aaramirez.github.io/rust/11-unsafe-y-ffi.html) trae prompts para Rust.

> **En la práctica.** Cuando una empresa migra un componente de C o C++ a Rust, la pregunta típica de las primeras semanas es la de este capítulo: «¿por qué no me deja guardar esta referencia?». Las bibliotecas que analizan texto o formatos binarios, como un analizador de registros, de configuración o de paquetes de red, son donde mejor encaja `&'a str`: leer un archivo grande una vez y repartir slices del mismo bloque, sin copiar, es justo lo que en C se hace con punteros y mucha disciplina. En Rust, la disciplina la pone el compilador. El costo es que hay que pensar cuánto vive cada cosa, y el beneficio es que una `Linea` nunca puede quedar apuntando a un texto liberado.

## Lo que te llevas

**Compartir para leer o prestar en exclusiva para escribir, nunca las dos cosas a la vez.** El problema del analizador de Gonzalo era leer 12 MB de registros sin copiar cada campo y sin riesgo de apuntar a memoria liberada. La respuesta son los **préstamos**: `&T` permite muchos lectores, `&mut T` permite un solo escritor, y el **verificador de préstamos** comprueba al compilar, sin costo al ejecutar, que ninguna referencia viva choque con otra ni sobreviva a su dueño. Cada referencia tiene un **lifetime**, que el compilador deduce casi siempre con las reglas de elisión y que tú anotas (`'a`) solo cuando una función o una estructura puede apuntar a varias cosas. Un **slice** es un puntero y una longitud sobre un trozo de datos de otro, y es por eso que `Linea<'a>` no copia nada: sus campos apuntan al texto. Cuando las referencias no alcanzan, `Box` pone un valor en el montículo con un solo dueño, `Rc` da varios dueños con un contador y `RefCell` mueve la comprobación de los préstamos al momento de ejecutar. Lo que sigue es modelar los datos: en el [capítulo 6](https://aaramirez.github.io/rust/06-structs-y-enums.html), cada línea del registro se convierte en un `enum`.

## Pruébate

### Pruébate

- **¿Qué regla cumplen siempre las referencias de Rust?**
  Respuesta: En cada momento, un valor tiene cualquier cantidad de referencias `&` (lectores) o exactamente una `&mut` (escritor), pero nunca las dos clases a la vez.
- **¿Por qué `let primera = &lineas[0]; lineas.push(…); println!("{primera}")` no compila, y por qué sí compila con el `println!` antes del `push`?**
  Respuesta: Porque `primera` sigue viva (se usa en el `println!`) cuando `push` pide acceso exclusivo; además `push` puede mover los elementos a un bloque nuevo y `primera` quedaría apuntando al viejo, ya liberado. Si el `println!` va antes, el préstamo termina en su último uso y ya no choca (préstamos no léxicos).
- **¿Qué hace una anotación de lifetime como `<'a>`?**
  Respuesta: No cambia cuánto vive nada: describe la relación entre las referencias de una firma (por ejemplo, «el resultado vive como mucho lo que la más corta de las entradas») para que el compilador la compruebe en cada llamada.
- **¿Cuándo no hace falta escribir un lifetime en una función?**
  Respuesta: Cuando las reglas de elisión lo deducen: si hay una sola referencia de entrada, el resultado recibe su lifetime; si es un método con `&self` o `&mut self`, el resultado recibe el de `self`.
- **¿Qué es un slice y por qué `&str` mide 16 bytes?**
  Respuesta: Una vista sobre una porción contigua de datos de otro: un puntero al primer byte y una longitud, dos números de 8 bytes en un sistema de 64 bits. No copia nada y no es dueño.
- **¿Para qué sirve cada uno: `Box`, `Rc` y `RefCell`, y cómo se evita que un ciclo de `Rc` filtre memoria?**
  Respuesta: `Box`: un valor en el montículo con un solo dueño (por ejemplo, tipos recursivos). `Rc`: varios dueños con un contador, liberado al llegar a cero. `RefCell`: modificar con referencias de lectura, comprobando las reglas de préstamo al ejecutar (pánico si se rompen). Un ciclo de `Rc` fuertes nunca llega a 0; se evita con `Weak` en el sentido que no debe mantener vivo (del hijo al padre).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué trait hace posible la **conversión por desreferencia** (*deref coercion*) y cómo se la puede dar a un tipo propio?
   Pista: busca `Deref` y «deref coercion» en el libro de Rust.
2. ¿Qué es un **puntero grueso** (*fat pointer*) y qué otros tipos de Rust lo son además de `&str` y `&[T]`?
   Pista: busca «dynamically sized types» en la referencia de Rust.
3. ¿Qué es un **reborrow** y por qué se puede pasar `&mut x` a una función y seguir usando `x` después?
   Pista: busca «reborrow» en la guía del compilador (rustc dev guide).
4. ¿Qué diferencia hay entre `Cell<T>` y `RefCell<T>`, y cuándo conviene cada una?
   Pista: lee la documentación del módulo `std::cell`.
5. ¿Qué es **Polonius** y qué casos rechazados hoy aceptaría?
   Pista: busca «Polonius» en el sitio del grupo de trabajo del compilador.
6. ¿Qué significa que un lifetime sea **covariante** y por qué `&'static str` se puede usar donde se pide un `&'a str`?
   Pista: busca «subtyping and variance» en el Rustonomicon.

## Para saber más

### Para saber más

- [El libro de Rust: referencias y préstamos](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html) · la explicación oficial de & y &mut, en inglés
- [El libro de Rust: validar referencias con lifetimes](https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html) · anotaciones, structs con referencias y las tres reglas de elisión, en inglés
- [El libro de Rust: slices](https://doc.rust-lang.org/book/ch04-03-slices.html) · &str y &[T], en inglés
- [El libro de Rust: punteros inteligentes](https://doc.rust-lang.org/book/ch15-00-smart-pointers.html) · Box, Rc y RefCell, en inglés
- [Rust 1.31 y la edición 2018](https://blog.rust-lang.org/2018/12/06/Rust-1.31-and-rust-2018/) · la versión que trajo los préstamos no léxicos, en inglés
- [El Rustonomicón: lifetimes](https://doc.rust-lang.org/nomicon/lifetimes.html) · el detalle fino de los lifetimes, en inglés

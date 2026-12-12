---
titulo: "Ownership y movimientos"
curso: "Rust"
posicion: "Capítulo 04 de 11"
url: https://aaramirez.github.io/rust/04-ownership.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Ownership y movimientos

*El analizador de Gonzalo Zambrano ya sabe que existe un archivo de registros, pero todavía no lo abre. Abrirlo plantea dos preguntas que en otros lenguajes se resuelven con disciplina o con un recolector: ¿quién cierra el archivo? y ¿quién libera el texto que se leyó? Rust las responde con una sola idea, el ownership: cada valor tiene un dueño, el dueño puede cambiar, y cuando el dueño sale de alcance el valor se libera, en esa línea y no después. Este capítulo recorre esa idea con un visualizador línea a línea, con los errores reales del compilador y con el analizador abriendo su primer archivo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/rust/04-ownership.html.

Gonzalo Zambrano, ingeniero de plataforma de Tienda Ejemplo, ya tiene Rust instalado y un proyecto que compila ([capítulo 3](https://aaramirez.github.io/rust/03-herramientas.html)). Ahora el analizador tiene que hacer su primer trabajo real: abrir `registros/pedidos-2026-11-27.log`, leerlo entero y entregarlo en un texto. Eso significa pedir memoria para el texto y pedirle al sistema operativo que abra un archivo, y las dos cosas hay que devolverlas. En C las devuelve el programador con `free` y `close`, y olvidarse de una es uno de los errores del [capítulo 1](https://aaramirez.github.io/rust/01-por-que-rust.html). En Java o Python las devuelve un recolector o un bloque `with`. En el [capítulo 2](https://aaramirez.github.io/rust/02-memoria.html) viste la tercera vía de Rust: liberar cuando el dueño sale de alcance. Aquí aprendes cómo funciona de verdad.

## Las tres reglas del ownership

> **Imagínalo así.** Imagina un casillero con una sola llave original. Quien tiene la llave es el único que puede abrirlo. Si se la entregas a otra persona, tú ya no puedes entrar (no sirve que la recuerdes de memoria: la llave ya no está contigo). Y cuando el dueño de la llave se va de la empresa, el casillero se vacía y se devuelve: no queda nadie a quien le toque limpiarlo después. Con esa imagen alcanza para las tres reglas.

El **ownership** (*ownership*, propiedad: quién es dueño de un valor) es el conjunto de reglas con que Rust decide cuándo se libera la memoria. Son tres, y casi todo el curso es consecuencia de ellas:

1. **Cada valor tiene un dueño**: una variable.
2. **Solo puede haber un dueño a la vez.**
3. **Cuando el dueño sale de alcance, el valor se libera.**

El **alcance** (*scope*) de una variable es la región del código en la que existe: desde su `let` hasta la llave `}` que cierra el bloque donde se declaró. Veámoslo con el valor más sencillo que vive en el montículo (*heap*) en lugar de la pila (*stack*): un texto. (Qué son la pila y el montículo, y por qué los valores de tamaño variable van al segundo, está en [Arquitectura del computador](https://aaramirez.github.io/arquitectura-del-computador/07-funciones-y-pila.html).)

```
fn main() {
    {
        let a = String::from("hola");   // a es la dueña del texto
        println!("{a}");
    }                                    // aquí `a` sale de alcance: el texto se libera
}
```

`String::from("hola")` pide un bloque de memoria en el montículo y copia ahí los cuatro caracteres. La variable `a`, que vive en la pila, guarda un **puntero** (*pointer*, la dirección del bloque) a ese bloque, y es su dueña. En la llave de cierre, `a` sale de alcance y Rust inserta la liberación del bloque, sin que escribas nada: en el caso normal el compilador sabe, mirando solo el código, en qué línea se libera cada valor (si un valor se mueve solo en una rama de un `if`, añade una marca en ejecución que decide si liberarlo). No hay recolector que decida cuándo, ni `free` que se pueda olvidar.

*Diagrama: **Las tres reglas del ownership.** 1) La variable `a`, en la pila, es dueña del bloque `"hola"` del montículo. 2) Con `let b = a;` el dueño pasa a `b` y `a` queda tachada: solo hay un dueño a la vez. 3) Cuando el dueño llega a la llave que cierra su alcance, el bloque se libera: queda atenuado y marcado.* ([ver el diagrama](https://aaramirez.github.io/rust/04-ownership.html#04-diagrama-1))

Las reglas parecen modestas, pero cierran los dos primeros errores clásicos del capítulo 1. Usar memoria liberada no pasa, porque no se puede usar una variable cuando su valor ya no existe. Liberar dos veces tampoco, porque solo el dueño libera y hay uno solo. Y la fuga por olvidar liberar tampoco se escribe sin querer, porque la liberación ocurre sola, salvo que la pidas a propósito (`mem::forget`) o armes ciclos de `Rc` (capítulo 5). Lo que cuesta es aprender a vivir con la regla dos: es lo que llena el resto del capítulo.

## Mover: asignar o pasar un valor cambia su dueño

¿Qué pasa si escribes esto?

```
fn main() {
    let a = String::from("hola");
    let b = a;
    println!("{b}");
}
```

En Python, `b = a` haría que los dos nombres apunten al mismo texto, y el recolector lo liberaría cuando nadie lo use. En C++, `b = a` copiaría el texto entero, creando un segundo bloque. Rust hace una tercera cosa: **mueve** (*move*) el valor. El dueño ahora es `b`; `a` deja de ser válida. En memoria solo se copian los datos de la pila (el puntero, la longitud y la capacidad del texto: 24 bytes), nunca el bloque del montículo: mover es barato, cuesta lo mismo con un texto de 4 bytes que con uno de 12 MB como el registro de la noche del incidente.

¿Por qué invalidar `a`? Porque si las dos variables siguieran siendo dueñas, al terminar el bloque cada una liberaría el mismo bloque: un **doble `free`** (el segundo error clásico). Rust lo evita de raíz: después de mover, el compilador no te deja tocar `a`.

Lo mismo ocurre al **pasar un valor a una función**: la función se queda con él, y se lo puede quedar para siempre o devolver. Cuando termina, si sigue siendo suya, lo libera.

```
fn consumir(s: String) {          // `s` es la nueva dueña
    println!("{s}");
}                                 // aquí `s` sale de alcance: se libera el texto

fn main() {
    let a = String::from("hola");
    consumir(a);                  // `a` se mueve a la función
    println!("listo");            // `a` ya no existe para main
}
```

Y al **devolver** un valor, el dueño sale de la función hacia quien la llamó, sin copiar nada:

```
fn crear() -> String {
    let s = String::from("hola");
    s                             // el dueño se mueve hacia afuera: no se libera aquí
}

fn main() {
    let a = crear();              // `a` recibe el valor
    println!("{a}");
}
```

El laboratorio siguiente muestra los dos efectos a la vez, línea a línea: la pila a la izquierda del dibujo, el montículo a la derecha, una flecha de cada variable al bloque de que es dueña.

> **Laboratorio interactivo: Visualizador de ownership: avanza línea a línea y mira quién es dueño de cada valor**
>
> Elige un programa y avanza con **Paso** (o «Atrás» para retroceder, o **Iniciar** para que avance solo). La pila muestra un marco por cada función con sus variables; el montículo muestra los bloques con su dueño. Un valor movido queda tachado y su casilla dice «movido»; un bloque liberado se desvanece y dice en qué línea. Es el mismo visualizador del capítulo 2. Empieza por «Mover» y mira qué pasa con `a`; después prueba «Pasar a una función» y fíjate en que el bloque se libera en la llave de cierre de la función, no en `main`; el último programa usa `mut` (*mutable*: una variable que se puede cambiar, solo si la declaras así). Los siete programas se comprobaron contra el ejemplo `cap04_dueno` (el orden de las liberaciones es el real, con Rust 1.100.1).
>
> Se usa en la página: https://aaramirez.github.io/rust/04-ownership.html#04-lab-1

Si a pesar de todo intentas usar `a` después de moverla, el compilador se niega, con un error que ya conoces por su forma ([capítulo 3](https://aaramirez.github.io/rust/03-herramientas.html)):

```
error[E0382]: borrow of moved value: `a`
 --> d.rs:4:16
  |
2 |     let a = String::from("hola");
  |         - move occurs because `a` has type `String`, which does not implement the `Copy` trait
3 |     let b = a;
  |             - value moved here
4 |     println!("{a}, {b}");
  |                ^ value borrowed here after move
  |
help: consider cloning the value if the performance cost is acceptable
  |
3 |     let b = a.clone();
  |              ++++++++
```

Se lee de arriba abajo: el tipo (`String`) no se puede copiar solo, el valor se movió en la línea 3 y se quiso usar en la 4. Esta es la historia completa en tres marcas. Es también lo que ofrece como solución: clonar. El laboratorio de abajo te deja probar tres programas con ese mismo error y tres formas de arreglarlos: clonar, cambiar el orden o **prestar** (*borrow*: dejar que otro código use el valor sin quedarse con él, con `&`; es el tema del capítulo 5).

> **Laboratorio interactivo: Usa un valor después de moverlo y mira el error del compilador**
>
> Elige uno de los tres programas y deja «Sin arreglo»: verás el error real que da `rustc` 1.100.1, con sus tres marcas (dónde se movió, dónde se usó, por qué). Después aplica cada arreglo (clonar, prestar con `&` o cambiar el orden) y mira que el compilador acepta el programa y qué imprime. Las líneas marcadas en verde son las que cambiaron. Los mensajes y las salidas se obtuvieron compilando y corriendo cada una de las doce combinaciones.
>
> Se usa en la página: https://aaramirez.github.io/rust/04-ownership.html#04-lab-2

Hay una variante frecuente: el movimiento dentro de un bucle. Si pasas `linea` a una función en cada vuelta, la primera vuelta la mueve y la segunda no tiene nada que pasar; el compilador lo dice con «value moved here, in previous iteration of loop». El laboratorio lo incluye como tercer programa.

## `Copy` y `Clone`: cuándo se copia y cuándo hay que pedirlo

Pero entonces, ¿por qué esto sí funciona?

```
let x = 5;
let y = x;
println!("{x} {y}");   // las dos valen 5
```

Porque un entero no tiene bloque en el montículo: vive entero en la pila, y copiarlo cuesta lo mismo que moverlo. Para esos tipos, Rust dispone del **trait** (*trait*, rasgo: una capacidad que un tipo puede tener) **`Copy`** (*Copy*, copia implícita: una marca que dice «este valor se puede duplicar byte a byte»): al asignarlos o pasarlos se copian, y el original sigue valiendo. Son `Copy` los enteros, los números de punto flotante, `bool`, `char`, las tuplas y arreglos hechos solo de tipos `Copy` y las referencias compartidas (`&T`, el tema del [capítulo 5](https://aaramirez.github.io/rust/05-prestamos-y-lifetimes.html)). Un `String` no lo es, y hay una razón de fondo: un tipo que libera algo al desaparecer no puede ser `Copy`, porque cada copia liberaría el mismo recurso. Por eso tampoco puedes escribir `#[derive(Copy)]` en un `struct` (*struct*, un tipo con campos con nombre) con un `String` dentro: el compilador responde con `E0204` (*this field does not implement `Copy`*).

Si de verdad quieres dos valores independientes, lo pides con **`Clone`** (*Clone*, clonar: copia explícita y completa): `a.clone()` pide un bloque nuevo y copia el contenido. Funciona, pero cuesta memoria y tiempo, y por eso Rust te lo hace escribir: en el código se ve dónde se paga una copia. Con un texto de 4 bytes no importa; con un registro de 12 MB, sí, y tampoco sería sensato clonarlo en cada vuelta de un bucle.

*Diagrama: **Mover, copiar y clonar.** Mover (`let b = a;`): un solo bloque, que pasa a `b`; `a` queda inválida y es gratis. Copiar (`let y = x;` con un entero): dos valores en la pila, sin montículo. Clonar (`let b = a.clone();`): dos bloques, cada uno con su dueño, a cambio de memoria y tiempo.* ([ver el diagrama](https://aaramirez.github.io/rust/04-ownership.html#04-diagrama-2))

En la práctica, la pregunta no es «¿clono o muevo?» sino «¿de verdad necesita ser dueña esta función?». Si la función solo quiere **leer** el texto, lo mejor no es ni mover ni clonar, sino prestar, y para eso están las referencias del capítulo 5. El diagrama siguiente anticipa la comparación:

*Diagrama: **Tres formas de pasar un valor a una función.** Mover (`consumir(linea)`): la función se queda con el valor y `main` lo pierde. Clonar (`consumir(linea.clone())`): se crea un segundo bloque y la función es dueña del duplicado, mientras `main` conserva el original. Prestar (`consumir(&linea)`): la función recibe una referencia al mismo bloque y `main` sigue siendo la dueña; es el tema del capítulo 5.* ([ver el diagrama](https://aaramirez.github.io/rust/04-ownership.html#04-diagrama-6))

Un caso donde esto se ve mucho: sacar un elemento de un vector. `let primera = lineas[0];` con un `Vec<String>` (*Vec*, vector: una lista que crece) no compila (`E0507`, *cannot move out of index*), porque dejaría un hueco en el vector: el compilador sugiere `&lineas[0]` (prestar) o `lineas[0].clone()` (copiar). La guía `guia/cap04.md` del proyecto trae los mensajes completos.

## `String` frente a `&str`

Hay dos tipos de texto en Rust, y confundirlos es lo primero que desconcierta. Un **`String`** (*String*, cadena con dueño) es un texto que puede crecer y que **es dueño** de su bloque en el montículo. En la pila ocupa 24 bytes: un puntero al bloque, la longitud (cuántos bytes usa) y la **capacidad** (cuántos bytes reservó, al menos tanto como la longitud). Un **`&str`** (*string slice*, «porción de cadena») es una **vista** de texto que alguien más posee: en la pila ocupa 16 bytes, un puntero y una longitud, y apunta a una parte de un bloque que no es suyo. No libera nada porque no es dueño de nada.

*Diagrama: **`String` frente a `&str` en memoria.** A la izquierda, en la pila, `s` es un `String` de 24 bytes: puntero, longitud 10 y capacidad 10. Apunta a un bloque del montículo con `hola mundo`. Debajo, `trozo` es un `&str` de 16 bytes, puntero y longitud 4, que apunta al mismo bloque: ve solo `hola`, sin copiar nada y sin ser dueño.* ([ver el diagrama](https://aaramirez.github.io/rust/04-ownership.html#04-diagrama-3))

Un literal de texto, como `"hola"` en el código, es un `&str`: apunta a un texto guardado en el propio programa, que vive tanto como el programa. Se obtiene un `String` de él con `String::from("hola")` o con `"hola".to_string()`. Y un `String` se presta como `&str` con `&s` (o con un trozo, `&s[0..4]`).

Una regla práctica para las funciones: **si solo lees el texto, recibe un `&str`**; si necesitas quedarte con él o modificarlo, recibe un `String`. Con `&str` la función acepta tanto literales como `String` prestados, y no obliga a quien llama a ceder nada. En el analizador, `leer_linea(texto: &str)` recibe un `&str` y devuelve una `Linea` cuyos campos son también `&str`: apuntan dentro del texto original, sin copiar (lo verás en el capítulo 5).

### Práctica (en el navegador): Mira el tamaño y la capacidad de un `String` y de un `&str` en el Rust Playground

Vas a medir lo que dice el texto: cuánto ocupan en la pila, cómo crece la capacidad y qué ve un trozo. Abre el [Rust Playground](https://play.rust-lang.org/) (gratuito y sin registro) y pega (`let mut` declara una variable que se puede cambiar, y `size_of` pregunta cuántos bytes ocupa un tipo):

```
use std::mem::size_of;

fn main() {
    println!("String: {} bytes", size_of::<String>());
    println!("&str:   {} bytes", size_of::<&str>());

    let mut s = String::from("hola");
    println!("longitud {} capacidad {}", s.len(), s.capacity());
    s.push_str(" mundo");
    println!("longitud {} capacidad {}", s.len(), s.capacity());

    let trozo = &s[0..4];
    println!("{trozo} ({} bytes)", trozo.len());
}
```

1. Pulsa **Run** y compara con lo que dice el diagrama.
2. Cambia `" mundo"` por un texto más largo y mira cómo cambia la capacidad. Cambia `0..4` por `0..11` y mira qué pasa (el programa se detiene con un *panic*: el trozo pasa del final del texto).
3. Agrega `let otra = s;` justo antes de `let trozo = …` y mira el error.

**Qué observar:** el `String` ocupa lo mismo (24 bytes) sea corto o largo: lo que crece es el bloque del montículo. Con 4 bytes de texto, la capacidad empieza en 4 y, al agregar seis más, pasa a 10 (la cantidad que reserva al crecer es un detalle de la implementación). El `&str` ocupa 16 bytes siempre. Y mover `s` con `let otra = s;` antes de usarla hace que el programa deje de compilar, con el `E0382` de este capítulo. Los tamaños de esta práctica son los de una máquina de 64 bits.

## `Drop`: el destructor que se llama solo

Cuando un dueño sale de alcance, ¿qué hace Rust exactamente? Llama a un método especial: el **destructor** (*destructor*), que en Rust se escribe implementando el trait **`Drop`** (*Drop*, «soltar»). Para un `String`, `Drop` libera el bloque; para un `Vec`, libera su bloque (y antes, suelta cada elemento); para un archivo, lo cierra. Todos los tipos de la biblioteca estándar lo implementan como corresponde, y tú también puedes hacerlo con tus tipos para ver *cuándo* se libera algo:

```
struct Marca {
    nombre: String,
}

impl Drop for Marca {
    fn drop(&mut self) {
        println!("  libera {}", self.nombre);
    }
}
```

El ejemplo `cap04_dueno` del proyecto usa esa `Marca` para imprimir cada creación y cada liberación, y recorre todos los casos de este capítulo (los mismos del visualizador). Fíjate en tres reglas que muestra:

- **Orden inverso.** Las variables locales se sueltan en el orden contrario al de su creación: la última en nacer es la primera en soltarse. Tiene sentido: lo último que se creó puede depender de lo anterior.
- **Reasignar suelta el valor viejo.** `f = Marca::nueva("f2")` crea el valor nuevo y, al asignarlo, libera el que había en `f`.
- **`drop(x)` suelta antes de tiempo.** `drop` es una función normal: recibe el valor (lo mueve hacia adentro) y, como no lo devuelve, se libera al terminar. No puedes llamar al método (`m.drop()`) porque el compilador lo prohíbe con `E0040`: así no habría forma de que un valor se liberara dos veces.

*Diagrama: **El orden en que se liberan los valores.** Las variables `d`, `e` y `f` se crean en ese orden; cada una vive hasta la llave final de `main`. Al llegar ahí se liberan en orden inverso: primero `f2` (el valor que quedó en `f`), después `d (copia)` (el de `e`) y al final `d`. Es lo que imprime `cap04_dueno` en su último paso.* ([ver el diagrama](https://aaramirez.github.io/rust/04-ownership.html#04-diagrama-4))

Una aclaración honesta: Rust garantiza que nunca se usa un valor liberado ni se libera dos veces, pero **no garantiza que `Drop` siempre se ejecute**. Es posible perder memoria a propósito, o por accidente con dos valores que se apuntan entre sí (el capítulo 5 lo muestra con `Rc`). Una fuga es un desperdicio, no un error de seguridad: por eso el lenguaje la permite. Lo que sí hace Rust, por omisión (con `panic = "unwind"`, el valor por omisión), es soltar los valores aunque el programa se interrumpa con un *panic*: al deshacer la pila de llamadas (*unwinding*), llama a `Drop` de cada valor que quedaba vivo.

### Práctica (en la terminal): Sigue al dueño en `cap04_dueno` y compara con el visualizador

Vas a correr un programa que imprime cada creación y cada liberación, y a leerlo junto a su código. Necesitas Rust y el proyecto `analizador-rs` ([descárgalo aquí](https://aaramirez.github.io/rust/analizador-rs.zip)). Todo desde la raíz del proyecto; la primera vez compila las dependencias de los ejemplos y necesita internet.

```
cargo run --example cap04_dueno
```

1. Abre `examples/cap04_dueno.rs` en un editor y recorre la salida con el código al lado.
2. En el paso 3, mira en qué momento sale «libera b» respecto a «de vuelta en main».
3. En el paso 10, busca el orden de las tres últimas líneas.
4. Cambia `consumir(c);` por `consumir(c.clone());` y corre de nuevo. Mira qué se imprime ahora en el paso 3 y en el 10.

**Qué observar:** «libera b» sale antes de «de vuelta en main», porque la función se queda el valor y lo suelta en su llave de cierre. Al final, las liberaciones salen en orden inverso (f2, luego «d (copia)», luego d). Con `clone()`, el paso 3 clona `b`, libera la copia dentro de la función y `c` sigue viva: en el paso 10 aparece una liberación más, «libera b», al final.

## RAII: archivos y conexiones que se cierran al salir de alcance

Todo lo anterior vale igual para recursos que no son memoria. **RAII** (*Resource Acquisition Is Initialization*, «adquirir un recurso es inicializarlo»: un valor es dueño de un recurso y lo libera al desaparecer) es el nombre que dio C++ a esta idea, y Rust la lleva a todo: un archivo (`File`), una conexión de red (`TcpStream`), un candado de exclusión mutua (*mutex*, el `MutexGuard` del capítulo 9) o una conexión a una base de datos son valores con dueño, y cuando el dueño sale de alcance se cierran. No hay `close()` que olvidar. Así se hace en otros lenguajes: en Python, un bloque `with`; en Java, `try-with-resources`; en Go, `defer`; en JavaScript, un `try`/`finally`. Todas exigen que *tú* lo escribas. En Rust, abrir un archivo deja siempre a un dueño a quien le toca cerrarlo (salvo que pidas lo contrario con `mem::forget` o armes ciclos de `Rc`).

Este es el momento en que el analizador abre su archivo:

```
use std::fs::File;
use std::io::{self, Read};

fn leer(ruta: &str) -> io::Result<String> {
    let mut archivo = File::open(ruta)?;      // `archivo` es la dueña del archivo abierto
    let mut texto = String::new();
    archivo.read_to_string(&mut texto)?;      // llena `texto` con el contenido
    Ok(texto)                                 // el texto se mueve a quien llamó
}                                             // aquí `archivo` sale de alcance: se cierra
```

(El `?` y el tipo `io::Result` son el tema del [capítulo 8](https://aaramirez.github.io/rust/08-errores.html): por ahora, `?` significa «si esto falla, devuelve el error enseguida».) Hay dos dueños en `leer`: `archivo`, que posee un archivo abierto en el sistema operativo, y `texto`, que posee un bloque del montículo. Al llegar a la llave de cierre, `archivo` se suelta y se cierra; `texto` ya se había movido al resultado, así que sobrevive y sigue vivo en quien llamó. Y lo importante: si `read_to_string` falla, el `?` sale de la función antes de tiempo, pero el archivo se cierra igual. El compilador coloca la liberación en cada salida posible.

*Diagrama: **RAII con el archivo de registros.** 1) `main` llama a `leer`. 2) `File::open` le pide al sistema operativo que abra el archivo, y la variable `archivo` queda como su dueña. 3) `read_to_string` pide el contenido. 4) En la llave que cierra `leer`, `archivo` sale de alcance y su `Drop` pide al sistema que cierre el archivo; después, `Ok(texto)` vuelve a `main`. Si el paso 3 falla, el `?` sale de `leer` y el paso 4 ocurre igual.* ([ver el diagrama](https://aaramirez.github.io/rust/04-ownership.html#04-diagrama-5))

> **Laboratorio interactivo: El analizador abre el archivo de registros: sigue al dueño del archivo y mira en qué línea se cierra solo**
>
> Elige un escenario y avanza con **Paso**. En «Todo sale bien» sigue a `archivo` hasta la llave de cierre de `leer`: ahí se cierra, antes de que `main` analice el texto. En «La lectura falla» mira cómo el `?` sale de la función en la línea 4 y el archivo se cierra igual, y en «El archivo no existe» comprueba que, si nunca se abrió, no hay nada que cerrar. El archivo abierto vive en el sistema operativo (la columna de la derecha); su dueño es la variable de la pila. Es una versión simplificada de `cap04_archivo`.
>
> Se usa en la página: https://aaramirez.github.io/rust/04-ownership.html#04-lab-3

Un detalle práctico: cuando un `File` se cierra al soltarse, los errores que el sistema pudiera dar al cerrar se ignoran. Para casi todo está bien, pero si escribes datos importantes y quieres estar seguro de que llegaron al disco, la documentación recomienda `sync_all`, que sí devuelve el error.

### Práctica (en la terminal): Mira cuándo se cierra el archivo, también cuando algo falla

Vas a correr `cap04_archivo`, que envuelve el `File` en un tipo propio que imprime «cerrado» cuando se suelta. Necesitas Rust y el proyecto `analizador-rs`. Desde la raíz del proyecto:

```
cargo run --example cap04_archivo
cargo run --example cap04_archivo -- registros/danado.log
cargo run --example cap04_archivo -- no-existe.log
cargo run --example cap04_archivo -- --invalido
```

1. En la primera corrida, mira el orden de «abierto», «leído» y «cerrado» respecto al resumen.
2. En la segunda, el archivo trae cuatro líneas dañadas: mira que se cierra igual y que el resumen cuenta cuatro ilegibles.
3. En la tercera, el archivo no existe: mira que no aparece «abierto» ni «cerrado».
4. En la cuarta, el programa crea un archivo con un byte inválido y la lectura falla: mira que aparece «cerrado» **antes** del mensaje de error.

**Qué observar:** «cerrado» sale siempre antes de que el programa analice el texto o muestre el error: el archivo se cierra en cuanto su dueño (`leer`) termina, sin importar por cuál salida. Cuando el archivo ni se abre, no hay nada que cerrar. El mensaje del sistema para la tercera corrida cambia con el idioma de tu sistema operativo; el resto es igual en todos.

> **En la práctica.** El error de «olvidar cerrar» es de los más comunes en servicios que corren por semanas. Si un servicio abre un archivo por petición y una rama de error se salta el `close`, cada petición fallida deja un **descriptor de archivo** (*file descriptor*) abierto: el sistema operativo da un número por cada archivo abierto, y cada proceso tiene un máximo. Tras miles de errores, el servicio ya no puede abrir nada y empieza a fallar por una causa que nada tiene que ver con la petición. En Rust, el valor que representa al archivo se suelta en cada salida de la función, incluidas las de error, y esa clase de fuga no se escribe sin querer. Lo mismo vale para las conexiones a una base de datos que se devuelven a un conjunto de conexiones al soltarse.

## Lo que te llevas

**Un dueño por recurso, liberado de forma determinista al salir de alcance (RAII).** El problema de Gonzalo era abrir un archivo y un texto sin dejar nada abierto ni sin liberar, y sin pagar un recolector. La solución son tres reglas: cada valor tiene un dueño, solo uno a la vez, y cuando sale de alcance se libera, en una línea que el compilador conoce. Asignar o pasar un valor lo **mueve**; los tipos pequeños como los enteros se **copian** solos; lo demás se duplica con `clone()` si de verdad se quiere. Un `String` es dueño de su texto y un `&str` solo lo mira. `Drop` es el destructor que se llama solo, en orden inverso, y RAII lo extiende a archivos y conexiones. El precio es que ya no se puede usar un valor después de moverlo, y hay veces en que mover es demasiado: solo queremos leer. Para eso están los préstamos: en el [capítulo 5](https://aaramirez.github.io/rust/05-prestamos-y-lifetimes.html) el analizador deja de copiar cada línea.

## Pruébate

### Pruébate

- **¿Cuáles son las tres reglas del ownership?**
  Respuesta: Cada valor tiene un dueño; solo puede haber un dueño a la vez; cuando el dueño sale de alcance, el valor se libera.
- **En `let b = a;` con `a: String`, ¿qué se copia y qué no? ¿Se puede usar `a` después?**
  Respuesta: Se copian los datos de la pila (puntero, longitud y capacidad, 24 bytes); el bloque del montículo no se toca. `a` queda movida y usarla da el error `E0382`.
- **¿Por qué Rust invalida `a` en lugar de dejar que las dos variables apunten al mismo bloque?**
  Respuesta: Porque cada una, al salir de alcance, liberaría el bloque: sería un doble `free`. Con un solo dueño, la liberación ocurre una sola vez.
- **¿Por qué `let y = x;` con un `i32` sí deja usar `x`, y con un `String` no?**
  Respuesta: Un entero implementa `Copy`: vive entero en la pila y se copia byte a byte. Un `String` es dueño de un bloque del montículo, no es `Copy`, y la asignación lo mueve.
- **¿Para qué sirve `clone()` y qué cuesta?**
  Respuesta: Para pedir una copia completa e independiente: reserva un bloque nuevo y copia el contenido. Cuesta memoria y tiempo, y por eso hay que escribirlo.
- **¿Qué diferencia hay entre un `String` y un `&str` en memoria?**
  Respuesta: Un `String` (24 bytes en la pila) es dueño de un bloque del montículo y puede crecer; un `&str` (16 bytes) es un puntero y una longitud que mira un texto ajeno y no libera nada.
- **Una función recibe un `String` por valor y lo usa. ¿En qué línea se libera el texto?**
  Respuesta: En la llave que cierra la función, porque ahí sale de alcance su parámetro, que es el dueño. No en `main`.
- **Tres variables locales se crean en el orden `a`, `b`, `c`. ¿En qué orden se liberan?**
  Respuesta: En el orden inverso: primero `c`, luego `b` y al final `a`.
- **¿Qué pasa con el archivo si `read_to_string(...)?` falla dentro de `leer`?**
  Respuesta: Se cierra igual: el `?` sale de la función, el valor `archivo` sale de alcance y su `Drop` lo cierra. No hace falta un `finally` ni un `close()`.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué hace `std::mem::forget` y por qué es una función segura aunque impide que se llame a `Drop`?
   Pista: busca «mem::forget» en la documentación de `std`.
2. ¿Cómo se consulta, y cómo se sube, el máximo de descriptores de archivo de un proceso en Linux o macOS?
   Pista: busca «ulimit -n» y «RLIMIT_NOFILE».
3. ¿Cómo se comparan el movimiento de Rust con `std::move` de C++?
   Pista: busca «C++ move semantics» y «Rust move vs C++ move».
4. ¿En qué orden se liberan los campos de un struct y los valores temporales de una expresión?
   Pista: busca «drop order» en la referencia de Rust.
5. ¿Qué pasa con los `Drop` cuando el programa se compila con `panic = "abort"` en lugar de `unwind`?
   Pista: busca «panic abort Cargo profile».

## Para saber más

### Para saber más

- [¿Qué es el ownership?](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html) · el capítulo 4 del libro oficial de Rust, en inglés
- [El trait Drop](https://doc.rust-lang.org/std/ops/trait.Drop.html) · la documentación del destructor, con el orden de liberación, en inglés
- [RAII en Rust by Example](https://doc.rust-lang.org/rust-by-example/scope/raii.html) · un ejemplo corto con Drop, en inglés
- [Error E0382](https://doc.rust-lang.org/error_codes/E0382.html) · el error de usar un valor movido, con ejemplos y arreglos, en inglés
- [Los traits Copy y Clone](https://doc.rust-lang.org/std/marker/trait.Copy.html) · qué tipos son Copy y por qué, en inglés
- [Ownership en el Rustonomicon](https://doc.rust-lang.org/nomicon/ownership.html) · la versión profunda de estas reglas, para cuando llegues al capítulo 11, en inglés

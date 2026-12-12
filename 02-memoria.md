---
titulo: "Por qué Rust no necesita recolector"
curso: "Rust"
posicion: "Capítulo 02 de 11"
url: https://aaramirez.github.io/rust/02-memoria.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Por qué Rust no necesita recolector

*Cada lenguaje responde de una manera a una pregunta: ¿quién devuelve la memoria que el programa ya no usa? C lo deja en manos del programador, Python cuenta cuántos usan cada objeto, Java y Go mandan un recolector, y Rust hizo algo distinto: el compilador decide, mirando quién es dueño de cada valor. Este capítulo compara las cuatro respuestas, enseña la de Rust con un programa que imprime el momento exacto en que libera cada bloque y muestra el costo de cada una.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/rust/02-memoria.html.

Gonzalo Zambrano ya sabe qué quiere de su analizador: leer el registro de la noche del incidente INC-118 (el número del ticket de incidente, contado en DevOps), que son 180.096 líneas y unos 12 MB de texto. Lo primero que hace el programa es traer ese texto del archivo a la memoria. Son doce millones de bytes que alguien tuvo que pedir y que alguien tiene que devolver cuando el programa termine con ellos. Este capítulo es la respuesta a quién. Ninguno de los lenguajes que ya conocen casi todos los lectores (Python, Java, Go o C) responde igual, y la respuesta de Rust es la razón de que el analizador pueda leer un archivo grande sin pausas y sin riesgo de memoria mal usada.

Una advertencia de método: aquí no escribimos todavía el analizador. Usamos programas chicos que imprimen cada paso, para ver la memoria moverse.

## Dónde vive cada valor, en una línea: la pila y el montículo

Un programa usa dos zonas de memoria. La **pila** (*stack*) guarda los valores de tamaño fijo y conocido de antemano (un número, un booleano, una dirección) en **marcos** (*frames*): uno por cada función que está corriendo, que se apila al llamar y se desapila al volver. El **montículo** (*heap*) guarda lo que puede crecer o cuyo tamaño se decide mientras el programa corre: el texto de un archivo, una lista que se llena.

Un `String` de Rust, el tipo del texto que se puede crecer, es el ejemplo perfecto porque usa las dos. La variable vive en la pila y son tres casillas fijas (24 bytes en una máquina de 64 bits): un **puntero** (*pointer*) a donde empiezan los caracteres, la **longitud** (*length*), cuántos bytes tiene el texto, y la **capacidad** (*capacity*), cuántos caben antes de pedir más espacio. Los caracteres mismos viven en un bloque del montículo.

*Diagrama: **Un `String` en la pila y el montículo.** A la izquierda, el marco de `main`: `texto` ocupa tres casillas (puntero, longitud 12, capacidad 12), y `n` y `activo`, que son valores simples, viven enteros en la pila. A la derecha, el bloque del montículo con los doce bytes de `pedido-59521`. La flecha va del puntero al bloque.* ([ver el diagrama](https://aaramirez.github.io/rust/02-memoria.html#02-diagrama-1))

Lo importante para este capítulo es una asimetría. La pila se limpia sola: al volver la función, su marco desaparece. El montículo no: un bloque pedido al montículo se queda ahí hasta que alguien lo devuelva. Todo el problema de la memoria es ese «alguien». La pila y el montículo a fondo, con los marcos y las direcciones, están en [Arquitectura del computador, cap. 7](https://aaramirez.github.io/arquitectura-del-computador/07-funciones-y-pila.html).

## A mano: `malloc` y `free` en C, y lo que sale mal

En C, la respuesta es: tú. Así lee C un archivo completo a memoria (el código es corto; lo leemos línea a línea):

```
FILE *archivo = fopen("pedidos.log", "rb");   // abre el archivo
fseek(archivo, 0, SEEK_END);                  // salta al final
long tamano = ftell(archivo);                 // y mide cuántos bytes hay
rewind(archivo);                              // vuelve al principio
char *texto = malloc(tamano + 1);             // pide un bloque (tamaño + 1)
fread(texto, 1, tamano, archivo);             // lee los bytes al bloque
texto[tamano] = '\0';                         // marca el final del texto
fclose(archivo);                              // cierra el archivo
/* ... usar texto ... */
free(texto);                                  // devuelve el bloque: tu tarea
```

`malloc` es la función que pide un bloque al montículo y `free` la que lo devuelve. Nadie vigila que `free` se llame, que se llame una vez, ni que `texto` no se use después. Con un programa chico se vigila a ojo; con un programa de millones de líneas y muchas manos, las cuatro familias de errores del capítulo anterior aparecen. Y además hay un quinto problema que no era de seguridad sino de paciencia: la **fuga de memoria** (*memory leak*), el bloque que nunca se devuelve. Un servidor que filtra unos kilobytes por petición se queda sin memoria al cabo de días.

*Diagrama: **El ciclo a mano y sus desvíos.** El camino correcto es pedir, usar, devolver una sola vez. Cada desvío es un error que el compilador de C acepta: olvidar el `free` (fuga), devolverlo antes del último uso (puntero colgante, *dangling pointer*), devolverlo dos veces, escribir más de lo pedido o usar un puntero nulo.* ([ver el diagrama](https://aaramirez.github.io/rust/02-memoria.html#02-diagrama-3))

Lo que da C a cambio es control total y ningún costo oculto: el programa hace exactamente lo que escribiste, cuando lo escribiste. Es la razón por la que se sigue usando para sistemas operativos y controladores. La cuestión es si hace falta que ese control sea tuyo.

## Las otras respuestas: conteo de referencias y recolector

La segunda respuesta es que el lenguaje se ocupe. Hay dos formas.

**Conteo de referencias** (*reference counting*): cada objeto lleva un contador de cuántas variables lo usan. Cuando una variable deja de apuntarlo (porque se reasigna o sale de alcance), el contador baja, y cuando llega a cero el objeto se libera en el acto. Es lo que hacen **Python** (el intérprete estándar, CPython) y **Swift** (con el nombre de **ARC**, *Automatic Reference Counting*, conteo automático de referencias). Es fácil de entender y libera pronto. Su costo es que cada objeto paga un contador y que dos objetos que se apuntan entre sí (un ciclo) nunca llegan a cero; Python los atrapa con un recolector extra que corre de vez en cuando.

Este es un programa real de Python, que imprime cuándo se libera cada objeto, y lo que imprimió en Python 3.12 en esta máquina:

```
class Lote:
    def __init__(self, n): self.n = n; print(f"  crea {n}")
    def __del__(self): print(f"  libera {self.n}")

def trabajo():
    for n in "ABC":
        l = Lote(n)
        print(f"  usa {n}")
    print("  fin de trabajo()")

print("inicio"); trabajo(); print("después de trabajo()")
```

```
inicio
  crea A
  usa A
  crea B
  libera A
  usa B
  crea C
  libera B
  usa C
  fin de trabajo()
  libera C
después de trabajo()
```

Fíjate en lo exacto: `A` se libera cuando `l` pasa a apuntar a `B` (la reasignación baja su contador a cero), y `C` se libera al volver la función, cuando el último `l` desaparece. Libera pronto y de forma predecible, salvo con ciclos.

**Recolector de basura** (*garbage collector*, GC): un programa que corre junto al tuyo, de vez en cuando, y averigua qué bloques ya no se pueden alcanzar desde ninguna variable viva, y los libera todos juntos. Es lo que usan **Java**, **Go** y **JavaScript**. Para el programador es lo más cómodo: nunca llama a `free` y no hay ciclos que importen. Su costo es que **no sabes cuándo corre**: el bloque no usado sigue ocupando memoria hasta que el recolector pasa, y mientras trabaja puede detener el programa unos instantes (una **pausa**, *pause*; los recolectores modernos las hacen cortas, pero no cero). Cómo trabaja un recolector por dentro está en [Compiladores, cap. 13](https://aaramirez.github.io/compiladores/13-recoleccion-de-basura.html); el de Go, en [Go, cap. 2](https://aaramirez.github.io/go/02-el-lenguaje.html).

*Diagrama: **Dos respuestas con tiempo de ejecución.** A la izquierda, el conteo de referencias: cada objeto lleva su contador y se libera en cuanto llega a cero, pero un ciclo (X e Y) nunca llega. A la derecha, el recolector: parte de las variables vivas, marca lo alcanzable y barre el resto cuando decide correr, con una pausa.* ([ver el diagrama](https://aaramirez.github.io/rust/02-memoria.html#02-diagrama-4))

El primer laboratorio pone la misma tarea en los tres mundos. El de Rust es la ejecución real de `examples/cap02_lotes.rs`, que corres en la práctica de la terminal más abajo; el de Python se midió con CPython 3.12; el de Java es una **simulación** (aquí no hay Java instalado y cuándo corre el recolector depende de la máquina y de su configuración).

> **Laboratorio interactivo: El mismo programa en Python, Java y Rust: mira en qué momento libera la memoria cada uno**
>
> Elige el lenguaje y pulsa «Paso» para avanzar por el programa (tres lotes de 30 MB, de ejemplo, que se crean y se usan). La barra de memoria sube al crear y baja al liberar. En Java, tres botones (64, 96 y 128 MB) cambian el tamaño del montículo: con poco espacio el recolector corre pronto y con pausas; con mucho, tarda y la memoria crece. Una casilla agrega un ciclo entre dos objetos y muestra qué hace cada lenguaje con él.
>
> Se usa en la página: https://aaramirez.github.io/rust/02-memoria.html#02-lab-1

## La tercera vía de Rust: liberar cuando el dueño sale de alcance

Rust propone otra respuesta: **cada valor tiene un único dueño**, y cuando el dueño sale de **alcance** (*scope*: el trozo de código, entre llaves, donde existe una variable), el valor se libera. No hay contador ni recolector, y el programador no escribe `free`. Quien decide es el **compilador**, que mira el programa y escribe la liberación en el sitio exacto: la llave de cierre. Eso vale en el caso normal; si un valor se mueve solo en una rama de un `if`, el compilador añade una marca en ejecución que decide si liberarlo o no.

> **Imagínalo así.** Piensa en una llave de un casillero compartido, pero con una regla: la llave tiene un solo dueño a la vez. Si se la pasas a otra persona, tú ya no la tienes, y si sales del gimnasio con ella, el casillero se vacía automáticamente. Nadie lleva una cuenta, nadie manda a un empleado a revisar casilleros abandonados: la regla basta para saber siempre quién debe devolver qué, y cuándo.

Para verlo, el proyecto trae `examples/cap02_alcance.rs`: un tipo `Lote` que imprime un mensaje justo cuando se libera, porque Rust permite escribir ese momento (el **destructor**, `Drop`, que el capítulo 4 explica). Este es `main`:

```
fn main() {
    println!("inicio de main");
    let a = Lote::nuevo("A");
    {
        let b = Lote::nuevo("B");
        println!("  dentro del bloque tengo {}", b.nombre);
    } // aquí se libera B
    println!("después del bloque");
    consumir(a); // A se mueve a la función y se libera allí
    println!("después de consumir(a)");
    let _c = Lote::nuevo("C");
    println!("fin de main");
} // aquí se libera C
```

La función `consumir(lote: Lote)` recibe el lote por valor e imprime un mensaje; no llama a nada para liberarlo. Con `cargo run --example cap02_alcance` imprime:

```
inicio de main
  crea A
  crea B
  dentro del bloque tengo B
  libera B (1 línea)
después del bloque
  consumir recibe A
  libera A (1 línea)
después de consumir(a)
  crea C
fin de main
  libera C (1 línea)
```

Tres cosas que mirar:

1. **B se libera en la llave que cierra su bloque**, antes de «después del bloque». No hubo ninguna instrucción de liberar en el código de `main`: el compilador la puso.
2. **A se libera dentro de `consumir`, no en `main`.** Al llamar `consumir(a)`, A **se movió** (*move*): cambió de dueño, de `main` a la función. `main` ya no puede usar `a`, y por eso el dueño nuevo es quien lo libera cuando la función termina.
3. **C se libera al final de `main`**, después de «fin de main». Y si hubiera varias variables, se liberan en orden inverso al de creación.

*Diagrama: **El dueño sale de alcance.** A la izquierda, `main` con las tres líneas donde sale un dueño (la llave del bloque de B, la llamada que mueve A y el cierre de `main`). A la derecha, la salida real, en orden, con una flecha de cada mensaje «libera» a la línea responsable.* ([ver el diagrama](https://aaramirez.github.io/rust/02-memoria.html#02-diagrama-5))

Lo que Rust impide es lo que lo hace seguro. Si en `main` intentáramos usar `a` después de `consumir(a)` (con `println!("{}", a.nombre);`), no compila; este es el mensaje real de Rust 1.100.1 (se quitó la última línea, `error: aborting due to 1 previous error`):

```
error[E0382]: borrow of moved value: `a`
  --> examples/cap02_alcance.rs:41:20
   |
34 |     let a = Lote::nuevo("A");
   |         - move occurs because `a` has type `Lote`, which does not implement the `Copy` trait
...
40 |     consumir(a); // A se mueve a la función y se libera allí
   |              - value moved here
41 |     println!("{}", a.nombre);
   |                    ^^^^^^^^ value borrowed here after move
   |
note: consider changing this parameter type in function `consumir` to borrow instead if owning the value isn't necessary
  --> examples/cap02_alcance.rs:28:19
   |
28 | fn consumir(lote: Lote) {
   |    --------       ^^^^ this parameter takes ownership of the value
   |    |
   |    in this function
note: if `Lote` implemented `Clone`, you could clone the value
  --> examples/cap02_alcance.rs:7:1
   |
 7 | struct Lote {
   | ^^^^^^^^^^^ consider implementing `Clone` for this type
...
40 |     consumir(a); // A se mueve a la función y se libera allí
   |              - you could clone this value
```

Es el mismo error del capítulo anterior (`E0382`); las dos `note:` finales sugieren los arreglos (prestar o clonar). Detrás hay una sola idea: el compilador sabe, en cada línea, quién es dueño de qué, y por eso puede escribir la liberación sin equivocarse y prohibir el uso de lo que ya no es tuyo. Cómo lo sabe, con las tres reglas del **ownership** (*ownership*, propiedad: quién es dueño de un valor), lo desarrolla el [capítulo 4](https://aaramirez.github.io/rust/04-ownership.html).

Mover no copia los datos. Lo ves con `cap02_mover.rs`, que compara el puntero (la dirección del bloque en el montículo) antes y después:

```
longitud 71 bytes, capacidad 71 bytes
¿mismo bloque tras mover?    true
  dentro de la función: 71 bytes
¿mismo bloque tras devolver? true
¿mismo bloque tras clonar?   false
¿mismo contenido?            true
```

Mover (a otra variable o a una función) solo cambia quién es el dueño: el bloque del montículo es el mismo. **Clonar** (`.clone()`) sí reserva un bloque nuevo y copia los bytes: es explícito y cuesta. Por eso Rust te lo hace pedir.

El segundo laboratorio es un visualizador de la memoria, el mismo que usarán los capítulos 4 y 5. A la izquierda va el código con la línea actual resaltada; a la derecha, dos columnas, la pila y el montículo, con flechas de cada variable a su bloque.

> **Laboratorio interactivo: Sigue al dueño: mueve un valor entre variables y funciones y mira la línea exacta donde Rust lo libera**
>
> Elige un programa de la lista y avanza con «Paso» (o «Atrás» para retroceder, o «Iniciar» para que corra solo). En la pila aparecen los marcos de las funciones con sus variables; en el montículo, los bloques, con el dueño marcado. Un valor movido queda tachado en gris («movido») y un bloque liberado se desvanece con su línea. Cambia de programa y compara cuándo se libera cada bloque.
>
> Se usa en la página: https://aaramirez.github.io/rust/02-memoria.html#02-lab-2

### Práctica (en la terminal): Corre los dos programas y cambia el orden en que sale cada dueño

Necesitas Rust 1.85 o más nuevo y el proyecto `analizador-rs`; el [capítulo 1](https://aaramirez.github.io/rust/01-por-que-rust.html) explica cómo bajarlo y el [capítulo 3](https://aaramirez.github.io/rust/03-herramientas.html), cómo instalar Rust. Todo se corre desde la carpeta del proyecto, la que tiene `Cargo.toml`.

```
cargo run --example cap02_alcance
cargo run --example cap02_mover
cargo run --example cap02_lotes
```

1. Corre `cap02_alcance` y compara la salida con el programa: ubica la llave que cierra el bloque de B.
2. Abre `examples/cap02_alcance.rs` y comenta la línea `consumir(a);` (pon `//` al principio). Guarda y vuelve a correr `cargo run --example cap02_alcance`. Rust avisará que `a` no se usa; ignora el aviso.
3. Descomenta `consumir(a);` y agrega después de ella la línea `println!("{}", a.nombre);`. Guarda y corre.
4. Borra esa línea para dejar el programa como estaba.
5. Corre `cap02_mover` y mira la diferencia entre mover y clonar.
6. Corre `cap02_lotes` y compara su salida con el primer laboratorio, en la opción de Rust: es la misma. Agrega `-- ciclo` al final del comando para ver el caso de los dos valores X e Y.

**Qué observar:** en el paso 2, A ya no se libera dentro de `consumir`: se libera **al final de `main`, después de C**, porque las variables se liberan en orden inverso al de creación (la salida termina con `libera C (1 línea)` y `libera A (1 línea)`). En el paso 3, el programa **no compila**: `error[E0382]: borrow of moved value: a`, porque `a` se entregó a `consumir`. En `cap02_mover`, el bloque es el mismo después de mover y de devolver (`true`), y distinto después de clonar (`false`), aunque el contenido sea igual. En `cap02_lotes`, cada lote se libera al final de su vuelta del bucle (`crea A`, `usa A`, `libera A`, `crea B`…), sin recolector que espere; con `-- ciclo`, `libera Y` sale antes que `libera X`. Las longitudes no cambian entre máquinas.

### Práctica (en el navegador): Mira el orden de liberación en el Rust Playground

Usa el [Rust Playground](https://play.rust-lang.org/) (público, gratuito y sin registro). El programa tiene un tipo `Lote` que avisa cuando se libera.

1. Abre [play.rust-lang.org](https://play.rust-lang.org/), borra el programa de ejemplo y pega este:

```
struct Lote(&'static str);

impl Drop for Lote {
    fn drop(&mut self) {
        println!("libera {}", self.0);
    }
}

fn main() {
    let _a = Lote("A");
    let _b = Lote("B");
    let c = Lote("C");
    println!("antes de soltar C");
    drop(c);
    println!("fin de main");
}
```

2. Pulsa «Run» y lee la salida de abajo.
3. Cambia `drop(c);` por `let _d = c;` y corre otra vez.
4. Cambia `let _a` por `let _` (un guion bajo solo, sin nombre) y corre otra vez.

**Qué observar:** la primera corrida imprime `antes de soltar C`, `libera C`, `fin de main`, `libera B`, `libera A`: C se liberó cuando tú se lo pediste con `drop`, y B y A al final, en orden inverso al de creación. Con `let _d = c;`, C no se libera ahí: se movió a `_d` y se libera al final, antes que B y A (`_d` fue la última variable creada). Con `let _ = Lote("A");` (sin nombre), A se libera **de inmediato**, antes de `antes de soltar C`: un valor sin dueño no tiene a dónde ir, y no hay variable que lo mantenga vivo.

## El costo de cada estrategia: memoria, pausas y esfuerzo del programador

Ninguna es gratis. Cada una paga en un sitio distinto:

- **A mano (C)** no cuesta memoria extra ni pausas, y el programa es tan rápido como lo escribas. Se paga con **esfuerzo del programador**: cada `free` en su sitio, y un error en cualquiera es un fallo de seguridad.
- **Conteo de referencias (Python, Swift)** libera pronto y sin sorpresas, pero cada objeto lleva un contador y cada asignación lo actualiza; y los ciclos necesitan ayuda extra.
- **Recolector (Java, Go, JavaScript)** libera sin que el programador haga nada y maneja ciclos, a cambio de **pausas** y de **memoria de holgura** (los recolectores suelen necesitar más memoria libre que el mínimo para trabajar sin parar el programa a cada rato). Los recolectores modernos hacen las pausas muy cortas; para casi todo programa de servidor no importan. Importan cuando cada milisegundo cuenta o cuando hay poca memoria.
- **Dueño (Rust)** no tiene pausas ni contadores ni recolector: el programa compilado hace solo lo que escribió el compilador. Se paga con **reglas**: hay que aprender qué puede mover, prestar y compartir un valor, y el compilador rechaza lo que no cumple. Ese es el costo de la curva de aprendizaje de Rust, y el resto del curso es pagarlo.

*Diagrama: **Quién libera, cuándo y qué se paga.** Cuatro estrategias en filas: a mano (C), conteo de referencias (Python, Swift), recolector (Java, Go, JavaScript) y dueño (Rust). Las columnas dicen quién libera, cuándo, qué pausas hay y con qué se paga. No hay una fila sin costo.* ([ver el diagrama](https://aaramirez.github.io/rust/02-memoria.html#02-diagrama-6))

*Diagrama: **El momento de liberar en cada estrategia.** Tres carriles con la misma vida de un bloque: se pide y se usa por última vez. A mano, se libera cuando el programador escribe `free` (si lo olvida, nunca). Con recolector, queda sin uso pero se libera cuando el recolector corre, con una pausa. Con dueño, se libera en la llave en que sale de alcance, sin pausa.* ([ver el diagrama](https://aaramirez.github.io/rust/02-memoria.html#02-diagrama-2))

Dos precisiones para no exagerar. Primera: Rust no libera «justo después del último uso» sino al **salir de alcance**, que es un momento fijo y que puedes leer en el código (y adelantarlo con `drop`). Segunda: Rust no promete que no haya fugas. Se puede filtrar memoria a propósito (con `std::mem::forget`) y por error con ciclos de `Rc`, que se verán en el capítulo 5; lo que Rust promete es que **no habrá uso de memoria liberada, liberaciones dobles ni lecturas fuera de rango** en código seguro. La fuga es un fallo de recursos, no un agujero de seguridad, y por eso el lenguaje no la rechaza.

Para el analizador esto se traduce así: leer los 12 MB del registro pide un bloque grande, el dueño es una variable de `main`, y cuando `main` termina (o antes, si lo sueltas) el bloque vuelve. Sin `free`, sin recolector y sin que el programa se detenga a limpiar. Y como el compilador sabe quién es el dueño, también sabe que ninguna otra parte del programa puede guardar una dirección a ese texto más tiempo del que existe, que es lo que permite a `Linea` tomar prestado el texto original sin copiarlo (capítulo 5).

> **En la práctica.** **Cuándo importa de verdad la diferencia.** Un servicio web que atiende peticiones de unos cuantos milisegundos tolera sin problema un recolector moderno: es lo que usan millones de servicios en Java y Go. La diferencia pesa en tres sitios. Donde el tiempo de respuesta debe ser predecible (equipos de red, audio, juegos), porque una pausa se nota. Donde la memoria es poca (dispositivos pequeños) o muy cara (miles de servidores, donde la holgura del recolector se multiplica). Y donde un error de memoria es una falla de seguridad (navegadores, núcleos, controladores). Para todo lo demás, el lenguaje que ya conoces probablemente sea una buena elección.

## Lo que te llevas

**Cada estrategia de memoria paga en algún lado: en pausas, en esfuerzo o en reglas del compilador.** En C tú llamas a `free` y los errores de memoria son tuyos; Python cuenta referencias y libera pronto pero paga un contador por objeto; Java, Go y JavaScript mandan un recolector que libera cuando decide, con pausas y memoria de holgura; Rust hace dueño a cada valor y libera cuando su dueño sale de alcance, sin recolector y sin pausas, a cambio de reglas que el compilador exige. Mover cambia de dueño sin copiar el bloque del montículo; clonar sí lo copia. El [próximo capítulo](https://aaramirez.github.io/rust/03-herramientas.html) presenta las herramientas (`rustup`, `cargo`, `clippy`) con las que se trabaja con ese compilador, y el [cuarto](https://aaramirez.github.io/rust/04-ownership.html) enseña las reglas completas.

## Pruébate

### Pruébate

- **¿Qué guarda la pila y qué guarda el montículo en un `String`?**
  Respuesta: La pila guarda tres casillas fijas (puntero, longitud y capacidad); el montículo guarda el bloque con los caracteres.
- **¿Por qué `free` es una fuente de errores en C?**
  Respuesta: Porque nadie comprueba que se llame, que se llame una sola vez ni que el puntero no se use después: la responsabilidad es del programador.
- **¿Cuándo libera Python un objeto y qué le cuesta eso?**
  Respuesta: Cuando su contador de referencias llega a cero, de inmediato; el costo es un contador por objeto y los ciclos, que necesitan un recolector extra.
- **¿Cuál es el costo principal de un recolector?**
  Respuesta: Que no sabes cuándo libera: puede haber pausas y se necesita memoria de holgura.
- **¿Cuándo libera Rust un valor?**
  Respuesta: Cuando su dueño sale de alcance (en la llave de cierre), con una llamada que el compilador escribe por ti.
- **¿Qué pasa con un valor cuando se pasa a una función por valor?**
  Respuesta: Se mueve: la función pasa a ser su dueña y lo libera al terminar; quien lo entregó ya no puede usarlo, y el compilador lo comprueba.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la fragmentación de memoria y por qué afecta a `malloc` y no a la pila?
   Pista: busca «heap fragmentation malloc».
2. ¿Qué es una pausa de «detener el mundo» (*stop the world*) en un recolector y cómo la reducen los recolectores concurrentes?
   Pista: busca «stop the world garbage collector pause».
3. ¿Cómo hace Swift el conteo de referencias automático y qué es una referencia débil?
   Pista: busca «Swift ARC weak reference retain cycle».
4. ¿Qué es RAII (*Resource Acquisition Is Initialization*) y en qué lenguaje se inventó?
   Pista: busca «RAII C++ Stroustrup».
5. ¿Cómo se mide cuánta memoria usa un programa mientras corre?
   Pista: busca «resident set size» y el Administrador de tareas o `top`.

## Para saber más

### Para saber más

- [El libro de Rust: ¿Qué es la propiedad?](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html) · la explicación oficial de la pila, el montículo y el ownership, en inglés
- [El libro de Rust: Drop](https://doc.rust-lang.org/book/ch15-03-drop.html) · el destructor que se llama solo, en inglés
- [Documentación de std::mem::drop](https://doc.rust-lang.org/std/mem/fn.drop.html) · para soltar un valor antes de tiempo, en inglés
- [Gestión de memoria en Python](https://docs.python.org/3/library/gc.html) · el recolector de ciclos de CPython (el conteo de referencias va siempre activo), en inglés
- [Rust Playground](https://play.rust-lang.org/) · probar Rust en el navegador

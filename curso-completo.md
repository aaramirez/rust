# Rust

> Seguridad de memoria sin recolector de basura: por qué no necesita recolector, el ownership y los préstamos de Rust, sus tipos, su concurrencia sin miedo y WebAssembly, con visualizadores de la memoria línea a línea.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/rust/

---

# Tabla de contenido

*Los 11 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/rust/temario.html.

## Parte 1 · Por qué Rust

El problema que Rust resuelve, por qué no necesita recolector y las herramientas para empezar.

### 01. Por qué Rust: los errores de memoria de C y C++

De un ascensor que fallaba por un error de software a Mozilla, Linux, Android y Windows: el lenguaje que no deja compilar los errores clásicos.

- Los errores clásicos: usar memoria liberada, liberar dos veces, desbordar un búfer y el puntero nulo
- Por qué importan: las fallas de seguridad que vienen de la memoria
- Graydon Hoare, Mozilla (2010) y el motor de Firefox
- La versión 1.0 (2015) y la promesa de estabilidad
- Rust llega a Linux, Android, Windows y la nube
- El analizador de registros: el programa que crece en todo el curso

**Laboratorios**

- Los errores clásicos de memoria escritos en C y en Rust: mira el fallo en uno y el error del compilador en el otro
- Línea de tiempo de Rust: versiones, ediciones y adopción

**Lo que te llevas:** Mover los errores de memoria del momento de ejecución al momento de compilación.

### 02. Por qué Rust no necesita recolector

Quién libera la memoria en cada lenguaje y la respuesta de Rust: liberarla cuando su dueño sale de alcance, sin `free` y sin pausas.

- Dónde vive cada valor, en una línea: la pila y el montículo a fondo están en Arquitectura del computador, cap. 7 «Funciones, la pila y el montículo»
- A mano: `malloc` y `free` en C, y lo que sale mal
- Las otras respuestas: conteo de referencias (Python, Swift) y recolector (Java, Go, JavaScript). Cómo trabaja un recolector por dentro está en Compiladores, cap. 13 «Recolección de basura»
- La tercera vía de Rust: liberar cuando el dueño sale de alcance
- El costo de cada estrategia: memoria, pausas y esfuerzo del programador

**Laboratorios**

- El mismo programa en Python, Java y Rust: mira en qué momento libera la memoria cada uno
- Sigue al dueño: mueve un valor entre variables y funciones y mira la línea exacta donde Rust lo libera

**Lo que te llevas:** Cada estrategia de memoria paga en algún lado: en pausas, en esfuerzo o en reglas del compilador.

### 03. Herramientas: rustup, cargo y compañía

Un instalador, un gestor de proyectos y un linter que enseña: el ecosistema que hizo amable a un lenguaje difícil.

- `rustup`: versiones estable, beta y *nightly*
- `cargo new`, `cargo build` y `cargo run`
- `Cargo.toml`, crates.io y las versiones semánticas
- Compilación en modo depuración y en modo *release*
- `rustfmt` y `clippy`: el formato y el linter
- Los mensajes del compilador: cómo leerlos
- `rust-analyzer` en el editor

**Laboratorios**

- Lee un error del compilador: cada parte del mensaje explicada al pasar el ratón
- Depuración frente a *release*: el mismo programa, su tamaño y su velocidad

**Lo que te llevas:** Tratar al compilador como un compañero que explica, no como un obstáculo.

## Parte 2 · Ownership

La idea central de Rust: cada valor tiene un dueño, se puede prestar y el compilador verifica cada préstamo.

### 04. Ownership y movimientos

Un solo dueño por valor, que se mueve al asignarlo y se libera al salir de alcance.

- Las tres reglas del ownership
- Mover: asignar o pasar un valor cambia su dueño
- `Copy` y `Clone`: cuándo se copia y cuándo hay que pedirlo
- `String` frente a `&str`
- `Drop`: el destructor que se llama solo
- RAII: archivos y conexiones que se cierran al salir de alcance

**Laboratorios**

- Visualizador de ownership: avanza línea a línea y mira quién es dueño de cada valor y cuándo se libera
- Usa un valor después de moverlo y mira el error del compilador
- El analizador abre el archivo de registros: sigue al dueño del archivo y mira en qué línea se cierra solo

**Lo que te llevas:** Un dueño por recurso, liberado de forma determinista al salir de alcance (RAII).

### 05. Préstamos, lifetimes y punteros inteligentes

Muchos lectores o un solo escritor, referencias que no viven más que su dueño, y `Box`, `Rc` y `RefCell` para lo demás.

- Referencias: `&` para leer y `&mut` para modificar
- La regla: muchos lectores o un solo escritor
- El verificador de préstamos (*borrow checker*)
- Lifetimes: cuánto vive una referencia
- Anotaciones de lifetime y las reglas de elisión
- Slices
- Punteros inteligentes: `Box`, `Rc` y `RefCell`
- Cómo pelear menos con el verificador de préstamos

**Laboratorios**

- El verificador de préstamos con flechas: dibuja cada préstamo y mira dónde choca con otro
- Una referencia que sobrevive a su dueño: el error que en C sería un fallo en producción
- `Rc` animado: clona y suelta referencias y mira el contador
- El analizador sin copias: corta cada línea del registro en slices `&str` y mira que todas apuntan al mismo texto

**Lo que te llevas:** Compartir para leer o prestar en exclusiva para escribir, nunca las dos cosas a la vez.

## Parte 3 · Modelar con tipos

Structs, enums, traits y errores: el sistema de tipos que hace imposibles los estados imposibles.

### 06. Structs, enums y *pattern matching*

Enums que llevan datos, un `match` que obliga a cubrir cada caso, y `Option` en lugar del puntero nulo.

- Structs y bloques `impl`
- Enums con datos: cada variante con su forma
- `match` exhaustivo, `if let` y `let else`
- `Option`: el fin del puntero nulo
- `Result`: el patrón Result incorporado al lenguaje. Su comparación con las excepciones está en Ingeniería de software
- Cada línea del registro convertida en un enum

**Laboratorios**

- Un `match` que obliga a cubrir cada caso: agrega una variante y mira dónde se queja el compilador
- Modela el estado de una conexión con un enum y prueba transiciones imposibles

**Lo que te llevas:** Hacer imposibles los estados imposibles con enums y `match` exhaustivo.

### 07. Traits, genéricos, closures e iteradores

Comportamiento compartido sin herencia, genéricos sin costo en ejecución e iteradores que se encadenan.

- Traits: definir e implementar comportamiento
- Genéricos y límites de trait
- Despacho estático (monomorfización) y dinámico (`dyn Trait`)
- Traits de la biblioteca estándar: `Display`, `Debug`, `From`, `Iterator`
- `derive`: implementaciones generadas
- Closures y sus tres traits: `Fn`, `FnMut` y `FnOnce`
- Iteradores: `map`, `filter` y `collect`, sin costo extra

**Laboratorios**

- Monomorfización: una función genérica y las copias que genera el compilador para cada tipo
- Tubería de iteradores: encadena adaptadores sobre el registro y mira cada resultado intermedio

**Lo que te llevas:** Abstracciones de costo cero: escribir en alto nivel y pagar como en bajo nivel.

### 08. Errores con `Result` y el operador `?`

Errores recuperables con `Result`, irrecuperables con `panic!`, y `?` para propagarlos sin ruido.

- Recuperable o irrecuperable: `Result` frente a `panic!`
- El operador `?`: propagar sin escribir cada `match`
- Errores propios y el trait `Error`
- Convertir errores con `From`
- `thiserror` para bibliotecas y `anyhow` para aplicaciones
- `unwrap` y `expect`: cuándo están bien

**Laboratorios**

- La propagación con `?` paso a paso: falla en distintas líneas y sigue el error hasta `main`
- El analizador de registros con un archivo dañado: mira qué error llega y con qué contexto

**Lo que te llevas:** Propagar errores con `?` y convertirlos en la frontera entre módulos.

## Parte 4 · Rust en el mundo

Concurrencia sin carreras de datos, Rust en el navegador con WebAssembly y las salidas de emergencia del lenguaje.

### 09. Concurrencia sin miedo

Hilos, canales y async con Tokio, con un compilador que rechaza las carreras de datos.

- Hilos con `std::thread` y closures con `move`
- `Send` y `Sync`: lo que puede cruzar entre hilos
- Estado compartido con `Arc` y `Mutex`
- Canales con `mpsc`
- Paralelismo de datos con Rayon
- `async`/`await`, futuros y Tokio
- Los modelos de concurrencia comparados (hilos, event loop, goroutines y actores) están en Backend y APIs

**Laboratorios**

- Una carrera de datos que Rust rechaza: comparte un contador entre hilos y arréglalo paso a paso hasta que compile
- El analizador en paralelo: cambia el número de hilos y mira el tiempo con Rayon

**Lo que te llevas:** Si compila, no tiene carreras de datos: el sistema de tipos protege la concurrencia.

### 10. Rust en la web: WebAssembly

Un formato binario que corre en el navegador a velocidad casi nativa, y Rust como su lenguaje favorito.

- Qué es WebAssembly: una máquina virtual de pila dentro del navegador
- De asm.js (2013) a WebAssembly (2017)
- `wasm-bindgen` y `wasm-pack`: de Rust a un paquete npm
- Hablar con JavaScript y con el DOM
- Cuándo conviene: cálculo pesado, imágenes, juegos, código existente
- Wasm fuera del navegador: WASI y el modelo de componentes
- Axum y los servidores en Rust están en Backend y APIs

**Laboratorios**

- El analizador de registros compilado a Wasm, corriendo en la página: suelta un archivo y mira el resultado
- La misma función en JavaScript y en Wasm, con el tiempo de cada una

**Lo que te llevas:** Llevar código compilado al navegador por las partes que lo necesitan, no por toda la aplicación.

### 11. `unsafe`, FFI y cuándo elegir Rust

Las cinco cosas que solo se pueden hacer con `unsafe`, cómo llamar a C y cuándo Rust vale su curva de aprendizaje.

- Qué permite `unsafe` y qué sigue verificando el compilador
- Abstracciones seguras sobre código inseguro
- FFI: llamar a C desde Rust y a Rust desde C
- Rust dentro de Python con PyO3: el analizador de registros como módulo de Python
- Macros: declarativas y procedurales
- Cuándo elegir Rust y cuándo Go, C++ u otro lenguaje
- Prompts para generar Rust de producción: errores con `Result` y contexto, nada de `unwrap` fuera de las pruebas, `unsafe` solo encapsulado y Clippy limpio

**Laboratorios**

- La frontera insegura: marca el bloque `unsafe` de una función y mira qué garantías se pierden adentro
- Elige un lenguaje: responde sobre tu proyecto y mira la recomendación con sus razones

**Lo que te llevas:** Encerrar lo inseguro en un módulo pequeño con una interfaz segura.

---

# Por qué Rust: los errores de memoria de C y C++

*En 2006, el ascensor del edificio de un programador de Vancouver se descompuso otra vez y él se preguntó cómo era posible que nadie supiera hacer un ascensor que no se cayera por un error de software. Esa pregunta, según contó MIT Technology Review, fue el comienzo de Rust. Este capítulo explica el problema que Rust resuelve (los errores de memoria de C y C++), de dónde viene el lenguaje, qué prometió en 2015 y dónde se usa hoy. Lo vas a comprobar con el analizador de registros de Tienda Ejemplo: su primer programa y la lectura de la noche del incidente.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/rust/01-por-que-rust.html.

El viernes 27 de noviembre de 2026, Black Friday, dos réplicas del servicio `pedidos` de Tienda Ejemplo se quedaron sin conexión a la base de datos y respondieron `503` a una de cada cinco peticiones: 47 minutos y 14.100 peticiones malas (la historia completa está en [DevOps, cap. 10](https://aaramirez.github.io/devops/10-sre.html)). Gonzalo Zambrano, el ingeniero de plataforma que coordinó esa noche, quiere ahora leer el registro del incidente (el **INC-118**, el número del ticket de incidente) con calma: miles de líneas con la hora, el nivel, el servicio y la petición de cada una. Va a escribir un **analizador de registros** (*log analyzer*) y lo va a escribir en Rust.

No lo elige porque un programa así lo necesite: en Python se escribe en una tarde. Lo elige porque quiere un programa que lea doce megabytes de texto en una fracción de segundo, que nunca se caiga por una línea rara y que sea seguro dejar corriendo en un servidor. Y porque este curso usa el analizador como excusa para entender por qué Rust maneja la memoria de una manera distinta a casi todos los lenguajes. En este capítulo, el problema: qué falla en C y C++, qué hizo Rust al respecto y quién lo usa. Al final queda el primer programa del analizador, que ya lee una línea del incidente.

Si ya programas en Python, JavaScript, Java o Go, casi todo te va a sonar. No hace falta saber C: cuando aparezca, lo leemos línea a línea.

## Los errores clásicos: usar memoria liberada, liberar dos veces, desbordar un búfer y el puntero nulo

Un programa guarda sus datos en **memoria** (*memory*): una tira enorme de casillas numeradas. Cuando necesita espacio, lo pide; cuando termina con él, lo devuelve. En lenguajes como Python o JavaScript, un programa del lenguaje (el intérprete o el **recolector de basura**, *garbage collector*) se ocupa de eso por ti. En **C**, un lenguaje de 1972 con el que están escritos el núcleo (*kernel*) de Linux y buena parte de Windows, y en **C++**, su sucesor, la mayoría de los navegadores, lo haces tú. Un **puntero** (*pointer*) es una variable que guarda la dirección de una casilla de memoria, no el dato mismo; y el **montículo** (*heap*) es la zona donde se piden bloques de tamaño que decides mientras el programa corre. El capítulo siguiente los explica a fondo; por ahora bastan estas dos ideas.

> **Imagínalo así.** Piensa en un casillero de gimnasio. Pides una llave (te dan un casillero), guardas tus cosas y, al salir, devuelves la llave. Todo funciona mientras cada uno haga su parte. Ahora imagina cuatro descuidos: ir a abrir un casillero que ya devolviste, devolver dos veces la misma llave, meter tus cosas tan al fondo que invaden el casillero de al lado, o presentar un papel con un número de casillero que no existe. Esos son, en orden, los cuatro errores clásicos de memoria.

Veámoslos en C. El código no lo necesitas entender entero; fíjate en la línea marcada.

**1. Usar memoria liberada** (*use after free*):

```
char *pedido = malloc(32);          // pide un bloque de 32 bytes al montículo
strcpy(pedido, "pedido-59521");     // copia ahí el texto
free(pedido);                       // devuelve el bloque
printf("%s\n", pedido);             // ERROR: lee un bloque que ya no es tuyo
```

`malloc` pide memoria, `free` la devuelve y `pedido` es un puntero que **sigue guardando la dirección** aunque el bloque ya no sea suyo. A veces el texto todavía está ahí y el programa parece funcionar; a veces otra parte del programa ya reusó ese bloque y se imprime basura; a veces el sistema operativo corta el programa. El error depende del momento.

**2. Liberar dos veces** (*double free*):

```
free(pedido);
free(pedido);                       // ERROR: devuelve otra vez el mismo bloque
```

El administrador de memoria lleva una lista de bloques libres; devolver dos veces el mismo la corrompe, y un atacante que logre controlar lo que se guarda después puede aprovecharlo.

**3. Desbordar un búfer** (*buffer overflow*): un **búfer** (*buffer*) es un arreglo de tamaño fijo.

```
int tiempos[3] = {41, 87, 23};      // tres duraciones, en ms
int i = 5;
printf("%d\n", tiempos[i]);         // ERROR: lee más allá del final del arreglo
```

C no revisa que `i` esté entre 0 y 2: lee lo que haya en la casilla vecina. Si en vez de leer escribiera, pisaría datos ajenos. Es el error detrás de un buen número de ataques famosos.

**4. El puntero nulo** (*null pointer*):

```
char *cliente = buscar_cliente(59530);   // devuelve NULL si no existe
printf("%zu\n", strlen(cliente));        // ERROR: strlen de un puntero nulo
```

`NULL` es el puntero que no apunta a nada, y quien lo inventó, Tony Hoare, lo llamó años después su «error de mil millones de dólares». En Python y JavaScript es `None` o `null`; en Go, `nil`. Usarlo como si apuntara a algo es el error. En C, el programa falla («fallo de segmentación», *segmentation fault*) o, peor, sigue con datos que no son.

Los cuatro errores tienen un nombre común en el estándar de C: **comportamiento indefinido** (*undefined behavior*). El compilador acepta el programa y no promete nada de lo que pase al correrlo. Por eso son tan difíciles: el programa puede pasar todas las pruebas y fallar un martes, con un cliente real.

*Diagrama: **Los cuatro errores clásicos, como memoria.** Cada panel dibuja una tira de casillas. 1: el puntero sigue apuntando a un bloque ya devuelto. 2: se devuelve dos veces el mismo bloque. 3: un índice se sale del arreglo y toca la variable vecina. 4: el puntero es `NULL` y no apunta a nada. Abajo, el mismo error en C (compila y falla al correr, o no) y en Rust (el compilador lo rechaza).* ([ver el diagrama](https://aaramirez.github.io/rust/01-por-que-rust.html#01-diagrama-1))

Rust propone una oferta distinta: que esos cuatro errores **no compilen**. No porque Rust sea más cuidadoso al correr, sino porque el compilador entiende quién es dueño de cada bloque de memoria y rechaza el programa que lo use mal. Lo mismo que arriba, en Rust:

```
fn main() {
    let pedido = String::from("pedido-59521");
    drop(pedido);                  // devuelve la memoria de `pedido`
    println!("{pedido}");          // intentar usarla después
}
```

El compilador responde antes de producir un programa:

```
error[E0382]: borrow of moved value: `pedido`
 --> error.rs:4:16
  |
2 |     let pedido = String::from("pedido-59521");
  |         ------ move occurs because `pedido` has type `String`, which does not implement the `Copy` trait
3 |     drop(pedido);
  |          ------ value moved here
4 |     println!("{pedido}");
  |                ^^^^^^ value borrowed here after move
```

Léelo como una conversación: «en la línea 3 le entregaste `pedido` a `drop`; en la línea 4 lo quieres usar otra vez, pero ya no es tuyo». Es el error 1. El error 2 (llamar a `drop(pedido)` dos veces) da el mismo código, `E0382`, con el texto «use of moved value». Para los otros dos hay respuestas parecidas, que ves en el laboratorio: el arreglo con un índice fuera de rango no compila si Rust lo ve, y si el índice llega en ejecución, el programa se detiene con un mensaje claro (un *panic*) en vez de leer basura; y las referencias de Rust nunca son nulas: lo que puede faltar se escribe `Option`, un tipo que el compilador obliga a revisar. Cómo funciona todo eso se explica desde el capítulo 2.

El primer laboratorio pone lado a lado los dos mundos. El lado de C es una **simulación** (aquí no hay compilador de C y lo que ocurre depende de la máquina); los mensajes del lado de Rust son los reales, copiados de una corrida con Rust 1.100.1.

> **Laboratorio interactivo: Los cuatro errores en C y en Rust: mira el fallo en uno y el error del compilador en el otro**
>
> Elige uno de los cuatro errores. Con «Paso» recorres el programa en C y ves el estado de la memoria; al final, «Correr otra vez» muestra que el mismo programa puede dar resultados distintos (simulado). A la derecha, lo que dice el compilador de Rust ante el mismo descuido, con los mensajes reales de Rust 1.100.1.
>
> Se usa en la página: https://aaramirez.github.io/rust/01-por-que-rust.html#01-lab-1

*Diagrama: **Cuándo se descubre el error.** En C y C++ el compilador acepta el programa; el error aparece en las pruebas (con suerte) o en producción, cuando ya hay clientes. En Rust el compilador lo rechaza en la etapa de compilar. El patrón de este capítulo es eso: mover los errores de memoria del momento de ejecución al momento de compilación.* ([ver el diagrama](https://aaramirez.github.io/rust/01-por-que-rust.html#01-diagrama-2))

### Práctica (en el navegador): Rompe a propósito cuatro programas en el Rust Playground

El [Rust Playground](https://play.rust-lang.org/) es una página pública y gratuita, sin registro, que compila y corre fragmentos de Rust en los servidores del proyecto. Vas a pegar cuatro programas con los errores de arriba y leer lo que responde el compilador. No hace falta instalar nada.

1. Abre [play.rust-lang.org](https://play.rust-lang.org/), borra el programa de ejemplo, pega este y pulsa «Run»:

```
fn main() {
    let pedido = String::from("pedido-59521");
    drop(pedido);
    drop(pedido);
}
```

2. Cambia la segunda `drop(pedido);` por `println!("{pedido}");` y vuelve a correr. Compara el mensaje con el anterior.
3. Reemplaza todo por este programa (el índice llega «de afuera», así que el compilador no lo puede saber de antemano), córrelo y mira la salida:

```
fn main() {
    let tiempos = [41, 87, 23];
    let i = std::env::args().count() + 4;
    println!("{}", tiempos[i]);
}
```

4. Cambia `let i = std::env::args().count() + 4;` por `let i = 5;` y corre otra vez.
5. Reemplaza todo por este y corre:

```
fn buscar(id: u32) -> Option<String> {
    if id == 59521 { Some(String::from("Renata")) } else { None }
}

fn main() {
    let cliente = buscar(59530);
    println!("{}", cliente.to_uppercase());
}
```

**Qué observar:** los pasos 1 y 2 dan `error[E0382]`: «use of moved value» y «borrow of moved value», con una flecha a la línea donde `pedido` dejó de ser tuyo. El paso 3 sí compila y, al correr, se detiene con `index out of bounds: the len is 3 but the index is 5`: un fallo limpio y con la línea, no lectura de basura. En el paso 4, con el 5 escrito a mano, ya ni compila: `this operation will panic at runtime`. El paso 5 da `error[E0599]: no method named to_uppercase found for enum Option`: para usar el nombre del cliente, primero hay que decidir qué hacer si no existe.

## Por qué importan: las fallas de seguridad que vienen de la memoria

Un error de memoria no es solo un cierre inesperado. Si un programa lee o escribe donde no debe, alguien que controle lo que entra al programa (un archivo, un paquete de red, una página web) a veces puede aprovecharlo para leer datos que no debería, o para hacer que el programa ejecute código suyo. Una **vulnerabilidad** (*vulnerability*) es un defecto de ese tipo; un **CVE** (*Common Vulnerabilities and Exposures*, vulnerabilidades y exposiciones comunes) es el número público con que se registra cada una. Cómo se explota un error de memoria está en [Seguridad informática, cap. 3](https://aaramirez.github.io/seguridad-informatica/03-errores-de-memoria.html) y [cap. 4](https://aaramirez.github.io/seguridad-informatica/04-explotacion.html); aquí solo importa cuántos son.

Tres equipos grandes, con programas enormes en C y C++, midieron lo mismo y llegaron a números parecidos:

- **Microsoft** (que cuenta **CVE** asignados) dijo en su blog de seguridad (**MSRC**, *Microsoft Security Response Center*, el centro de respuesta de seguridad de Microsoft; julio de 2019) que cerca del 70 % de las vulnerabilidades a las que asigna un CVE cada año son problemas de seguridad de memoria.
- **Chromium** (que cuenta errores graves de seguridad), el proyecto detrás de Chrome, afirma en su página de seguridad que alrededor del 70 % de sus errores graves de seguridad son problemas de seguridad de memoria.
- **Android** contó otra cosa: qué parte de sus vulnerabilidades eran de memoria. Según Google, en 2019 eran el 76 %; en 2022, el 35 %; y en noviembre de 2025 informó que habían bajado, por primera vez, por debajo del 20 % del total. Lo que cambió en esos años fue que el código nuevo empezó a escribirse en lenguajes seguros en memoria, entre ellos Rust.

*Diagrama: **Qué parte de las fallas viene de la memoria.** Cada barra es el porcentaje que informó cada proyecto: cerca del 70 % en Microsoft (2019) y en Chromium, y en Android 76 % (2019), 35 % (2022) y menos del 20 % (2025). Las medidas no son idénticas (unas cuentan CVE, otras errores graves), así que sirven para ver la forma, no para comparar proyectos entre sí.* ([ver el diagrama](https://aaramirez.github.io/rust/01-por-que-rust.html#01-diagrama-3))

La idea de fondo es simple: si el 70 % de los problemas graves viene de una causa, eliminar esa causa pesa más que cualquier otra mejora. Los cuatro errores de la sección anterior son esa causa. Un programador cuidadoso no los comete a propósito; los comete en un programa de millones de líneas, un viernes, con prisa y con código de otras personas.

Un detalle sobre el número: Microsoft mide CVE y Chromium mide errores graves, así que no son la misma vara. Es el porcentaje de los problemas **graves**, no de todos los errores. Un programa en Rust sigue pudiendo tener errores de lógica (cobrar de menos, mostrar el pedido equivocado) o de diseño. Lo que desaparece es una familia entera de errores, la más peligrosa.

## Graydon Hoare, Mozilla (2010) y el motor de Firefox

Según el reportaje que publicó MIT Technology Review en 2023, **Graydon Hoare** era un programador de Mozilla de 29 años que vivía en Vancouver cuando, en 2006, el ascensor de su edificio se descompuso otra vez. Le molestó que gente que programa computadoras no pudiera hacer un ascensor que no se cayera. Muchos de esos fallos vienen de errores de memoria, y empezó a diseñar en su tiempo libre un lenguaje que los evitara: Rust.

El proyecto fue personal durante tres años. En 2009, **Mozilla** decidió patrocinarlo: seguía siendo abierto, pero la empresa pagó a ingenieros para trabajar en él. Y en 2010, en una conferencia de Mozilla en Columbia Británica, se presentó en público. La razón es práctica: Firefox es un programa enorme en C++, un navegador abre páginas que no controla (cualquiera puede publicar una) y todo error de memoria es una puerta de entrada. Mozilla quería un lenguaje con el que escribir un navegador más seguro y que aprovechara varios núcleos.

De ahí salió **Servo**, un motor de navegador experimental escrito en Rust. Su pieza más conocida llegó a Firefox: **Stylo**, el motor que calcula los estilos **CSS** (*Cascading Style Sheets*, las hojas de estilo que dan forma a una página) de una página, se presentó en 2017 como parte de Firefox Quantum (Firefox 57), y su código vino de Servo. Fue una de las piezas de Rust más grandes que llegaron a Firefox; antes, desde Firefox 48 (2016), ya corría en Rust un analizador de archivos MP4 (un formato de video).

*Diagrama: **Línea de tiempo de Rust, a escala.** Arriba, el lenguaje: Graydon Hoare lo empieza en 2006, Mozilla lo patrocina en 2009, se presenta en 2010, Rust 1.0 sale el 15 de mayo de 2015, y las ediciones 2018, 2021 y 2024 llegan con las versiones 1.31, 1.56 y 1.85. Hoy, en diciembre de 2026, la versión estable es la 1.100. Abajo, adopción: Stylo en Firefox, Firecracker de Amazon, la Rust Foundation, Linux 6.1 y Android.* ([ver el diagrama](https://aaramirez.github.io/rust/01-por-que-rust.html#01-diagrama-4))

## La versión 1.0 (2015) y la promesa de estabilidad

Entre 2010 y 2015 Rust cambió mucho: lo que compilaba un mes dejaba de compilar el siguiente, porque el lenguaje se estaba inventando. El **15 de mayo de 2015** salió **Rust 1.0**. Según el anuncio oficial, esa versión marcó el fin de esa inestabilidad y «el comienzo oficial de nuestro compromiso con la estabilidad»: los cambios que rompen programas quedaron prácticamente fuera de juego (con excepciones, como correcciones de errores del compilador). Es la misma idea que el curso de Go cuenta para su versión 1.0, y es la que permite que una empresa apueste por un lenguaje.

Pero estable no quiere decir quieto. Rust cambia con un horario fijo, el de los **trenes** (*release trains*). Cada seis semanas sale una versión **estable** (*stable*); la que saldrá en la siguiente pasa esas seis semanas en **beta** (*beta*, en prueba) y la siguiente a esa se arma cada noche en **nightly** (*nightly*, la rama experimental). Lo que no está listo a tiempo no retrasa el tren: espera al siguiente.

> **Imagínalo así.** Es como un tren de cercanías con horario fijo. No importa cuántos pasajeros haya: sale a su hora. Si tu equipaje (tu novedad) no llegó a tiempo, no se detiene el tren: viajas en el siguiente, seis semanas después. Así, el lenguaje avanza a ritmo constante sin esperar a nadie y sin sorpresas.

La cuenta es exacta y la puedes hacer tú. Rust 1.85 salió el 20 de febrero de 2025; cada versión nueva sale 42 días después de la anterior, así que la 1.100 salió quince trenes después, el **12 de noviembre de 2026**, y la 1.100.1, una corrección, el 27 de noviembre. Esa es la versión con la que se escribió este curso. En el segundo laboratorio puedes mover una fecha y ver qué versión estaba estable ese día.

*Diagrama: **Los trenes de versiones.** Tres filas: nightly, beta y estable. Cada seis semanas todo avanza: la 1.102, que hoy es nightly, será beta el 24 de diciembre de 2026 y estable el 4 de febrero de 2027. A la derecha, las **ediciones** (*editions*): 2015, 2018, 2021 y 2024, que cada proyecto elige con `edition = "2024"` en su `Cargo.toml`.* ([ver el diagrama](https://aaramirez.github.io/rust/01-por-que-rust.html#01-diagrama-5))

Cada tres años, más o menos, el equipo agrupa los cambios que no caben sin romper algo en una **edición** (*edition*): la de 2018 llegó con Rust 1.31 (diciembre de 2018) y trajo, entre otras cosas, los *préstamos no léxicos* (*non-lexical lifetimes*) que hacen el **verificador de préstamos** (*borrow checker*, la parte del compilador que revisa quién presta qué) más amable (se verán en el capítulo 5); la de 2021 llegó con la 1.56 (octubre de 2021) y la de 2024, con la **1.85** (febrero de 2025). La promesa es que una edición nueva no parte el ecosistema: cada proyecto elige la suya, y un proyecto de 2015 se enlaza sin problema con uno de 2024. El proyecto del curso, `analizador-rs`, usa la de 2024 y pide Rust 1.85 o más nuevo.

Entre edición y edición, el lenguaje también suma cosas por los trenes. Dos que vas a usar: `async`/`await` (programación asíncrona, la versión 1.39 de noviembre de 2019, capítulo 9) y `let else` (la 1.65, noviembre de 2022, capítulo 6).

> **Laboratorio interactivo: Línea de tiempo de Rust: versiones, ediciones y adopción**
>
> Elige un hito en la línea de tiempo (está a escala: mira los nueve años entre el primer borrador y la 1.0) o usa los botones «Anterior» y «Siguiente». Debajo, un deslizador de fechas calcula qué versión de Rust estaba estable ese día contando trenes de 42 días desde la 1.85.
>
> Se usa en la página: https://aaramirez.github.io/rust/01-por-que-rust.html#01-lab-2

## Rust llega a Linux, Android, Windows y la nube

Con la 1.0 y los trenes, grandes empresas se animaron a escribir código nuevo en Rust. El criterio fue casi siempre el mismo: no reescribir lo viejo, sino escribir en Rust lo nuevo.

- **Linux.** El núcleo de Linux está escrito en C desde 1991. En diciembre de 2022 se publicó **Linux 6.1**, la primera versión con soporte inicial para escribir módulos del núcleo en Rust (al principio, lo mínimo para construir uno de ejemplo). La documentación está en la [guía de Rust del kernel](https://docs.kernel.org/rust/index.html).
- **Android.** En noviembre de 2025 Google informó que las vulnerabilidades de memoria de Android habían bajado a menos del 20 % del total por primera vez, después de 76 % en 2019 y 35 % en 2022.
- **Windows.** En 2023, el responsable de seguridad del sistema operativo de Microsoft dijo en una conferencia de seguridad que Windows empezaba a incorporar Rust en partes del núcleo, y no que se reescribiría todo. Es la misma estrategia: Rust para lo nuevo y para las piezas más expuestas.
- **La nube.** **Firecracker**, el monitor de máquinas virtuales ligeras con que **AWS** (*Amazon Web Services*, la nube de Amazon) corre servicios como Lambda (funciones que corren bajo demanda) y Fargate (contenedores sin servidores que administrar), está escrito en Rust. En 2021 se fundó la **Rust Foundation**, una organización sin fines de lucro que cuida el lenguaje, con AWS, Google, Microsoft y otras empresas entre sus miembros fundadores, para que Rust ya no dependa de una sola.

Hay más: servidores web, herramientas de línea de comandos y, como verás en el capítulo 10, programas que corren dentro del navegador con WebAssembly. Una advertencia honesta: Rust no es el lenguaje de todo. Es más difícil de aprender que Python, Go o JavaScript, y para un servicio web común, cualquiera de ellos hace el trabajo. Rust brilla donde el costo de un error de memoria es alto o donde cada milisegundo y cada megabyte cuentan. El capítulo 11 vuelve sobre cuándo elegirlo.

> **En la práctica.** **Cómo entra Rust en un proyecto que ya existe.** Casi nadie reescribe un programa grande. El patrón que usan Android, Linux y Windows es el mismo: se elige una pieza nueva o muy expuesta (un lector de formatos de archivo, un controlador, un analizador), se escribe en Rust y se conecta con el resto, que sigue en C o C++, a través de una **interfaz de funciones extranjeras** (*foreign function interface*, FFI). Así el código viejo no se toca y la superficie de errores de memoria solo crece menos. El capítulo 11 muestra cómo se conectan las dos mitades.

## El analizador de registros: el programa que crece en todo el curso

Volvamos a Gonzalo. Los registros del servicio `pedidos` son texto: una línea por cosa que pasó, con campos separados por espacios. Estas son las doce líneas de la muestra que usa el curso, con las que empieza el incidente (el archivo completo de la noche, que genera un programa del proyecto, tiene 180.096 líneas y unos 12 MB):

```
2026-11-27T19:39:58-05:00 INFO pedidos GET /api/v1/pedidos 200 41ms
2026-11-27T19:39:59-05:00 INFO pedidos POST /api/v1/pedidos 201 87ms
2026-11-27T19:40:00-05:00 INFO pedidos GET /api/v1/pedidos/59521 200 23ms
2026-11-27T19:40:01-05:00 WARN pedidos réplica 9 sin conexión a la base de datos
2026-11-27T19:40:02-05:00 ERROR pedidos POST /api/v1/pedidos 503 2003ms
2026-11-27T19:40:03-05:00 WARN pedidos GET /api/v1/pedidos/59530 403 12ms
2026-11-27T19:40:04-05:00 WARN pedidos réplica 10 sin conexión a la base de datos
2026-11-27T19:40:05-05:00 ERROR pedidos GET /api/v1/pedidos 503 2001ms
2026-11-27T19:40:06-05:00 INFO pedidos POST /api/v1/pedidos 201 95ms
2026-11-27T19:40:07-05:00 INFO pedidos GET /api/v1/pedidos 200 38ms
2026-11-27T19:40:08-05:00 INFO pedidos GET /salud/lista 200 3ms
2026-11-27T19:40:09-05:00 INFO pedidos GET /api/v1/pedidos/59521 200 19ms
```

Cada línea tiene la **hora**, el **nivel** (`INFO`, `WARN` o `ERROR`), el **servicio** y, después, una petición (método, ruta, estado **HTTP** (*HyperText Transfer Protocol*, el protocolo de la web) y duración con el sufijo `ms`) o un mensaje libre, como «réplica 9 sin conexión…». Se ve el incidente a simple vista: en la línea 4, la réplica 9 pierde su conexión; en la 5, un `503` que tardó 2003 ms. Pero leer doce líneas es fácil; leer ciento ochenta mil, no.

El analizador convierte cada línea en un dato con forma (una `Linea`, o un `ErrorDeLinea` si la línea está dañada) y suma todas en un `Resumen`. Es el programa de todo el curso: cada capítulo agrega una pieza.

*Diagrama: **El analizador de registros.** A la izquierda, el archivo de registros. Cada línea pasa por `leer_linea`, que devuelve una `Linea` o un `ErrorDeLinea`. Las líneas leídas se suman en un `Resumen`. Abajo, el capítulo que construye cada pieza: el dueño de los datos (4), los slices (5), los enums (6), los iteradores (7), los errores (8), los hilos (9) y WebAssembly (10).* ([ver el diagrama](https://aaramirez.github.io/rust/01-por-que-rust.html#01-diagrama-6))

El primer programa del analizador está en `examples/cap01_hola.rs` del proyecto. Lee una línea del incidente y dice qué encontró:

```
use analizador::{ErrorDeLinea, Evento, leer_linea};

fn main() -> Result<(), ErrorDeLinea> {
    println!("Hola, analizador de Tienda Ejemplo");

    let texto = "2026-11-27T19:40:02-05:00 ERROR pedidos POST /api/v1/pedidos 503 2003ms";
    let linea = leer_linea(texto)?;

    println!("hora:     {}", linea.hora);
    println!("nivel:    {}", linea.nivel);
    println!("servicio: {}", linea.servicio);
    if let Evento::Peticion { metodo, ruta, estado, ms } = linea.evento {
        println!("petición: {metodo} {ruta} respondió {estado} en {ms} ms");
    }
    Ok(())
}
```

No hace falta entender todo hoy. Línea por línea:

- `use analizador::{…}`: trae tres piezas de la biblioteca del proyecto (`leer_linea` y dos tipos) para poder nombrarlas.
- `fn main() -> Result<(), ErrorDeLinea>`: `main` es donde empieza el programa. Su resultado es un `Result`, el tipo de Rust para «salió bien o falló con este error»; el capítulo 8 lo explica. No hay excepciones: un error es un valor más.
- `let texto = "…";`: guarda la línea en una variable. En Rust las variables no cambian salvo que lo pidas (`let mut`).
- `leer_linea(texto)?`: convierte el texto en una `Linea`. El `?` quiere decir «si falló, termina y devuelve el error; si salió bien, dame el resultado».
- `if let Evento::Peticion { … } = linea.evento`: una línea puede ser una petición o un mensaje (dos formas de un mismo tipo, un `enum`, capítulo 6); este `if let` entra solo si es una petición y saca sus cuatro campos.
- `println!`: imprime. El signo de exclamación dice que es una **macro** (*macro*), no una función (capítulo 11).

Con Rust instalado (el capítulo 3 explica cómo), se corre con `cargo run --example cap01_hola` (`cargo` es la herramienta que compila y corre los proyectos de Rust):

```
Hola, analizador de Tienda Ejemplo
hora:     2026-11-27T19:40:02-05:00
nivel:    ERROR
servicio: pedidos
petición: POST /api/v1/pedidos respondió 503 en 2003 ms
```

Hay algo que no se ve y que es la razón de este curso: `linea.hora`, `linea.servicio` y los demás textos **no son copias**. Apuntan al texto original. Ese ahorro, que en C sería una fuente de errores de memoria (¿y si el texto original se libera antes?), en Rust es seguro, y el capítulo 5 explica por qué.

### Práctica (en la terminal): Corre el primer programa y busca el incidente en la muestra

Descarga el proyecto `analizador-rs`, comprueba que tienes Rust (necesitas 1.85 o más nuevo; si `cargo --version` no se reconoce, mira el [capítulo 3](https://aaramirez.github.io/rust/03-herramientas.html) o instala desde [rustup.rs](https://rustup.rs/) y abre una terminal nueva) y corre los dos programas del capítulo. La primera vez, `cargo` descarga de crates.io las dependencias de los ejemplos: hace falta conexión a internet y tarda un poco.

```
# Windows
cd $HOME
curl.exe -L -o analizador-rs.zip https://aaramirez.github.io/rust/analizador-rs.zip
Expand-Archive analizador-rs.zip -DestinationPath .
cd analizador-rs

# macOS y Linux
cd ~
curl -L -o analizador-rs.zip https://aaramirez.github.io/rust/analizador-rs.zip
unzip analizador-rs.zip
cd analizador-rs
```

Desde la carpeta `analizador-rs`:

```
cargo --version
cargo run --example cap01_hola
cargo run --example cap01_incidente
cargo test
```

1. Mira la versión de `cargo` y confirma que es 1.85 o más nueva.
2. Corre `cap01_hola` y compara cada línea con la línea del registro que lee.
3. Corre `cap01_incidente`. Abre `examples/cap01_incidente.rs` y busca dónde decide qué es una petición fallida (`estado >= 500`).
4. En `examples/cap01_hola.rs`, cambia el estado `503` (el que va antes de `2003ms`) por `5O3`, con la letra O, guarda y vuelve a correr.

**Qué observar:** `cap01_hola` imprime las cinco líneas de arriba. `cap01_incidente` encuentra las dos peticiones fallidas de la muestra: `línea 5: /api/v1/pedidos -> 503 en 2003 ms` y `línea 8: /api/v1/pedidos -> 503 en 2001 ms`, y termina con `2 de 10 peticiones fallaron`. Con la letra O, el programa no compila mal ni lee basura: se detiene con `Error: EstadoInvalido("5O3")`, es decir, el error de la línea dañada llega a `main` como un valor y sale como mensaje. `cargo test` corre las pruebas de la biblioteca. Los tiempos y los mensajes de descarga cambian de una máquina a otra.

## Lo que te llevas

**Mover los errores de memoria del momento de ejecución al momento de compilación.** C y C++ aceptan los cuatro errores clásicos (usar memoria liberada, liberarla dos veces, desbordar un búfer y el puntero nulo) y los pagan en producción; cerca del 70 % de las fallas graves de seguridad de Microsoft y de Chromium vienen de la memoria. Graydon Hoare empezó Rust en 2006, Mozilla lo patrocinó en 2009 y lo anunció en 2010, y la 1.0 (15-5-2015) prometió estabilidad con trenes de seis semanas y ediciones cada tres años. Hoy está en Linux (6.1), Android, Windows y la nube, casi siempre en código nuevo. El analizador de Gonzalo ya lee una línea del incidente. El [próximo capítulo](https://aaramirez.github.io/rust/02-memoria.html) explica cómo lo logra Rust sin recolector de basura (*garbage collector*).

## Pruébate

### Pruébate

- **¿Cuáles son los cuatro errores clásicos de memoria?**
  Respuesta: Usar memoria liberada, liberar dos veces el mismo bloque, desbordar un búfer (leer o escribir más allá del final de un arreglo) y usar un puntero nulo.
- **¿Por qué en C esos errores pueden pasar las pruebas y fallar en producción?**
  Respuesta: Porque son comportamiento indefinido: el compilador acepta el programa y no promete qué pasa; el resultado depende de qué más esté en memoria en ese momento.
- **¿Qué cifra comparten Microsoft y Chromium?**
  Respuesta: Que cerca del 70 % de sus vulnerabilidades o errores graves de seguridad son problemas de seguridad de memoria.
- **¿Qué ofrece Rust frente a C en esos cuatro errores?**
  Respuesta: Que el compilador los rechace (o, para el índice fuera de rango que llega al correr, que el programa se detenga con un mensaje claro), en vez de dejarlos pasar.
- **¿Cada cuánto sale una versión de Rust y qué es una edición?**
  Respuesta: Cada seis semanas sale una versión estable; una edición (2015, 2018, 2021, 2024) agrupa cada tres años más o menos los cambios que no caben sin romper algo, y cada proyecto elige la suya en `Cargo.toml`.
- **¿Cómo entra Rust en proyectos como Linux o Android?**
  Respuesta: Como código nuevo o de las piezas más expuestas, conectado con el código viejo en C o C++, sin reescribirlo todo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el comportamiento indefinido en C y por qué un compilador puede optimizar suponiendo que nunca ocurre?
   Pista: busca «undefined behavior compiler optimization».
2. ¿Cómo se asigna un CVE y qué mide la puntuación CVSS (*Common Vulnerability Scoring System*, la escala de gravedad)?
   Pista: busca «CVE CVSS score».
3. ¿Qué es un módulo del núcleo de Linux y por qué es delicado escribirlo en C?
   Pista: busca «Linux loadable kernel module».
4. ¿Qué fue Servo después de Mozilla, y quién lo mantiene hoy?
   Pista: busca «Servo browser engine Linux Foundation».
5. ¿Qué es LLVM (una infraestructura para construir compiladores) y qué papel tiene en el compilador de Rust?
   Pista: busca «rustc codegen LLVM».

## Para saber más

### Para saber más

- [Announcing Rust 1.0](https://blog.rust-lang.org/2015/05/15/Rust-1.0/) · el anuncio oficial (15 de mayo de 2015), en inglés
- [How Rust went from a side project to the world's most-loved programming language](https://www.technologyreview.com/2023/02/14/1067869/rust-worlds-fastest-growing-programming-language/) · MIT Technology Review, 2023, la historia de Graydon Hoare y el ascensor, en inglés
- [El libro de Rust](https://doc.rust-lang.org/book/) · el manual oficial, gratuito
- [La guía de ediciones](https://doc.rust-lang.org/edition-guide/) · qué trae cada edición y por qué son compatibles, en inglés
- [Todas las versiones de Rust](https://blog.rust-lang.org/releases/) · el calendario de los trenes, en inglés
- [Memory safety en Chromium](https://www.chromium.org/Home/chromium-security/memory-safety/) · de dónde sale el 70 %, en inglés
- [Rust in Android: move fast and fix things](https://blog.google/security/rust-in-android-move-fast-fix-things/) · Google, noviembre de 2025, en inglés
- [Rust support in Linux 6.1](https://lwn.net/Articles/910762/) · LWN.net (sitio de noticias del mundo Linux), octubre de 2022, en inglés
- [We need a safer systems programming language](https://www.microsoft.com/en-us/msrc/blog/2019/07/we-need-a-safer-systems-programming-language) · MSRC, julio de 2019, de dónde sale el 70 % de Microsoft, en inglés
- [Rust Playground](https://play.rust-lang.org/) · probar Rust en el navegador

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

---

# Herramientas: rustup, cargo y compañía

*Antes de escribir la primera línea del analizador, Gonzalo Zambrano necesita que Rust esté instalado, que el proyecto se cree y se compile con un comando, y que el compilador le hable de forma que se entienda. Este capítulo es el único del curso que instala Rust: recorre rustup (las versiones), cargo (proyectos y dependencias), los dos modos de compilar, rustfmt y clippy (formato y consejos) y, sobre todo, cómo leer los mensajes del compilador. Al final tendrás el analizador compilado y medido en depuración y en release.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/rust/03-herramientas.html.

Gonzalo Zambrano, ingeniero de plataforma de Tienda Ejemplo, va a escribir el analizador de registros con el que leerá la noche del incidente INC-118 (el número del ticket de incidente de [DevOps](https://aaramirez.github.io/devops/10-sre.html); el [capítulo 1](https://aaramirez.github.io/rust/01-por-que-rust.html) cuenta qué pasó). Antes de la primera línea de Rust necesita tres cosas: tenerlo instalado, poder crear y compilar un proyecto con un solo comando y entender al compilador cuando se queje. Y se va a quejar, porque Rust es estricto a propósito: es el que verifica por ti lo que en C descubrirías en producción.

Lo curioso es cuánto se ha cuidado esa conversación. Muchos lenguajes tienen un compilador y, aparte, un montón de herramientas que cada equipo arma a su manera. Rust trae las suyas de serie y todas se llaman igual en cualquier computadora. Este capítulo las recorre, y es el único del curso que explica cómo instalar Rust: los demás lo dan por hecho y te remiten aquí.

## `rustup`: versiones estable, beta y *nightly*

> **Imagínalo así.** Piensa en la tienda de aplicaciones de tu celular: instala una aplicación, la mantiene al día y, si hace falta, te deja elegir otra versión sin tocar el resto del teléfono. `rustup` hace lo mismo con Rust, y además deja tener varias versiones instaladas a la vez: una principal para trabajar y otras para probar.

**`rustup`** es el instalador y gestor de versiones de Rust: baja el compilador y sus herramientas, las mantiene al día y deja cambiar de versión con un comando. Lo que instala se llama **cadena de herramientas** (*toolchain*): el compilador `rustc`, el gestor de proyectos `cargo`, la biblioteca estándar y las demás piezas de la figura. Elegir de cuál **canal** (*channel*) viene es lo que más usarás de `rustup`; son los tres trenes del [capítulo 1](https://aaramirez.github.io/rust/01-por-que-rust.html):

- **stable** (estable): la que usa casi todo el mundo y la que se instala por omisión. Sale cada seis semanas.
- **beta**: la que será la próxima estable; sirve para que los proyectos comprueben que no se les rompe nada.
- **nightly** (nocturna): se compila cada noche, con funciones todavía no estabilizadas. Es para quien desarrolla el propio Rust o necesita una función experimental.

*Diagrama: **De rustup a tu programa.** A la izquierda, `rustup` instala y actualiza. En el centro, la cadena de herramientas con sus piezas: el compilador `rustc`, el gestor `cargo`, `rustfmt`, `clippy`, la biblioteca estándar, la documentación y, como componente aparte, `rust-analyzer`. A la derecha, tu terminal le habla a `cargo` y tu editor, a `rust-analyzer`.* ([ver el diagrama](https://aaramirez.github.io/rust/03-herramientas.html#03-diagrama-1))

Los trenes, la promesa de estabilidad y las ediciones se explicaron en el [capítulo 1](https://aaramirez.github.io/rust/01-por-que-rust.html) (con su figura y un laboratorio que cuenta trenes). Lo que toca aquí es lo propio de `rustup`: a diciembre de 2026 la estable es la **1.100.1**, y la beta, la 1.101. Cada proyecto declara su edición en `Cargo.toml`, y aquí usamos la 2024.

Algunos comandos de `rustup` que conviene conocer (la guía `guia/cap03.md` del proyecto trae lo que imprime cada uno):

- `rustup update` baja la última versión del canal que uses.
- `rustup show` dice cuál cadena de herramientas está activa.
- `rustup component add rust-analyzer` agrega una pieza que no viene de serie.
- `cargo +beta build` compila una vez con otro canal, sin cambiar el que usas siempre.
- Un archivo `rust-toolchain.toml` en la carpeta del proyecto fija la versión de ese proyecto, y `rustup` la usa sola, descargándola si no la tiene. Es la forma de que todo un equipo compile con lo mismo.

En Windows hay una decisión al instalar. Para producir un `.exe`, Rust necesita un **enlazador** (*linker*), un programa que une las piezas compiladas. La instalación recomendada (la cadena `msvc`, de *Microsoft Visual C++*) usa el de Visual Studio, y `rustup-init.exe` ofrece instalarlo por ti; la licencia de la edición Community de Visual Studio no cubre cualquier uso empresarial, así que en una empresa conviene confirmar cuál edición corresponde. La alternativa es la cadena `gnu` (`stable-x86_64-pc-windows-gnu`), que trae su propio enlazador y no necesita Visual Studio: es la que usa este curso en su máquina de pruebas, y para lo que haremos funciona igual.

## `cargo new`, `cargo build` y `cargo run`

> **Imagínalo así.** Un jefe de obra no coloca ladrillos ni mezcla cemento: lee los planos, pide los materiales al proveedor, llama al albañil y revisa que la obra quede donde debe. **`cargo`** hace eso con tu programa: lee el plano (`Cargo.toml`), baja las bibliotecas que necesitas, llama al compilador y deja el resultado en su carpeta. Quien viene de Python lo conoce como `pip` más `venv` más `pytest` en uno; quien viene de JavaScript, como `npm`; quien viene de Go, como el comando `go`.

Un proyecto se crea con un comando:

```
cargo new saludo
```

`cargo` crea la carpeta `saludo/` con un `Cargo.toml`, un `src/main.rs` con un «Hello, world!» ya escrito, un `.gitignore` y, si tienes `git`, un repositorio. Los tres comandos del día a día:

- **`cargo build`** compila y deja el ejecutable en `target/debug/`.
- **`cargo run`** compila (si hace falta) y lo corre.
- **`cargo check`** solo verifica que el código sea válido, sin generar el ejecutable. Es el más rápido, y el que `rust-analyzer` corre en segundo plano mientras escribes.

Un **crate** (*crate*, «caja») es la unidad de compilación y de publicación de Rust: o una biblioteca o un programa. `saludo` es un crate de programa (tiene `src/main.rs`); el analizador del curso es un crate de biblioteca (`src/lib.rs`) con programas de ejemplo al lado, en `examples/`, que se corren con `cargo run --example nombre`. Un **paquete** (*package*) es lo que describe un `Cargo.toml`, y puede contener uno o varios crates.

### Práctica (en la terminal): Instala Rust, comprueba la versión y corre tu primer programa

Vas a instalar `rustup` (si aún no lo tienes), crear un proyecto nuevo y correrlo. Necesitas conexión a internet y algunos cientos de MB libres. En Windows, `rustup-init.exe` (desde `https://rustup.rs/`) es la alternativa a `winget` (el instalador de programas por línea de comandos de Windows); la ventana que abre te hace preguntas: la opción 1, la instalación por omisión, sirve. Si ya tienes Rust, salta al segundo bloque.

```
# Windows
winget install Rustlang.Rustup

# macOS y Linux
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Cierra la terminal y ábrela otra vez para que encuentre `cargo`. Después:

```
rustc --version
cargo --version
rustup show
cargo new saludo
cd saludo
cargo run
cargo run
```

1. Anota la versión que imprime `rustc --version` (a diciembre de 2026 es `rustc 1.100.1 (20ddd0171 2026-11-25)` o una más nueva).
2. Mira qué dice `rustup show` en «active toolchain».
3. Abre `saludo/Cargo.toml` y `saludo/src/main.rs`. Cambia el mensaje y vuelve a correr `cargo run`.

**Qué observar:** la primera vez que corres `cargo run`, imprime `Compiling saludo`; la segunda, solo `Finished` y `Running`, porque no hay nada nuevo que compilar. En `target/debug/` aparece el ejecutable. Todo esto sale idéntico en Windows, macOS y Linux: es lo que hace que un equipo comparta instrucciones sin variantes por sistema.

## `Cargo.toml`, crates.io y las versiones semánticas

El archivo `Cargo.toml` (**TOML**, *Tom's Obvious Minimal Language*, es un formato de configuración sencillo, de secciones y `clave = valor`) es el plano del proyecto. El del analizador, resumido:

```
[package]
name = "analizador"
version = "0.1.0"
edition = "2024"
rust-version = "1.85"

[dependencies]

[dev-dependencies]
anyhow = "1.0.105"
rayon = "1.12.0"
thiserror = "2.0.21"
tokio = { version = "1.54.1", features = ["rt-multi-thread", "macros", "time", "sync", "fs"] }
```

`[package]` da el nombre, la versión del propio proyecto, la edición del lenguaje y `rust-version`, la versión mínima de Rust que el proyecto promete soportar (el curso pide 1.85 o más nueva, la primera con la edición 2024). `[dependencies]` lista las bibliotecas que el programa necesita; está vacía porque la biblioteca del analizador no depende de nada. `[dev-dependencies]` son las que solo usan los ejemplos y las pruebas, no quien use el analizador desde otro proyecto. Las líneas con `features` activan partes opcionales de una biblioteca.

*Diagrama: **El proyecto y lo que hace `cargo`.** A la izquierda, las carpetas de un proyecto recién creado: `Cargo.toml` (la receta), `Cargo.lock` (las versiones exactas), `src/main.rs` (tu código) y `target/` (lo que `cargo` fabrica, con `debug/` y `release/`). A la derecha, `cargo` lee `Cargo.toml`, baja las dependencias de crates.io a una caché, llama a `rustc` y deja el resultado en `target/`.* ([ver el diagrama](https://aaramirez.github.io/rust/03-herramientas.html#03-diagrama-2))

**crates.io** es el registro público donde la comunidad publica sus crates, y `docs.rs` genera y publica la documentación de cada uno. Cuando una dependencia aparece en `Cargo.toml`, `cargo` la baja de ahí, la compila y la enlaza. Agregar una es un comando (`cargo add rand`) o una línea. El registro se anunció unos seis meses antes de Rust 1.0 y desde entonces es el centro del ecosistema. Conviene recordar que cualquiera puede publicar un crate, así que las dependencias de un proyecto serio se eligen y se revisan, como cualquier código ajeno.

Las versiones siguen la **versión semántica** (*semantic versioning*, SemVer): tres números, `MAJOR.MINOR.PATCH`. El primero sube cuando algo se rompe, el segundo cuando se agrega algo compatible y el tercero cuando se corrige un error. Cuando escribes `rayon = "1.12.0"` en realidad pides «`1.12.0` o una más nueva que sea compatible», es decir, cualquier `1.x.y` desde la 1.12.0 pero no la 2.0.0. Así `cargo` puede aplicarte correcciones sin romperte el programa. Es lo que se llama requisito de **caret** (`^1.12.0`), el que se usa si no escribes nada más. Hay una excepción importante: mientras el primer número es 0, cada versión del medio puede romper, así que `0.2.3` acepta hasta antes de la `0.3.0`.

*Diagrama: **Qué acepta cada requisito.** Arriba, las tres partes del número de versión. Abajo, tres rectas de versiones con la banda de las que cada requisito acepta: `"1.2.3"` va de la 1.2.3 hasta antes de la 2.0.0; `"0.2.3"`, hasta antes de la 0.3.0; y `"~1.2.3"` (la tilde), solo hasta antes de la 1.3.0.* ([ver el diagrama](https://aaramirez.github.io/rust/03-herramientas.html#03-diagrama-3))

Pero entonces, ¿cómo logras que el analizador compile hoy y dentro de un año con las mismas versiones, si `Cargo.toml` admite rangos? Con **`Cargo.lock`**: la primera vez que compilas, `cargo` elige las versiones exactas y las anota ahí (el analizador tiene 17 paquetes en su `Cargo.lock`, con la versión y la huella de cada uno). Las compilaciones siguientes usan esas, hasta que pidas `cargo update`. `Cargo.toml` dice qué se acepta; `Cargo.lock` dice qué se usó. `cargo new` deja `Cargo.lock` bajo control de versiones: para un programa es lo recomendado, porque así todo el equipo compila lo mismo.

Con la edición 2024, `cargo` además elige solo versiones de dependencias que soporten tu `rust-version`: al agregar `rand` en un proyecto vacío, imprimió «Locking 8 packages to highest Rust 1.100.1 compatible versions». Para ver el árbol completo de dependencias de un proyecto, `cargo tree`.

*Diagrama: **Qué hace `cargo build`, paso a paso.** Lee de arriba abajo; el tiempo corre hacia abajo y cada flecha numerada es un mensaje. ① Escribes `cargo build`. ② `cargo` lee `Cargo.toml` y busca `Cargo.lock`. ③ ④ ⑤ (en color) solo ocurren la primera vez, o al agregar una dependencia: `cargo` pide a crates.io las versiones, baja los crates a su caché y anota las versiones exactas en `Cargo.lock`; si el archivo ya existe, se saltan. ⑥ `cargo` llama a `rustc`, que compila primero las dependencias y después tu crate. ⑦ `rustc` escribe el resultado en `target/`. ⑧ `cargo` avisa en la terminal. A la derecha, las cuatro fases.* ([ver el diagrama](https://aaramirez.github.io/rust/03-herramientas.html#03-diagrama-4))

## Compilación en modo depuración y en modo *release*

> **Imagínalo así.** Escribir un libro tiene dos momentos. Mientras lo escribes imprimes borradores rápidos, con márgenes anchos y notas a lápiz: sirven para corregir, no para vender. Cuando está listo, mandas a la imprenta una edición cuidada, que tarda más en prepararse y se lee mejor. El **modo depuración** (*debug*) es el borrador; el modo ***release*** («lanzamiento»), la edición final.

`cargo build` y `cargo run` usan por omisión el **perfil** (*profile*) de depuración, llamado `dev`: compila rápido, no optimiza y deja dentro información para un depurador. Con `--release` se usa el perfil `release`, que le pide al compilador optimizar a fondo: el código tarda más en compilarse y corre mucho más rápido. Cada uno escribe en su carpeta: `target/debug/` y `target/release/`.

*Diagrama: **Depuración frente a *release*, medido con Rust 1.100.1.** A la izquierda, ejecutar un cálculo largo (la criba de primos del ejemplo `cap03_criba`): unos 4 s en depuración y unos 0,3 s en *release*. Al centro, compilar el analizador desde cero con sus dependencias: unos 16 s frente a unos 36 s. A la derecha, el tamaño del ejecutable del analizador: unos 5,4 MB frente a unos 1,2 MB. Son medidas de una máquina con Windows y 8 núcleos: en la tuya cambian, la proporción se parece.* ([ver el diagrama](https://aaramirez.github.io/rust/03-herramientas.html#03-diagrama-5))

Con el analizador la diferencia se ve igual: leer y resumir las 180.096 líneas del registro completo de la noche del incidente (unos 12 MB) tarda unos 0,3 s en depuración y unos 0,03 s en *release*, con la lectura incluida (la mide `examples/cap03_medir.rs`, dentro del propio programa). Unas diez veces menos. Y como en la cuenta del tiempo de compilar interviene todo, la primera compilación de los ejemplos tarda más porque `cargo` compila también `rayon`, `tokio` y las demás dependencias; las siguientes solo recompilan tu código (unos 1,8 s en depuración y unos 2,6 s en *release* después de tocar `src/lib.rs`).

La regla práctica es sencilla: **desarrolla en depuración, mide y entrega en *release***. Medir el rendimiento de un programa en depuración no dice nada útil. Y hay una diferencia que no es de velocidad sino de comportamiento: en depuración, un **desbordamiento de enteros** (*integer overflow*: sumar 1 a un `u8` que vale 255, que no cabe) detiene el programa con un *panic* (la parada de emergencia de Rust: el programa se detiene con un mensaje, `attempt to add with overflow`); en *release* el número da la vuelta en silencio y vale 0. Es la configuración por omisión de cada perfil (`overflow-checks`), y se puede cambiar en `Cargo.toml`, igual que `opt-level` y otros ajustes:

```
[profile.release]
opt-level = 3
overflow-checks = true
```

> **Laboratorio interactivo: Depuración frente a *release*: el mismo programa, su tamaño y su velocidad**
>
> Elige un programa y pulsa «Ejecutar los dos»: las dos barras avanzan a la misma escala (la depuración tarda unos 6 s en pantalla) y ves cuál termina antes. La tabla de abajo da el comando, el tiempo de compilar y el tamaño del ejecutable. Marca la casilla del desbordamiento para ver qué hace cada modo con 255 + 1. Los números son los medidos en esta máquina con Rust 1.100.1 (los de «unos»); cambian un poco en cada corrida y en cada computadora. Con «Hola, mundo» nota que el ejecutable de depuración pesa unas cuatro veces más que el de *release*, aunque el programa es el mismo.
>
> Se usa en la página: https://aaramirez.github.io/rust/03-herramientas.html#03-lab-2

### Práctica (en la terminal): Mide el analizador en depuración y en *release*

Vas a compilar y correr el analizador de Gonzalo de las dos formas y a comparar. Necesitas Rust y el proyecto `analizador-rs` ([descárgalo aquí](https://aaramirez.github.io/rust/analizador-rs.zip) y descomprímelo). La primera corrida compila las dependencias de los ejemplos y necesita internet; puede tardar un minuto. Todo desde la raíz del proyecto.

```
cargo run --release --example generar
cargo run --example cap03_medir
cargo run --example cap03_medir -- registros/pedidos-2026-11-27.log
cargo run --release --example cap03_medir -- registros/pedidos-2026-11-27.log
cargo run --example cap03_criba
cargo run --release --example cap03_criba
```

1. El primer comando crea el registro completo de la noche (180.096 líneas, unos 12 MB). El segundo analiza la muestra de 12 líneas.
2. Apunta el tiempo y el «modo» de cada corrida sobre el registro completo.
3. Compara el tamaño de los dos ejecutables en la carpeta `target`: en `target/debug/examples/` y en `target/release/examples/` busca `cap03_medir` (con `.exe` en Windows).

**Qué observar:** sobre la muestra de 12 líneas el tiempo es de 0 ms en los dos modos: el modo solo importa cuando hay trabajo. Sobre el registro completo, la versión *release* es varias veces más rápida (aquí, de unos 0,3 s a unos 0,03 s). La criba, que es más pesada, muestra una diferencia aún mayor. Tus cifras serán otras; si las dos son casi iguales, revisa que de verdad usaste `--release`.

## `rustfmt` y `clippy`: el formato y el linter

Dos herramientas más vienen con `rustup`. **`rustfmt`** es el formateador oficial: reescribe el código con un único estilo (sangrías, espacios, saltos de línea), así que el equipo no discute cómo se escribe. Se usa con `cargo fmt`, y `cargo fmt --check` solo avisa si algo estaría distinto, sin cambiarlo. Quien conozca Prettier, Black o `gofmt` ya sabe de qué va.

**`clippy`** es un **linter** (*linter*, un revisor que busca construcciones sospechosas aunque compilen) con cientos de reglas, cada una con su explicación. Con un código que compila pero que se puede mejorar dice, por ejemplo, «el índice `i` solo se usa para indexar `lineas`: recorre con un iterador» o «compara con `is_empty()` en lugar de `len() == 0`». Se corre con `cargo clippy`, y `cargo clippy -- -D warnings` convierte cada aviso en un error, que es lo que se hace en una **integración continua** (*continuous integration*, CI: un servidor que corre las pruebas y las revisiones cada vez que alguien propone un cambio). Los avisos de `clippy` enseñan: cada uno trae un enlace a una página que explica por qué.

El proyecto del curso sigue una regla desde el principio, y Gonzalo la automatiza con tres comandos que corre antes de aceptar un cambio:

```
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
```

> **En la práctica.** Los tres comandos de arriba son, casi tal cual, lo que corre la integración continua de muchos proyectos de Rust: formato, linter y pruebas. Si alguno falla, el cambio no entra. Como `cargo fmt` y `clippy` vienen con `rustup`, no hay que decidir qué herramienta usar ni configurar nada: la discusión sobre estilo termina el primer día. En un equipo mixto, es también lo que permite que alguien que llega de Python o de Java revise código de Rust sin saber todavía todos los detalles del lenguaje: el linter le señala lo que conviene mirar.

### Práctica (en el navegador): Prueba `rustfmt`, `clippy` y el modo *release* en el Rust Playground

El [Rust Playground](https://play.rust-lang.org/) es un editor de Rust en el navegador, gratuito y sin registro. Pega este código, que compila pero está mal formateado y tiene costumbres que `clippy` corrige:

```
fn main(){
let   lineas=vec!["a","b"];
    for i in 0..lineas.len() { println!("{}",lineas[i]); }
    if lineas.len() == 0 { println!("vacío"); }
}
```

1. Pulsa **Run** y mira la salida. Al lado del botón hay un menú desplegable con **Build** (solo compilar), **Test** y otras opciones; y arriba, un botón que dice `debug`: ahí eliges entre `debug` y `release`.
2. Abre el menú **Tools** y elige **Rustfmt**: el código se reescribe con el formato oficial.
3. En **Tools**, elige **Clippy**: aparecen los avisos de `needless_range_loop`, `len_zero` y `useless_vec`, cada uno con su sugerencia.
4. Abre el menú desplegable de **Run**: además de Build y Test ofrece ver el ensamblador (**ASM**, *assembly*, las instrucciones del procesador), el **LLVM IR** (la representación intermedia de LLVM, la infraestructura que genera el código final) y el código intermedio (**MIR**, *Mid-level Intermediate Representation*, la forma en que el compilador representa tu programa antes de generar código), y **Wasm**. En **Tools** hay, además de Rustfmt y Clippy, **Miri** y **Expand macros**.

**Qué observar:** el formato y los consejos son los mismos que en tu terminal: viven en las herramientas, no en el editor. Los avisos de `clippy` terminan en un enlace a su explicación; ábrelos.

## Los mensajes del compilador: cómo leerlos

Rust se hizo famoso por la calidad de sus mensajes de error: están pensados para explicar, no para acusar. Un mensaje siempre tiene la misma anatomía, y se lee igual aunque sea la primera vez que ves el error. Con un caso real, este programa:

```
fn main() {
    let estado: u16 = "503";
    println!("estado {estado}");
}
```

intenta guardar un texto (`"503"`) en una variable que declaró como número (`u16`, un entero sin signo de 16 bits). El compilador responde:

```
error[E0308]: mismatched types
 --> src/main.rs:2:23
  |
2 |     let estado: u16 = "503";
  |                 ---   ^^^^^ expected `u16`, found `&str`
  |                 |
  |                 expected due to this

For more information about this error, try `rustc --explain E0308`.
error: could not compile `saludo` (bin "saludo") due to 1 previous error
```

*Diagrama: **Las partes de un mensaje del compilador.** ① La gravedad (`error`), el código (`E0308`) y un resumen. ② La ubicación: archivo, línea y columna. ③ La línea de tu código. ④ El subrayado `^^^^^` sobre lo que falla, con la etiqueta de qué se esperaba y qué se encontró. ⑤ Una pista secundaria (`---`) que muestra de dónde viene la expectativa. ⑥ La invitación a leer la explicación larga con `rustc --explain`. ⑦ El resumen de `cargo`.* ([ver el diagrama](https://aaramirez.github.io/rust/03-herramientas.html#03-diagrama-6))

(En Windows la ruta se escribe `src\main.rs`.) Unos hábitos que ahorran mucho tiempo:

- **Lee de arriba abajo y arregla primero el primer error.** Muchos de los siguientes son consecuencia del primero y desaparecen solos.
- **Busca la etiqueta del subrayado**, la frase junto a los `^^^^^`. Casi siempre es la respuesta: aquí, «esperaba `u16`, encontró `&str`».
- **Mira las líneas `help` y `note`.** A veces el compilador ya te dice cómo arreglarlo, hasta con el código corregido. Con un nombre mal escrito (`peticines`), propone la variable `peticiones`; con `texto.length()`, que quizás quisiste decir `len`.
- **Un aviso (*warning*) no impide compilar**, pero no lo ignores: suele ser un olvido. `cargo fix` aplica solo las sugerencias seguras.
- **`rustc --explain E0308`** imprime una explicación larga con ejemplos del código de error, y todos están también en el [índice de errores](https://doc.rust-lang.org/error_codes/E0308.html) del sitio oficial. El código es además la mejor palabra para buscar en internet.

Este curso te va a mostrar los errores que más importan por ser los que protegen tu memoria: usar un valor después de moverlo (`E0382`, [capítulo 4](https://aaramirez.github.io/rust/04-ownership.html)) o tener dos préstamos que chocan ([capítulo 5](https://aaramirez.github.io/rust/05-prestamos-y-lifetimes.html)). Son los mismos mensajes, con la misma forma. Aprender a leerlos ahora es más de la mitad del trabajo de aprender Rust.

> **Laboratorio interactivo: Lee un error del compilador: cada parte del mensaje explicada**
>
> Elige uno de los cuatro mensajes (tres errores y un aviso) y pasa el ratón por encima de cada parte, o tócala, o recórrelas con el teclado o con los botones de abajo. La lectura explica qué es: la gravedad, el código, la ubicación, el subrayado, la etiqueta, las pistas y ayudas. Los mensajes son los reales de Rust 1.100.1, con las rutas escritas como en macOS y Linux. Prueba el de `E0599`: es el de alguien que viene de Python y escribe `.length()`.
>
> Pasa el ratón por una parte del mensaje, o tócala, o usa el teclado (Tab) o los botones de abajo. Los mensajes son los reales de Rust 1.100.1 (con las rutas escritas como en macOS y Linux).
>
> Se usa en la página: https://aaramirez.github.io/rust/03-herramientas.html#03-lab-1

## `rust-analyzer` en el editor

Hasta aquí todo fue en la terminal, pero casi nadie programa solo con ella. **`rust-analyzer`** es el servidor de lenguaje (*language server*) de Rust: un programa que corre en segundo plano y le explica el código a tu editor, por el protocolo estándar que casi todos los editores entienden. Desde Rust 1.64 (22 de septiembre de 2022) se instala como un componente más de `rustup` (`rustup component add rust-analyzer`).

Lo que aporta en el editor, y que se nota desde la primera hora:

- **Errores y avisos mientras escribes**, con subrayado rojo y los mismos mensajes del compilador, sin esperar a compilar.
- **Anotaciones de tipo** en gris junto al código (*inlay hints*): muestra el tipo que Rust dedujo para cada variable. Ayuda mucho para entender los préstamos y los tipos de los siguientes capítulos.
- **Ir a la definición**, buscar usos, renombrar un nombre en todo el proyecto y completar código con sugerencias.
- **Botones para correr y depurar** sobre `main` y sobre cada prueba.
- **Autocompletar** que conoce los tipos: al escribir un punto después de una variable, ofrece solo los métodos que ese tipo tiene.

En Visual Studio Code se instala con la extensión «rust-analyzer», y en otros editores (Zed, Neovim, Helix, los de JetBrains…) con su propio complemento o de serie. Cuando guardas, `rust-analyzer` ejecuta `cargo check` por detrás, así que el editor y la terminal siempre coinciden. Es el cierre natural del capítulo: las herramientas hablan el mismo idioma y se explican entre sí.

## Lo que te llevas

**Tratar al compilador como un compañero que explica, no como un obstáculo.** El problema de Gonzalo era empezar: instalar, crear el proyecto y entender qué le dice la máquina. `rustup` instala y actualiza Rust con tres canales y un tren cada seis semanas; `cargo new`, `build`, `run` y `check` hacen todo el trabajo de proyecto; `Cargo.toml` pide dependencias con versiones semánticas y `Cargo.lock` fija las que se usaron; el modo depuración sirve para escribir y el *release*, para medir y entregar; `rustfmt` y `clippy` acaban con las discusiones de estilo y enseñan buenas costumbres; y cada mensaje del compilador trae su código, su ubicación, su etiqueta y, a menudo, la solución. En el [capítulo 4](https://aaramirez.github.io/rust/04-ownership.html), el analizador abre su primer archivo y el compilador empieza a protegerte la memoria.

## Pruébate

### Pruébate

- **¿Cuál es la diferencia entre los canales stable, beta y nightly, y cada cuánto sale una versión estable?**
  Respuesta: Stable es la versión oficial que usa casi todo el mundo; beta es la que será la próxima estable, en seis semanas de prueba; nightly se compila cada noche, con funciones experimentales. Una versión estable sale cada seis semanas.
- **¿Para qué sirve un archivo `rust-toolchain.toml` en la carpeta de un proyecto?**
  Respuesta: Para fijar la versión de Rust (y los componentes) de ese proyecto: `rustup` la usa sola, descargándola si hace falta, de modo que todo el equipo compile con lo mismo.
- **¿Qué diferencia hay entre `cargo build`, `cargo run` y `cargo check`?**
  Respuesta: `build` compila y deja el ejecutable en `target/`, `run` compila (si hace falta) y lo corre, y `check` solo verifica que el código sea válido, sin generar el ejecutable: es el más rápido.
- **En `Cargo.toml` escribes `rayon = "1.12.0"`. ¿Qué versiones acepta? ¿Y si escribes `"0.2.3"`?**
  Respuesta: La primera acepta de la 1.12.0 hasta antes de la 2.0.0 (cualquier 1.x.y compatible). La segunda, de la 0.2.3 hasta antes de la 0.3.0, porque mientras el primer número es 0 cada versión del medio puede romper.
- **¿Qué guarda `Cargo.lock` y qué diferencia tiene con `Cargo.toml`?**
  Respuesta: `Cargo.toml` dice qué versiones se aceptan (rangos); `Cargo.lock` dice las versiones exactas que se usaron en la última compilación, para que todo el equipo y cada máquina compilen lo mismo.
- **¿Por qué no conviene medir la velocidad de un programa con `cargo run` a secas?**
  Respuesta: Porque compila en modo depuración, sin optimizaciones: puede ser unas diez veces más lento que la versión `--release`. Hay que medir con `--release`.
- **¿Qué pasa con `255u8 + 1` en un programa compilado en depuración y en uno compilado en *release*?**
  Respuesta: En depuración, el programa se detiene con un *panic* («attempt to add with overflow»); en *release*, por omisión, el número da la vuelta y vale 0, sin avisar.
- **Un compilador dice `error[E0425]: cannot find value `peticines` in this scope` y una línea `help: a local variable with a similar name exists`. ¿Qué haces?**
  Respuesta: Mirar la línea `help`: propone `peticiones`, que es el nombre bien escrito. Se corrige la errata y se vuelve a compilar.
- **¿Cuál es la diferencia entre `cargo fmt` y `cargo clippy`?**
  Respuesta: `cargo fmt` reescribe el formato del código (sangrías, espacios); `cargo clippy` no cambia nada: señala construcciones que compilan pero se pueden mejorar o que probablemente son errores.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué hace el enlazador con las bibliotecas del sistema (las de Visual C++ o las de mingw) y por qué la cadena `gnu` no necesita Visual Studio?
   Pista: busca «Rust windows-gnu vs windows-msvc» y «mingw-w64».
2. ¿Qué significan las partes de `x86_64-pc-windows-gnu` y en qué se diferencia de `x86_64-pc-windows-msvc`?
   Pista: busca «target triple».
3. ¿Cuánto espacio llega a ocupar `target/` en un proyecto grande, y qué hacen `cargo clean` y la variable `CARGO_TARGET_DIR` para controlarlo?
   Pista: busca «cargo clean» y «CARGO_TARGET_DIR» en el libro de Cargo.
4. ¿Qué hacen las opciones `lto` y `codegen-units` del perfil *release*, y por qué hacen más lenta la compilación pero más rápido el programa?
   Pista: busca «Cargo profiles lto» en la referencia de Cargo.
5. ¿Cómo se revisan las dependencias de un proyecto contra vulnerabilidades conocidas?
   Pista: busca «RustSec advisory database» y «cargo-audit».
6. ¿Qué es un *workspace* de Cargo y cuándo conviene tener varios crates en un mismo repositorio?
   Pista: busca «Cargo workspaces» en el libro de Rust.

## Para saber más

### Para saber más

- [El libro de Rust: instalación](https://doc.rust-lang.org/book/ch01-00-getting-started.html) · el primer capítulo del libro oficial: instalar, «Hello, world!» y cargo, en inglés
- [The Cargo Book](https://doc.rust-lang.org/cargo/) · la guía y la referencia oficial de cargo, incluidos los perfiles y las versiones, en inglés
- [The rustup book](https://rust-lang.github.io/rustup/) · canales, componentes y rust-toolchain.toml, en inglés
- [Índice de errores del compilador](https://doc.rust-lang.org/error_codes/E0308.html) · una página por cada código E0…, con ejemplos; este es el de E0308, en inglés
- [Lista de reglas de Clippy](https://rust-lang.github.io/rust-clippy/master/index.html) · cada aviso, con su explicación y ejemplos, en inglés
- [Manual de rust-analyzer](https://rust-analyzer.github.io/) · cómo instalarlo en cada editor y qué ofrece, en inglés
- [Versionado semántico](https://semver.org/lang/es/) · la especificación de las versiones MAJOR.MINOR.PATCH, en español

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

---

# Traits, genéricos, closures e iteradores

*Gonzalo Zambrano ya tiene cada línea del registro convertida en un tipo. Ahora quiere preguntarle cosas al archivo de la noche del incidente: cuántas peticiones tardaron más de un segundo, cuáles terminaron en un error del servidor (los estados de 500 a 599, que se escriben 5xx), cuánto duraron. Podría escribir un bucle distinto para cada pregunta, pero Rust le ofrece otra cosa: describir lo que quiere en una cadena de pasos pequeños y dejar que el compilador la convierta en el mismo código que escribiría a mano. Este capítulo explica las piezas que lo permiten: los traits, que dicen qué sabe hacer un tipo; los genéricos, que escriben una función una sola vez para muchos tipos; los closures, funciones que llevan consigo parte de su entorno, y los iteradores, que los encadenan sin costo extra.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/rust/07-traits-y-genericos.html.

## Traits: definir e implementar comportamiento

Hasta aquí, los tipos del analizador de Gonzalo (`Nivel`, `Linea`, `Evento`, `Resumen`) solo tenían datos y funciones propias. Pero muchas veces importa menos *qué es* un valor que *qué sabe hacer*: mostrarse en pantalla, compararse con otro, copiarse. Para eso Rust tiene los traits.

> **Imagínalo así.** Piensa en una **licencia** de oficio. Una obra necesita «alguien con licencia de electricista»: no le importa si es Marta, Hugo o una cuadrilla de tres; le importa que cada uno pueda hacer las mismas cosas (instalar un tomacorriente, revisar un tablero). La licencia no dice *cómo* trabaja cada persona, solo *qué promete saber hacer*. Un trait es esa licencia: una lista de métodos que un tipo promete tener. Cada tipo escribe su propia manera de cumplirla.

Un **trait** (*trait*, rasgo: una lista de métodos que un tipo promete implementar) se declara con la palabra `trait` y se cumple con `impl Trait for Tipo`. Este es uno del ejemplo `cap07_traits`, que describe en una línea cualquier cosa del registro:

```
trait Describir {
    fn describir(&self) -> String;
}

impl Describir for Nivel {
    fn describir(&self) -> String {
        format!("nivel {}", self.como_texto())
    }
}

impl Describir for Linea<'_> {
    fn describir(&self) -> String {
        match &self.evento {
            Evento::Peticion { metodo, ruta, ms, .. } => format!("{metodo} {ruta} en {ms} ms"),
            Evento::Mensaje(texto) => format!("mensaje: {texto}"),
        }
    }
}
```

`Nivel` y `Linea` no tienen nada en común, no heredan de una clase base ni comparten campos; solo cumplen el mismo contrato. Si vienes de **Java** o **Python**, la diferencia con una clase base es que aquí **no hay jerarquía**: un tipo puede cumplir tantos traits como quiera y no arrastra datos de nadie. Si vienes de **Go**, se parece a una interfaz, con una diferencia importante: en Go un tipo cumple una interfaz *sin decirlo* (por el solo hecho de tener los métodos); en Rust hay que escribir `impl Describir for Nivel`, y eso deja el contrato a la vista. Y si vienes de **Python**, es la versión comprobada por el compilador del «tipado de pato»: en lugar de descubrir en ejecución que un objeto no tiene el método, el error aparece al compilar.

*Diagrama: **El trait como contrato.** Arriba, el trait `Describir` con su único método, sin cuerpo: es la promesa. Abajo, tres tipos que la cumplen: `Nivel`, `Linea` y un tipo nuevo, punteado, que alguien escribirá mañana; cada flecha es un `impl`. Debajo de cada uno, lo que devuelve `describir()`. Una función que pida `T: Describir` acepta los tres sin saber cuál es cuál.* ([ver el diagrama](https://aaramirez.github.io/rust/07-traits-y-genericos.html#07-diagrama-1))

Un trait también puede traer **métodos con cuerpo por omisión**, que cada tipo hereda si no los reemplaza. Si `Describir` incluyera `fn en_mayusculas(&self) -> String { self.describir().to_uppercase() }`, `Nivel` y `Linea` lo tendrían gratis. Es la forma de Rust de compartir código sin herencia: se comparte a través del contrato.

Hay una regla que sorprende al principio, la **regla de los huérfanos** (*orphan rule*): solo puedes escribir `impl Trait for Tipo` si el trait **o** el tipo son de tu propio crate (el *crate* es la unidad de compilación; el [capítulo 3](https://aaramirez.github.io/rust/03-herramientas.html) la explica). No puedes, por ejemplo, implementar `Display` (de la biblioteca estándar) para `Vec<u8>` (también de la estándar). La regla evita que dos bibliotecas distintas escriban implementaciones que choquen y que el programa final no sepa cuál usar.

## Genéricos y límites de trait

Gonzalo necesita saber cuál fue la petición más lenta, pero también cuál fue el estado HTTP (*HyperText Transfer Protocol*, el protocolo de la web) mayor, o la hora más tardía. Es la misma lógica («recorrer y quedarse con el mayor») para tipos distintos. Escribirla tres veces sería un desperdicio.

> **Imagínalo así.** Una **plantilla de formulario** con un espacio marcado «tipo de dato»: el diseño es el mismo, solo se rellena según quien lo use. Los **genéricos** (*generics*) son eso: una función o un tipo escritos una sola vez con un nombre provisional, `T`, que se reemplaza por un tipo concreto en cada uso.

```
fn mayor<T: PartialOrd + Copy>(valores: &[T]) -> Option<T> {
    let mut iter = valores.iter().copied();
    let mut mejor = iter.next()?;
    for v in iter {
        if v > mejor {
            mejor = v;
        }
    }
    Some(mejor)
}
```

`PartialOrd` (*partial order*, orden parcial) es el trait de los valores que se pueden **comparar** con `<` y `>`, y `Copy` el de los que se copian sin más, como un entero. `<T>` declara el nombre provisional. Lo que sigue a los dos puntos, `PartialOrd + Copy`, es un **límite de trait** (*trait bound*): dice qué debe saber hacer cualquier `T` que se use aquí. Sin límite, el compilador no deja ni comparar: dentro de `mayor` no sabe nada de `T`, así que `v > mejor` es un error. Si le quitas `PartialOrd` en la práctica de este capítulo, lo dice así:

```
error[E0369]: binary operation `>` cannot be applied to type `T`
 --> h.rs:5:14
  |
5 |         if v > mejor {
  |            - ^ ----- T
  |            |
  |            T
  |
help: consider further restricting type parameter `T` with trait `PartialOrd`
```

Es la misma idea del capítulo 1: el error aparece al compilar, no cuando la función ya está en producción, y el mensaje trae la corrección. Con los límites puestos, `mayor(&[41, 87, 23])` da `Some(87)`, `mayor(&[0.5, 2.25])` da `Some(2.25)` y `mayor::<u32>(&[])` da `None`: la misma función, tres tipos, y el compilador comprobó cada uno.

Cuando los límites crecen, se pueden escribir aparte con `where`, que queda más legible:

```
fn mostrar<T>(cosa: &T)
where
    T: Describir,
{ /* … */ }
```

Y para el caso más simple hay una abreviatura: `fn mostrar(cosa: &impl Describir)` significa lo mismo que `fn mostrar<T: Describir>(cosa: &T)`. Los genéricos también valen para tipos: `Option<T>` y `Vec<T>`, que ya usas, son tipos genéricos. Cómo la inferencia de tipos de Rust descubre el `T` sin que lo escribas, y los demás sabores de polimorfismo, están en [Lenguajes de programación, capítulo 10](https://aaramirez.github.io/lenguajes-de-programacion/10-polimorfismo-e-inferencia.html).

## Despacho estático (monomorfización) y dinámico (`dyn Trait`)

Aquí está lo que hace especial a Rust: cómo se ejecuta `mayor` para tres tipos distintos sin pagar nada extra. Hay dos maneras de llamar a un método de un trait.

> **Imagínalo así.** Imagina una imprenta que recibe pedidos de un formulario. Una forma: **imprimir una copia especial para cada cliente**, ya con sus campos rellenos; cada cliente recibe su hoja, sin preguntas. Otra: **imprimir una sola hoja general** y, cada vez que alguien la usa, preguntarle en la ventanilla «¿usted qué tipo es?» para saber qué casilla corresponde. La primera es más rápida de usar y gasta más papel. La segunda gasta menos papel y cada uso cuesta una pregunta. Rust ofrece las dos.

**Despacho estático** (*static dispatch*): con un genérico, el compilador escribe **una copia de la función para cada tipo con que se usa**. Ese proceso se llama **monomorfización** (*monomorphization*, «hacerla de una sola forma»). Lo comprobamos con el compilador: si llamas a `mayor` con `u32`, con `f64` y con `char`, el ensamblador (*assembly*, el código de máquina escrito en texto legible) contiene tres funciones, `mayor::<u32>`, `mayor::<f64>` y `mayor::<char>`, cada una optimizada para su tipo y con la llamada directa a la comparación que corresponde. Eso significa que un genérico en Rust **no cuesta nada en ejecución** frente a escribir cada versión a mano; lo que cuesta es compilar más y un ejecutable algo más grande.

**Despacho dinámico** (*dynamic dispatch*): con `&dyn Describir` (en inglés *trait object*, «objeto de trait»), la función existe **una sola vez**. El valor se pasa como **dos punteros** (un «puntero gordo»): uno al dato y otro a una **tabla virtual** o *vtable* (*virtual table*), una tabla del tipo concreto con la dirección de cada método del trait, el tamaño y la forma de liberarlo. Al llamar a `describir`, el programa mira la tabla y salta al método correcto. Es lo que hacen las interfaces de Java y los métodos virtuales de C++.

```
fn mostrar_estatico<T: Describir>(cosa: &T) {
    println!("  estático: {}", cosa.describir());
}

fn mostrar_dinamico(cosa: &dyn Describir) {
    println!("  dinámico: {}", cosa.describir());
}

let cosas: Vec<Box<dyn Describir + '_>> = vec![Box::new(Nivel::Aviso), Box::new(lineas[3].clone())];
```

La última línea es lo que **solo** permite el despacho dinámico: una lista que mezcla tipos distintos (un `Nivel` y una `Linea`), cada uno dentro de un `Box` (el puntero a montículo del [capítulo 5](https://aaramirez.github.io/rust/05-prestamos-y-lifetimes.html)). Con genéricos, `Vec<T>` guarda un solo tipo `T`.

*Diagrama: **Estático frente a dinámico.** A la izquierda, con genéricos, el compilador escribe una copia de la función por cada tipo y cada llamada va directa. A la derecha, con `dyn`, hay una sola función y el valor viaja como dos punteros: uno al dato y otro a la vtable, que lista los métodos del tipo concreto. Abajo, cuándo conviene cada uno.* ([ver el diagrama](https://aaramirez.github.io/rust/07-traits-y-genericos.html#07-diagrama-2))

¿Cuál usar? Genéricos por omisión: son más rápidos y el compilador puede incrustar (*inline*) las llamadas. `dyn` cuando necesitas **tipos distintos en la misma colección**, o cuando quieres reducir el tamaño del código (cada copia monomorfizada ocupa espacio). No todos los traits admiten `dyn`: `Clone`, por ejemplo, no, porque exige `Self: Sized`; el compilador lo dice con claridad (código `E0038`):

```
error[E0038]: the trait `Clone` is not dyn compatible
 --> f.rs:6:24
  |
6 |     let x: Vec<Box<dyn Clone>> = Vec::new();
  |                        ^^^^^ `Clone` is not dyn compatible
  |
  = note: the trait is not dyn compatible because it requires `Self: Sized`
```

El nombre del concepto fue «seguridad de objeto» (*object safety*); desde hace poco, la documentación y los mensajes dicen «compatible con `dyn`» (*dyn compatible*). Si encuentras ambos nombres, es lo mismo.

> **Laboratorio interactivo: Monomorfización: una función genérica y las copias que genera el compilador para cada tipo**
>
> Marca con qué tipos llamas a `mayor<T>` y elige el despacho (estático o `dyn`). Mira cuántas copias de la función aparecen en el programa compilado, cuál es la llamada de cada una y qué cambia con `dyn`: una sola copia y una tabla. Es una simulación del reparto; los nombres de las copias son los que muestra el ensamblador real (`example::mayor::<u32>`, `<f64>` y `<char>`).
>
> Se usa en la página: https://aaramirez.github.io/rust/07-traits-y-genericos.html#07-lab-1

### Práctica (en la terminal): Un trait, un genérico y un `dyn` sobre el registro

Necesitas Rust 1.85 o más nuevo y el proyecto `analizador-rs` (si no lo tienes, [analizador-rs.zip](https://aaramirez.github.io/rust/analizador-rs.zip); el [capítulo 3](https://aaramirez.github.io/rust/03-herramientas.html) explica cómo instalar Rust). Desde la raíz del proyecto:

```
cargo run --example cap07_traits
```

1. Corre el ejemplo y compara las líneas «estático» y «dinámico»: dan lo mismo.
2. Abre `examples/cap07_traits.rs`, borra `+ Copy` del límite de `mayor` y corre `cargo build --example cap07_traits`. Lee el error completo: ¿qué te sugiere el compilador?
3. Deshaz el cambio. Ahora borra `PartialOrd + ` y vuelve a compilar. Compara los dos mensajes.

**Qué observar:** sin `Copy`, el compilador se queja de `.copied()` (el error `E0277`, «the trait bound `T: Copy` is not satisfied»); sin `PartialOrd`, se queja de la comparación (`E0369`, «binary operation `>` cannot be applied to type `T`»). Los dos errores ocurren **dentro** de `mayor`, no donde la llamas: el compilador comprueba la función genérica una vez, contra sus límites, y no espera a ver con qué tipos se usa. Los nombres exactos y las líneas pueden variar un poco con la versión del compilador.

### Práctica (en el navegador): Mira las copias de un genérico en Compiler Explorer

Abre [godbolt.org](https://godbolt.org/), pon el lenguaje en **Rust** y pega este código en el panel izquierdo. Las funciones son `pub` porque la página compila una biblioteca y descarta lo que nadie usa.

```
fn mayor<T: PartialOrd + Copy>(valores: &[T]) -> Option<T> {
    let mut iter = valores.iter().copied();
    let mut mejor = iter.next()?;
    for v in iter {
        if v > mejor {
            mejor = v;
        }
    }
    Some(mejor)
}

pub fn de_enteros(v: &[u32]) -> Option<u32> {
    mayor(v)
}

pub fn de_decimales(v: &[f64]) -> Option<f64> {
    mayor(v)
}

pub fn de_letras(v: &[char]) -> Option<char> {
    mayor(v)
}
```

1. Mira el panel derecho, el ensamblador. Busca las etiquetas que terminan en `:`.
2. En el cuadro de opciones del compilador escribe `-C opt-level=3` y observa qué pasa con `mayor`.

**Qué observar:** sin opciones aparecen tres bloques con nombres `example::mayor::<u32>`, `example::mayor::<f64>` y `example::mayor::<char>`: una copia por tipo, la monomorfización a la vista (con un compilador distinto el formato del nombre puede variar, pero siguen siendo tres). Con `-C opt-level=3` esas etiquetas desaparecen: el compilador **incrustó** `mayor` dentro de cada función pública y ya no queda una copia aparte. Es el motivo por el que el despacho estático es tan rápido: la llamada ni siquiera existe.

## Traits de la biblioteca estándar: `Display`, `Debug`, `From`, `Iterator`

Buena parte del lenguaje está escrita con traits de la biblioteca estándar. Cuando un valor se imprime con `{}`, se compara con `==` o se recorre con `for`, hay un trait detrás.

- **`Display`** (*Display*, mostrar): cómo se ve el tipo ante un usuario. Habilita `println!("{}", x)` y, de regalo, `x.to_string()`. El analizador lo implementa para `Nivel`, `ErrorDeLinea` y `Resumen`; la salida del resumen que ves al correr `analizar` viene de ahí.
- **`Debug`** (*Debug*, depurar): cómo se ve ante un programador, con `{:?}` y `{:#?}` (este último, en varias líneas). Lo usan también `assert_eq!` y los mensajes de pánico.
- **`From<T>`** (*From*, «a partir de»): construir un tipo desde otro. Quien implementa `From<T>` para `U` obtiene `T::into()` gratis, y es lo que usa el operador `?` para convertir errores (el próximo capítulo).
- **`Iterator`** (*Iterator*, iterador): una secuencia de valores que se pide de uno en uno. Se verá en la última sección.

Estos dos son del analizador en `cap07_traits`: la **familia** de un estado HTTP (el capítulo 6 ya modeló los estados), con `From<u16>` y `Display` escritos a mano:

```
impl From<u16> for Clase {
    fn from(estado: u16) -> Clase {
        match estado {
            200..=299 => Clase::Exito,
            300..=399 => Clase::Redireccion,
            400..=499 => Clase::ErrorCliente,
            500..=599 => Clase::ErrorServidor,
            _ => Clase::Otra,
        }
    }
}

impl fmt::Display for Clase { /* "2xx", "3xx", "4xx", "5xx" u "otra" */ }
```

Con eso, `Clase::from(503)` y `503.into()` valen lo mismo, y `clase.to_string()` da `"5xx"`. Un `println!("{}", x)` sobre un tipo que no implementa `Display` no compila, y el mensaje dice, en efecto, «`Peticion` doesn't implement `std::fmt::Display`», con la sugerencia de probar `{:?}`.

*Diagrama: **Cinco traits de la biblioteca estándar.** Cada fila dice qué promete el trait, qué sintaxis o método habilita y dónde aparece en el analizador. `Display` y `Debug` muestran; `From` convierte (y alimenta el operador `?`); `Iterator` produce secuencias; `Clone`, `PartialEq` y `Default` copian, comparan y dan un valor inicial.* ([ver el diagrama](https://aaramirez.github.io/rust/07-traits-y-genericos.html#07-diagrama-3))

Cómo se compara con otros lenguajes: `Display` es el `__str__` de Python y el `toString()` de Java; `Debug` es más parecido a `__repr__`; y `From` no tiene equivalente directo en ellos: es una conversión **explícita, tipada y comprobada**, lo contrario de las conversiones implícitas de JavaScript.

## `derive`: implementaciones generadas

La mayoría de los traits de la lista anterior tienen una implementación obvia: comparar un `Nivel` con otro es comparar sus variantes, copiar una `Linea` es copiar cada campo. Escribirlas a mano sería ruido. Para eso existe `derive`:

```
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
enum Clase {
    Exito,
    Redireccion,
    ErrorCliente,
    ErrorServidor,
    Otra,
}
```

La línea `#[derive(...)]` le pide al compilador que **escriba por ti** la implementación de cada trait nombrado. Los que se pueden derivar en la biblioteca estándar son `Debug`, `Clone`, `Copy`, `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash` y `Default`. Con `Debug`, `println!("{clases:?}")` imprime `[Exito, Exito, ErrorCliente, ErrorServidor]`. Con `PartialEq`, `c == Clase::ErrorServidor` compila. Y `Resumen` del analizador usa `Default` para empezar con todos los contadores en cero: `Resumen::default()`.

`derive` solo funciona si **todos los campos** ya cumplen ese trait (un `struct` con un campo que no es `Clone` no puede derivar `Clone`), y escribe la implementación más obvia. Si necesitas otra (por ejemplo, comparar solo por un campo), escribes el `impl` a mano. Por dentro, `derive` es una **macro procedural** (el [capítulo 11](https://aaramirez.github.io/rust/11-unsafe-y-ffi.html) explica qué es una macro); no hace falta saberlo para usarla.

## Closures y sus tres traits: `Fn`, `FnMut` y `FnOnce`

Los iteradores de la última sección se programan con pequeñas funciones que se pasan como argumento: «filtra con esto», «transforma con aquello». Eso se escribe con closures.

> **Imagínalo así.** Una **nota de receta que además lleva anotados algunos ingredientes de tu cocina**: «échale la cantidad de sal que dejé en el frasco azul». La nota por sí sola no dice cuánta sal; la receta lleva, escondida, una referencia a *tu* frasco. Un closure es una función con esa mochila: **recuerda las variables del lugar donde se escribió**.

Un **closure** (*closure*, función anónima que captura su entorno) se escribe con barras verticales para los parámetros:

```
let umbral = 1000;
let es_lenta = |ms: u32| ms > umbral;
let lentas = peticiones.iter().filter(|(_, ms)| es_lenta(*ms)).count();
```

`es_lenta` usa `umbral` sin recibirlo como parámetro: lo **captura** del lugar donde nació. Una función normal (`fn`) no puede hacerlo. En JavaScript es la misma idea de una función flecha que lee variables de afuera; en Python, una `lambda` o una función anidada; las diferencias de fondo entre lenguajes están en [Lenguajes de programación, capítulo 5](https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html).

Lo propio de Rust es que el compilador **comprueba qué hace el closure con lo que captura**, y según eso le asigna uno de tres traits:

- **`Fn`**: solo **lee** lo capturado (`|ms| ms > umbral`). Se puede llamar muchas veces, incluso desde varios lugares a la vez.
- **`FnMut`**: **modifica** lo capturado (`|…| { visitadas += 1; … }`). Se puede llamar muchas veces, pero de una en una, y la variable donde se guarda tiene que ser `mut`.
- **`FnOnce`**: **consume** lo capturado, lo mueve afuera (`move || { let dueno = ruta; … }`). Solo se puede llamar **una vez**, porque después de la primera el valor ya no está.

*Diagrama: **Los tres traits de los closures, uno dentro del otro.** Cada closure tiene el trait más estricto que su cuerpo permite. Todo `Fn` también sirve donde se pida `FnMut`, y todo `FnMut` donde se pida `FnOnce`. Por eso una función que acepta `FnOnce` acepta cualquier closure, y una que pide `Fn` exige uno que solo lea.* ([ver el diagrama](https://aaramirez.github.io/rust/07-traits-y-genericos.html#07-diagrama-4))

Son los tres modos de los capítulos [4](https://aaramirez.github.io/rust/04-ownership.html) y [5](https://aaramirez.github.io/rust/05-prestamos-y-lifetimes.html) aplicados a lo que captura una función: leer (`&`), modificar (`&mut`) o mover. Y, igual que allá, el compilador las hace cumplir. Si llamas dos veces a un closure `FnOnce`, el mensaje usa las palabras del ownership: **«use of moved value»**:

```
error[E0382]: use of moved value: `consumir`
 --> c.rs:8:5
  |
7 |     consumir();
  |     ---------- `consumir` moved due to this call
8 |     consumir();
  |     ^^^^^^^^ value used here after move
  |
note: closure cannot be invoked more than once because it moves the variable `ruta` out of its environment
note: this value implements `FnOnce`, which causes it to be moved when called
```

Y si un closure modifica una variable pero lo guardas en un `let` sin `mut`, el error es el `E0596` que ya conoces: «cannot borrow `contar` as mutable, as it is not declared as mutable». El compilador te dice, además, qué cambiar.

**`move`** merece un párrafo. Escribir `move || …` le dice al closure que **tome posesión** de lo que captura en lugar de prestarlo. No cambia el trait que le toca: un `move` que solo lee sigue siendo `Fn`. Importa sobre todo cuando el closure tiene que **vivir más que el lugar donde nació**, como cuando se lo entrega a otro hilo; el capítulo [9, Concurrencia sin miedo](https://aaramirez.github.io/rust/09-concurrencia.html), lo usa con `thread::spawn`.

Para recibir o devolver closures se usan los mismos traits como límites. Una lista de filtros del analizador, de las que Gonzalo quiere elegir «solo los errores», «solo las lentas», guarda cada uno en un `Box<dyn Fn>`:

```
type Filtro = Box<dyn Fn(&Linea<'_>) -> bool>;

let corte = 1000;
let filtros: Vec<(&str, Filtro)> = vec![
    ("errores", Box::new(|l| l.nivel == Nivel::Error)),
    ("lentas", Box::new(move |l| matches!(l.evento, Evento::Peticion { ms, .. } if ms > corte))),
    ("de pedidos", Box::new(|l| l.servicio == "pedidos")),
];
for (nombre, filtro) in &filtros {
    let n = lineas.iter().filter(|l| filtro(l)).count();
    println!("  {nombre}: {n}");
}
```

Con la muestra salen `errores: 2`, `lentas: 2` y `de pedidos: 12`. Cada closure es un tipo distinto e invisible, y por eso para ponerlos juntos en un `Vec` hace falta el despacho dinámico de la sección anterior: `dyn Fn` es un `dyn Trait` más.

## Iteradores: `map`, `filter` y `collect`, sin costo extra

> **Imagínalo así.** Una **línea de ensamblaje** en una fábrica. Las piezas llegan por una cinta; el primer puesto separa las defectuosas, el segundo marca las buenas, el tercero las cuenta. Dos propiedades importan. Primera: **la cinta solo avanza cuando el último puesto pide la siguiente pieza**; si nadie pide, no se mueve nada. Segunda: **ninguna pieza espera en una bodega entre puesto y puesto**; cada una pasa por todos los puestos antes de que entre la siguiente.

Un **iterador** (*iterator*) es cualquier cosa que sabe entregar una secuencia de valores de uno en uno. La promesa del trait `Iterator` es mínima, un solo método: `next()`, que devuelve `Some(valor)` mientras haya y `None` cuando se acabó. Todo lo demás (`map`, `filter`, `sum`…) son métodos con cuerpo por omisión que se construyen sobre `next()`.

Un bucle `for` es solo azúcar sobre eso. Cada vuelta pide un valor con `next()`; cuando llega `None`, el bucle termina:

*Diagrama: **Un `for` sobre un iterador.** El bucle llama a `next()` y recibe `Some(41)`; vuelve a llamar y recibe `Some(87)`, luego `Some(23)`, y así hasta que `next()` devuelve `None`: entonces el bucle termina. Abajo, lo que el compilador entiende por un `for`: un `loop` con un `match` sobre `next()`.* ([ver el diagrama](https://aaramirez.github.io/rust/07-traits-y-genericos.html#07-diagrama-5))

Los **adaptadores** (*adapters*) son métodos que reciben un iterador y devuelven otro iterador: `map` transforma cada valor, `filter` deja pasar solo los que cumplen, `filter_map` hace las dos cosas y descarta los `None`, `enumerate` agrega el número de orden, `zip` junta dos secuencias, `take` toma los primeros. Los **consumidores** (*consumers*) son los que tiran de la cadena y producen un resultado: `collect` arma una colección, `sum` suma, `count` cuenta, `max` y `min` buscan, `find` busca el primero, `fold` acumula con la regla que tú digas.

Esta es la pregunta de Gonzalo, «¿cuántas peticiones fallaron y cuánto tardaron?», sobre la muestra (`cap07_iteradores`):

```
let lineas: Vec<Linea<'_>> = texto.lines().filter_map(|l| leer_linea(l).ok()).collect();

let peticiones: Vec<(u16, u32)> = lineas
    .iter()
    .filter_map(|l| match l.evento {
        Evento::Peticion { estado, ms, .. } => Some((estado, ms)),
        Evento::Mensaje(_) => None,
    })
    .collect();

let fallidas: Vec<u32> = peticiones
    .iter()
    .filter(|(estado, _)| *estado >= 500)
    .map(|(_, ms)| *ms)
    .collect();
```

Y lo que imprime: 12 líneas leídas, 10 peticiones y `duración de las 5xx: [2003, 2001]`. Cada paso es una frase («lee y descarta las ilegibles», «solo las peticiones», «solo las 5xx», «solo la duración») y juntas son una consulta. Observa dos cosas del código: `filter_map(|l| leer_linea(l).ok())` convierte cada `Result` en una `Option` con `.ok()` y descarta lo ilegible (el capítulo siguiente muestra mejores formas de manejar esas líneas), y `collect` necesita que se le diga **qué colección** armar. Sin esa pista, el compilador no adivina:

```
error[E0283]: type annotations needed
 --> j.rs:6:9
  |
6 |     let lista = v.iter().map(|x| x + 1).collect();
  |         ^^^^^                           ------- type must be known at this point
  |
  = note: the type must implement `FromIterator<i32>`
help: consider giving `lista` an explicit type
  |
6 |     let lista: Vec<_> = v.iter().map(|x| x + 1).collect();
```

Se arregla con `let lista: Vec<_> = …` o con `collect::<Vec<_>>()`, la forma que Rust llama *turbofish* (por el aspecto de `::<>`). `collect` sabe armar más que listas: un `HashMap`, un `String` y hasta un `Result<Vec<_>, _>`, que se detiene en el primer error: justo lo que usa el capítulo 8.

*Diagrama: **La tubería sobre la muestra del registro.** Seis etapas de izquierda a derecha, con lo que fluye entre ellas: 12 líneas de texto, 12 `Linea`, 10 peticiones, 2 con estado 5xx (los dos 503) y sus duraciones, 2003 y 2001. Los adaptadores no hacen nada solos; el consumidor, a la derecha, es el que pide el siguiente elemento.* ([ver el diagrama](https://aaramirez.github.io/rust/07-traits-y-genericos.html#07-diagrama-6))

Las dos propiedades de la línea de ensamblaje son reales. **Pereza** (*laziness*): crear `texto.lines().filter(…).map(…)` no ejecuta nada; los adaptadores solo describen la cadena y el trabajo empieza cuando un consumidor llama a `next()`. En `cap07_iteradores` se ve con `find`: busca la primera petición con estado 5xx y se detiene en cuanto la encuentra; mira **4 de las 10**, no las diez. **Sin listas intermedias**: cada elemento atraviesa toda la cadena antes de que se pida el siguiente. Si lo haces en JavaScript con `arr.filter(...).map(...)`, cada paso crea un arreglo nuevo con todos los resultados; en Python, una expresión generadora es perezosa, como la de Rust. La de Rust, además, se compila a un bucle.

Y de ahí sale la promesa de este capítulo, la **abstracción de costo cero** (*zero-cost abstraction*), con las palabras de Bjarne Stroustrup, el creador de C++, que el libro oficial de Rust cita: lo que no usas no lo pagas, y lo que usas no podrías escribirlo mejor a mano. El libro de Rust midió un bucle `for` frente a la versión con iteradores sobre un libro entero, y la diferencia fue del 2 %, a favor de los iteradores (unos 19,2 ms frente a 19,6 ms); concluye que se compilan a «aproximadamente el mismo código». No es magia: es que los genéricos se monomorfizan (la sección tercera) y los closures se incrustan. En `--release`, escribir en alto nivel cuesta como escribir en bajo nivel. Lo mismo vale para los registros de Gonzalo: el archivo completo de la noche (180.096 líneas) se analiza en unos 0,05 segundos (lectura incluida) con la versión *release* de `analizar`, la que usa la biblioteca con bucles; la sintaxis que prefieras no cambia ese costo.

Hay una última parte del trato. Tres métodos distintos producen un iterador desde una colección: `iter()` (presta cada elemento, `&T`), `iter_mut()` (presta para modificar, `&mut T`) y `into_iter()` (consume la colección y entrega cada elemento, `T`). Son los tres modos del ownership aplicados a recorrer, y el compilador exige los mismos permisos que en el capítulo 5. Y también puedes hacer tus propios iteradores: basta implementar `next`.

```
struct Cuenta { actual: u32, tope: u32 }

impl Iterator for Cuenta {
    type Item = u32;
    fn next(&mut self) -> Option<u32> {
        if self.actual < self.tope { self.actual += 1; Some(self.actual) } else { None }
    }
}
```

Con eso, `Cuenta { actual: 0, tope: 5 }` obtiene gratis `map`, `filter`, `zip`, `sum` y todo el resto: el trait `Iterator` trae decenas de métodos con cuerpo, y ninguno tiene que escribirse otra vez.

> **Laboratorio interactivo: Tubería de iteradores: encadena adaptadores sobre el registro y mira cada resultado intermedio**
>
> Las doce líneas de la muestra pasan por una tubería que armas tú: elige el filtro por estado, mueve el umbral de duración, elige el `map` y el consumidor. Mira en cada etapa qué elementos pasan, cuáles se descartan y cuántos **llegó a examinar** la tubería: con `find` o `take` se detiene antes de leer todo. Los resultados son los de la muestra real; el cálculo lo simula JavaScript.
>
> Se usa en la página: https://aaramirez.github.io/rust/07-traits-y-genericos.html#07-lab-2

### Práctica (en la terminal): Cambia la tubería y mira el resultado

Desde la raíz del proyecto `analizador-rs`:

```
cargo run --example cap07_iteradores
```

1. Corre el ejemplo y anota las ocho líneas de salida.
2. Abre `examples/cap07_iteradores.rs` y cambia `let umbral = 1000;` por `let umbral = 50;`. Corre otra vez y mira la línea «peticiones de más de … ms».
3. Cambia `*estado >= 500` por `*estado >= 400` en el filtro de `fallidas` y mira la línea «duración de las 5xx».
4. Antes de `Ok(())`, agrega esta línea, sin `let`, y corre otra vez: `peticiones.iter().map(|(_, ms)| { println!("map {ms}"); ms });`

**Qué observar:** con umbral 50 salen 4 peticiones (87, 2003, 95 y 2001 ms) en lugar de 2. Con `>= 400` entra el 403 de 12 ms: la lista tiene tres duraciones, `[2003, 12, 2001]` (el nombre «5xx» de la línea ya no es exacto: es el filtro, no el texto, el que manda). Con la línea del paso 4, el compilador avisa «unused `Map` that must be used» y agrega la nota «iterators are lazy and do nothing unless consumed»; y no se imprime ningún «map …»: los iteradores son perezosos, y sin consumidor la cadena no hace nada.

> **Un caso real.** **El iterador que se volvió paralelo con una letra.** Rayon, una de las bibliotecas de paralelismo de datos más usadas de Rust, permite convertir `texto.lines().map(...).sum()` en `texto.par_lines().map(...).sum()` cambiando una sola palabra: reparte el trabajo entre los núcleos. Es posible porque `map`, `filter` y `sum` son métodos de traits, y Rayon escribe sus propios traits con los mismos nombres. Es lo que hace el capítulo [9, Concurrencia sin miedo](https://aaramirez.github.io/rust/09-concurrencia.html), con el registro completo de la noche del incidente.

## Lo que te llevas

**Abstracciones de costo cero: escribir en alto nivel y pagar como en bajo nivel.** El problema de Gonzalo era preguntar cosas al registro sin un bucle por pregunta ni un costo escondido. Un **trait** describe lo que un tipo sabe hacer, sin herencia: cada tipo escribe su `impl`, y la regla de los huérfanos evita choques. Los **genéricos** con límites de trait (`T: PartialOrd + Copy`) escriben una función una vez, y el compilador la **monomorfiza**: una copia por tipo, sin costo en ejecución (con `dyn`, una sola copia y una tabla virtual, para mezclar tipos). Los traits de la biblioteca estándar (`Display`, `Debug`, `From`, `Iterator`) sostienen la sintaxis del lenguaje, y `derive` los escribe por ti. Los **closures** capturan su entorno, y el compilador les asigna `Fn`, `FnMut` o `FnOnce` según lo que hagan con él. Los **iteradores** encadenan `map`, `filter` y `collect` de forma perezosa y sin listas intermedias, y en *release* cuestan lo mismo que el bucle a mano. Queda una pregunta que `filter_map(… .ok())` dejó escondida: qué hacer con las líneas que no se pueden leer. Eso es el capítulo [08 Errores con `Result` y el operador `?`](https://aaramirez.github.io/rust/08-errores.html). Lo que este capítulo usa de capítulos anteriores: `Option` y `match` del [capítulo 6](https://aaramirez.github.io/rust/06-structs-y-enums.html), y los préstamos del [capítulo 5](https://aaramirez.github.io/rust/05-prestamos-y-lifetimes.html).

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre un trait de Rust y una interfaz de Go?**
  Respuesta: En Go un tipo cumple una interfaz automáticamente si tiene los métodos; en Rust hay que declararlo con `impl Trait for Tipo`, lo que deja el contrato a la vista y permite implementar un trait solo si el trait o el tipo son del propio crate (regla de los huérfanos).
- **¿Qué es la monomorfización y qué cuesta?**
  Respuesta: Es que el compilador escribe una copia de una función genérica para cada tipo concreto con que se usa. En ejecución no cuesta nada (la llamada es directa y puede incrustarse); en compilación y en tamaño del ejecutable, sí.
- **¿Cuándo conviene `dyn Trait` en vez de un genérico?**
  Respuesta: Cuando necesitas tipos distintos en la misma colección (un `Vec<Box<dyn Describir>>`) o quieres menos código generado. Cuesta un salto por la tabla virtual en cada llamada.
- **¿Por qué `Clone` no se puede usar como `dyn Clone`?**
  Respuesta: Porque exige `Self: Sized` y para construir una tabla virtual el trait tiene que poder usarse sin conocer el tamaño del tipo. El compilador lo dice con el error `E0038` («is not dyn compatible»).
- **¿Cuál es la diferencia entre `Fn`, `FnMut` y `FnOnce`?**
  Respuesta: `Fn` solo lee lo que captura y se llama muchas veces; `FnMut` lo modifica y se llama muchas veces, de una en una; `FnOnce` lo consume y solo se puede llamar una vez. Todo `Fn` es `FnMut` y todo `FnMut` es `FnOnce`.
- **¿Qué hace `move` en un closure y cambia su trait?**
  Respuesta: Hace que el closure tome posesión de lo que captura en lugar de prestarlo. No cambia el trait: un closure `move` que solo lee sigue siendo `Fn`. Importa cuando el closure debe vivir más que su lugar de origen, como en un hilo.
- **¿Por qué `texto.lines().filter(…).map(…)` no hace nada si no hay un consumidor?**
  Respuesta: Porque los adaptadores son perezosos: solo describen la cadena. El trabajo empieza cuando un consumidor (`collect`, `sum`, `count`, `find`…) llama a `next()`.
- **¿Por qué `collect()` a veces pide una anotación de tipo?**
  Respuesta: Porque puede armar muchas colecciones (`Vec`, `HashMap`, `String`, `Result<Vec<_>, _>`…) y el compilador no adivina cuál quieres. Se resuelve con `let x: Vec<_> = …` o con `collect::<Vec<_>>()`.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es `impl Trait` en la posición del tipo de retorno y en qué se diferencia de `Box<dyn Trait>`?
   Pista: busca «return position impl Trait» en el libro de Rust y mira qué compila el compilador en cada caso.
2. ¿Qué es un tipo asociado (`type Item = u32;` dentro de `impl Iterator`) y en qué se diferencia de un parámetro genérico del trait?
   Pista: lee la sección «Associated Types» del libro, en el capítulo de traits avanzados.
3. ¿Qué es una **implementación general** (*blanket impl*, como `impl<T: Display> ToString for T`) y qué excepciones tiene la regla de los huérfanos (los tipos «fundamentales» como `&T` y `Box<T>`, o un tipo local como parámetro del trait)?
   Pista: busca «blanket implementations» en el libro y «orphan rules» en la referencia de Rust.
4. ¿Qué otros adaptadores tiene `Iterator` además de `map` y `filter`, y cuándo usarías `flat_map`, `scan` o `step_by`?
   Pista: abre la página `std::iter::Iterator` y lee la lista de métodos.
5. ¿Qué genera el compilador por dentro para un closure que captura variables, y cómo cambia esa estructura si captura por referencia o con `move`?
   Pista: busca «closure types» en la referencia y mira el MIR de un closure en el Rust Playground (desde el menú del botón *Run*).
6. ¿Qué es `PhantomData` y para qué sirve en un tipo genérico?
   Pista: léelo en la documentación de `std::marker`.

## Para saber más

### Para saber más

- [El libro de Rust: tipos genéricos, traits y lifetimes](https://doc.rust-lang.org/book/ch10-00-generics.html) · la referencia oficial de genéricos y traits, en inglés
- [El libro de Rust: closures](https://doc.rust-lang.org/book/ch13-01-closures.html) · capturas y los tres traits, en inglés
- [El libro de Rust: iteradores](https://doc.rust-lang.org/book/ch13-02-iterators.html) · adaptadores, consumidores y pereza, en inglés
- [El libro de Rust: bucles frente a iteradores](https://doc.rust-lang.org/book/ch13-04-performance.html) · la medición de costo cero que se cita arriba, en inglés
- [El libro de Rust: objetos de trait](https://doc.rust-lang.org/book/ch18-02-trait-objects.html) · dyn Trait y la tabla virtual, en inglés
- [La referencia de Iterator](https://doc.rust-lang.org/std/iter/trait.Iterator.html) · todos los métodos, con ejemplos, en inglés

---

# Errores con `Result` y el operador `?`

*El registro de la noche del incidente tiene líneas rotas: una duración que no es un número, una línea en blanco, un nivel que nadie conoce. Gonzalo Zambrano no quiere que el analizador se caiga con la primera, ni tampoco que las ignore en silencio: quiere saber cuáles son, en qué línea están y qué les pasa. Rust no tiene excepciones; trata un fallo como un valor más, el `Result`, que el compilador obliga a mirar. Este capítulo explica cuándo un error se devuelve y cuándo detiene el programa, cómo el operador `?` lo hace subir sin ruido, cómo se define uno propio, cómo se convierte de un tipo a otro en la frontera entre módulos y cuándo está bien un `unwrap`.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/rust/08-errores.html.

## Recuperable o irrecuperable: `Result` frente a `panic!`

El analizador de Gonzalo ya sabe leer una línea. Pero el archivo `registros/danado.log` (la muestra con cuatro líneas dañadas: un estado HTTP (*HyperText Transfer Protocol*, el protocolo de la web) escrito con una letra, una línea vacía, un nivel inventado y una línea cortada) le plantea una pregunta que el capítulo 6 solo dejó planteada: ¿qué debe pasar cuando una línea no se puede leer? Hay dos respuestas muy distintas, y Rust las separa desde el diseño del lenguaje.

> **Imagínalo así.** Una **cocina** donde se acaba la sal a mitad de una receta. Si el cocinero puede resolverlo, avisa «se acabó la sal» y quien dirige decide: usar otra, mandar a comprar o cambiar el menú. Eso es un error **recuperable**. Pero si se incendia la freidora, nadie decide nada: se corta el gas y se evacua. Eso es un error **irrecuperable**. Los lenguajes con excepciones usan el mismo mecanismo para las dos cosas; Rust usa **dos mecanismos distintos**, y el programador elige.

Un **error recuperable** es uno que quien llama puede manejar: el archivo no existe, la red se cayó, una línea está dañada. Para esos, Rust devuelve un `Result<T, E>`: una **enumeración** (*enum*, el tipo con variantes del capítulo 6) de dos caras, `Ok(T)` con el valor si todo salió bien y `Err(E)` con el error si no. No es una excepción que vuela por encima del código: es un valor que la función devuelve, como cualquier otro, y que **hay que abrir para llegar al contenido**. Si ignoras uno, el compilador avisa:

```
warning: unused `Result` that must be used
 --> n.rs:3:5
  |
3 |     fs::read_to_string("registros/muestra.log");
  |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  |
  = note: this `Result` may be an `Err` variant, which should be handled
```

Un **error irrecuperable** es un error del programador o un estado que nunca debió existir: pedir el elemento 11 de una lista de 3, abrir un `None` que se creía lleno. Para esos está `panic!`, el **pánico** (*panic*): el programa imprime un mensaje con el lugar del fallo, **desenrolla la pila** (*unwinding*: va liberando cada función por la que pasó, llamando a sus destructores) y el hilo termina. En un programa de un solo hilo, termina el programa, con **código de salida** (*exit code*, el número con que un programa le dice al sistema cómo terminó: 0 es éxito) 101:

```
thread 'main' (33064) panicked at n.rs:10:74:
index out of bounds: the len is 3 but the index is 11
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

(El número entre paréntesis y la posición cambian en cada corrida.) Si defines `panic = "abort"` en el perfil de `Cargo.toml`, el programa se detiene sin desenrollar la pila: es más pequeño y más rápido, a costa de no liberar nada.

*Diagrama: **Dos clases de error.** A la izquierda, `Result<T, E>`: una caja con dos caras, `Ok` y `Err`, y quien llama decide qué hacer. A la derecha, `panic!`: se desenrolla la pila y el hilo termina con un mensaje. Abajo, la pregunta que decide: ¿puede quien llama hacer algo útil con el error?* ([ver el diagrama](https://aaramirez.github.io/rust/08-errores.html#08-diagrama-1))

Como regla: **si el error se puede esperar, es un `Result`; si es un bug, es un pánico.** Una línea dañada en un registro se puede esperar: los archivos de log se cortan a medias, los discos fallan. Por eso `leer_linea` devuelve `Result<Linea, ErrorDeLinea>` y nunca entra en pánico. En cambio, un índice fuera de rango en el código del propio analizador es un bug que hay que arreglar, no manejar, y un pánico lo deja a la vista.

Si vienes de **Python**, **Java** o **JavaScript**, hay una diferencia de fondo: allá casi todo se resuelve con excepciones (`try`/`except`, `try`/`catch`), que **no aparecen en la firma de la función** (en Java, las excepciones verificadas sí, y son lo más parecido). En Rust, el tipo de retorno dice que la función puede fallar y cómo. Y si vienes de **Go**, el parecido es grande: `Result` es la versión del compilador del `if err != nil`, con la diferencia de que no puedes olvidarte de mirarlo. La comparación de fondo entre las excepciones y este patrón está en [Ingeniería de software, capítulo 7](https://aaramirez.github.io/desarrollo-de-aplicaciones/07-manejo-de-errores.html).

Un último detalle del lenguaje: `Option<T>` (el «hay o no hay» del capítulo 6) y `Result` se llevan bien. `.ok_or("falta")` convierte un `Option` en un `Result`, y `.ok()` hace el camino inverso, descartando el error (es lo que hizo el capítulo 7 con `filter_map(|l| leer_linea(l).ok())`: ignoró en silencio las líneas ilegibles, justo lo que Gonzalo no quiere).

## El operador `?`: propagar sin escribir cada `match`

Para abrir un `Result` se usa `match`, como con cualquier enum. Así se contarían las líneas de un archivo sin ayuda:

```
fn contar_lineas(ruta: &str) -> Result<usize, std::io::Error> {
    let texto = match std::fs::read_to_string(ruta) {
        Ok(v) => v,
        Err(e) => return Err(e),
    };
    Ok(texto.lines().count())
}
```

El `match` hace lo mismo cada vez: si salió bien, sigue con el valor; si salió mal, **devuelve el error a quien llamó**. Cuando una función hace diez cosas que pueden fallar, son diez `match` iguales. El operador **`?`** resume los cuatro renglones en uno:

```
let texto = std::fs::read_to_string(ruta)?;
```

Si el resultado es `Ok(v)`, el `?` entrega `v` y la función sigue. Si es `Err(e)`, la función **termina en ese punto** y devuelve el error (después de convertirlo, como se ve más adelante). Es el `if err != nil { return err }` de Go en un solo carácter, y a diferencia de una excepción, **se ve** en el código: cada `?` marca un lugar donde la función puede salir.

*Diagrama: **El operador `?` paso a paso.** La expresión `fs::read_to_string(ruta)?` devuelve un `Result`. Si es `Ok(v)`, `v` sigue y la función continúa. Si es `Err(e)`, la función termina ahí y devuelve `Err(From::from(e))`: el error ya convertido al tipo de error de la función. A la izquierda, el `match` que el `?` ahorra escribir.* ([ver el diagrama](https://aaramirez.github.io/rust/08-errores.html#08-diagrama-2))

El `?` solo funciona dentro de una función que devuelve `Result` (o `Option`). Esto es lo primero con lo que tropieza quien empieza, en `main`:

```
error[E0277]: the `?` operator can only be used in a function that returns `Result` or `Option` (or another type that implements `FromResidual`)
 --> d.rs:4:60
  |
3 | fn main() {
  | --------- this function should return `Result` or `Option` to accept `?`
4 |     let texto = fs::read_to_string("registros/muestra.log")?;
  |                                                            ^ cannot use the `?` operator in a function that returns `()`
  |
help: consider adding return type
  |
3 ~ fn main() -> Result<(), Box<dyn std::error::Error>> {
```

El mensaje trae la corrección: que `main` devuelva un `Result`. Un `main` puede devolver `Result<(), E>`: si devuelve `Err`, el programa imprime `Error: ` seguido del error en formato `Debug` y termina con código 1, sin pánico. Es exactamente lo que un programa de línea de comandos quiere, y es la regla del proyecto: **`main` devuelve `Result` y usa `?`**. `cap08_errores -- fallar` lo muestra con la línea dañada de siempre:

```
Error: línea 5

Caused by:
    estado HTTP inválido: "5O3"
```

También puede usarse `?` con `Option`: dentro de una función que devuelve `Option`, un `None` hace que la función devuelva `None` en ese punto. La función `mayor` del capítulo 7 empezaba con `let mut mejor = iter.next()?;` para ese fin.

### Práctica (en el navegador): Un `?` mal puesto, en el Rust Playground

Abre el [Rust Playground](https://play.rust-lang.org/) (público, gratuito y sin cuenta) y pega este programa, que lee un archivo desde `main`:

```
use std::fs;

fn main() {
    let texto = fs::read_to_string("registros/muestra.log")?;
    println!("{}", texto.lines().count());
}
```

1. Pulsa **Run**. Lee el error completo.
2. Cambia la firma por `fn main() -> Result<(), Box<dyn std::error::Error>> {` y agrega `Ok(())` como última línea de `main`. Pulsa **Run** otra vez.
3. En el menú **Tools**, prueba **Clippy** (el revisor que avisa de errores comunes) y **Rustfmt** (el formateador de código) sobre el programa que compiló.

**Qué observar:** el primer intento falla con `E0277`, «the `?` operator can only be used in a function that returns `Result` or `Option`», y el compilador te sugiere el cambio. Con la firma corregida el programa compila, y como el Playground no tiene ese archivo, termina con `Error: Os { code: 2, kind: NotFound, ... }` (el texto exacto depende del sistema donde corre): `main` devolvió un `Err` y el programa salió con ese mensaje, sin pánico. Eso es lo que significa «el error subió hasta `main`».

## Errores propios y el trait `Error`

`ErrorDeLinea`, el tipo que usa `leer_linea`, es un enum con **un caso por cada cosa que puede estar mal**. Así quedó en `src/lib.rs`:

```
#[derive(Debug, Clone, PartialEq, Eq)]
pub enum ErrorDeLinea {
    Vacia,
    FaltaCampo(&'static str),
    NivelDesconocido(String),
    EstadoInvalido(String),
    DuracionInvalida(String),
}

impl fmt::Display for ErrorDeLinea {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            ErrorDeLinea::Vacia => write!(f, "línea vacía"),
            ErrorDeLinea::FaltaCampo(campo) => write!(f, "falta el campo {campo}"),
            ErrorDeLinea::NivelDesconocido(t) => write!(f, "nivel desconocido: {t:?}"),
            ErrorDeLinea::EstadoInvalido(t) => write!(f, "estado HTTP inválido: {t:?}"),
            ErrorDeLinea::DuracionInvalida(t) => write!(f, "duración inválida: {t:?}"),
        }
    }
}

impl std::error::Error for ErrorDeLinea {}
```

Hay tres piezas, y cada una responde a una pregunta. `Debug` (derivado, como en el capítulo 7) es para el programador: `EstadoInvalido("5O3")`. `Display` es para la persona que lee el mensaje: «estado HTTP inválido: "5O3"». Y el **trait `Error`** (`std::error::Error`) es la marca que dice «esto es un error»: no obliga a escribir nada (el cuerpo está vacío), pero exige que el tipo tenga `Debug` y `Display`, y a cambio ofrece un método opcional, `source()`, que devuelve **la causa** de un error, otro error más profundo. Gracias a esa cadena, un informe puede decir «no se pudo leer el registro» y, debajo, «porque el archivo no existe».

Un buen enum de errores tiene tres cualidades: cada variante es **un caso que quien llama podría querer distinguir** (reintentar un `Io`, descartar una `Vacia`), el mensaje de `Display` **no repite** lo que ya dice la causa, y los datos que lleva (`"5O3"`) son los que hacen falta para entenderlo. Con la muestra dañada, `leer_linea` da exactamente estos errores:

| Línea | Contenido | Error |
|---|---|---|
| 5 | `… ERROR pedidos POST /api/v1/pedidos 5O3 2003ms` | `EstadoInvalido("5O3")` (una letra O en vez de cero) |
| 6 | (vacía) | `Vacia` |
| 8 | `… FATAL pedidos GET /api/v1/pedidos 503 2001ms` | `NivelDesconocido("FATAL")` |
| 9 | `2026-11-27T19:40:06-05:00 INFO` | `FaltaCampo("servicio")` |

Y como un tipo de error ya implementa `std::error::Error`, cabe en cualquier lugar donde se espere «un error cualquiera»: `Box<dyn Error>` (el `dyn` del capítulo 7) guarda cualquiera, y es lo que usa `main` en el mensaje de arriba. Si olvidas el `impl Error`, el compilador lo pide: «the trait bound `E: std::error::Error` is not satisfied».

## Convertir errores con `From`

El analizador no solo lee líneas: lee un **archivo**. Y un archivo puede fallar de dos maneras distintas: el sistema operativo puede no encontrarlo (`std::io::Error`) o una línea puede estar dañada (`ErrorDeLinea`). Una función que hace las dos cosas devuelve **un solo tipo de error**, y cada fallo tiene que convertirse a él.

Esa conversión es lo que el `?` hace en silencio: cuando propaga un `Err(e)`, lo pasa por **`From::from(e)`** para dejarlo del tipo de error de la función. Basta con escribir el `impl From`. Este es del ejemplo `cap08_errores`, a mano:

```
enum ErrorManual {
    Archivo(io::Error),
}

impl From<io::Error> for ErrorManual {
    fn from(e: io::Error) -> ErrorManual {
        ErrorManual::Archivo(e)
    }
}

fn contar_lineas(ruta: &str) -> Result<usize, ErrorManual> {
    let texto = fs::read_to_string(ruta)?; // el ? convierte el error
    Ok(texto.lines().count())
}
```

Sin el `impl From`, el compilador lo pide con un mensaje que explica el mecanismo:

```
error[E0277]: `?` couldn't convert the error to `ErrorPropio`
 --> e.rs:9:41
  |
8 | fn contar(ruta: &str) -> Result<usize, ErrorPropio> {
  |                          -------------------------- expected `ErrorPropio` because of this
9 |     let texto = fs::read_to_string(ruta)?;
  |                 ------------------------^ the trait `From<std::io::Error>` is not implemented for `ErrorPropio`
  |
note: `ErrorPropio` needs to implement `From<std::io::Error>`
  = note: the question mark operation (`?`) implicitly performs a conversion on the error value using the `From` trait
```

Cuando la conversión **necesita datos que el error original no trae**, como el número de línea, no basta con un `From`: se usa `.map_err(...)`, que transforma el error de un `Result` y deja el valor intacto. En el analizador, la función estricta sabe en qué línea va, y `leer_linea` no:

```
for (i, linea) in texto.lines().enumerate() {
    let leida = leer_linea(linea).map_err(|fuente| ErrorDeArchivo::Linea {
        numero: i + 1,
        fuente,
    })?;
    resumen.agregar(&Ok(leida));
}
```

Cada capa agrega lo que **ella** sabe: `leer_linea` sabe qué está mal en el texto; `analizar_estricto` sabe en qué línea; `main` sabe qué quería el usuario. Ese es el sentido de la regla de este capítulo: los errores se **convierten en la frontera entre módulos**, y cada frontera lo enriquece. Un error de más abajo nunca se pierde, porque se guarda como causa.

*Diagrama: **El error sube desde donde nace hasta `main`.** Abajo, `leer_linea` no entiende el estado `5O3` y devuelve `ErrorDeLinea::EstadoInvalido`. En el medio, `analizar_estricto` sabe en qué línea va y lo convierte con `map_err` y `?` en `ErrorDeArchivo::Linea { numero: 5, .. }`. Arriba, `main` lo convierte con `?` en un `anyhow::Error`; como `main` devuelve `Err`, el programa imprime el mensaje, la causa y sale con código 1.* ([ver el diagrama](https://aaramirez.github.io/rust/08-errores.html#08-diagrama-3))

> **Laboratorio interactivo: La propagación con `?` paso a paso: falla en distintas líneas y sigue el error hasta `main`**
>
> Elige el escenario (el archivo no existe, una línea con `5O3` o todo bien) y avanza paso a paso. A la izquierda, el código con la línea actual resaltada; a la derecha, la pila de llamadas y el valor que viaja en cada paso, con cada conversión que hace `?`. Mira en qué momento el error cambia de forma y qué líneas del código **nunca se ejecutan** porque el `?` ya salió. Es una simulación sobre un `main` **simplificado** (el de `cap08_errores` tiene más opciones, y el de «Todo bien» solo imprime el resumen); los mensajes finales son los que imprime el programa real.
>
> Se usa en la página: https://aaramirez.github.io/rust/08-errores.html#08-lab-1

## `thiserror` para bibliotecas y `anyhow` para aplicaciones

Escribir a mano el `Display`, el `Error` y cada `From` es repetitivo. Para eso hay dos bibliotecas pequeñas, `thiserror` y `anyhow`, que se instalan como dependencias de `Cargo.toml` (el capítulo 3 explica cómo) y muy usadas en los proyectos de Rust. No son lo mismo y sirven para cosas distintas.

**`thiserror`** (*this error*) escribe por ti las partes aburridas de un enum de errores. Es para **bibliotecas**, donde quien llama quiere distinguir cada caso:

```
#[derive(Debug, Error)]
enum ErrorDeArchivo {
    #[error("no se pudo leer {ruta}")]
    Lectura {
        ruta: String,
        #[source]
        fuente: io::Error,
    },
    #[error("línea {numero}")]
    Linea {
        numero: usize,
        #[source]
        fuente: ErrorDeLinea,
    },
}
```

`#[error("…")]` escribe el `Display`, `#[source]` marca la causa y `#[from]` escribiría el `From`. El `derive(Error)` genera exactamente lo que escribiste a mano en la sección anterior. Observa que el mensaje de `Linea` **no incluye** el texto de la causa (`{fuente}`): si lo incluyera, los informes que recorren la cadena de causas lo repetirían. Para mostrar ambos juntos, se recorre `source()`, como hace esta función del ejemplo:

```
fn cadena(error: &dyn std::error::Error) -> String {
    let mut texto = error.to_string();
    let mut causa = error.source();
    while let Some(c) = causa {
        texto.push_str(": ");
        texto.push_str(&c.to_string());
        causa = c.source();
    }
    texto
}
```

Con ella, la línea dañada da `línea 5: estado HTTP inválido: "5O3"`, y el archivo que no existe, `no se pudo leer registros/no-existe.log: El sistema no puede encontrar el archivo especificado. (os error 2)` (en Linux y macOS, el final dice «No such file or directory (os error 2)»).

**`anyhow`** (*any how*, «de cualquier manera») es lo contrario: un único tipo, `anyhow::Error`, que **acepta cualquier error** y permite agregarle contexto frase a frase. Es para **aplicaciones**, donde nadie más va a hacer `match` sobre el error: solo hay que contar qué pasó.

```
fn con_contexto(ruta: &str) -> anyhow::Result<Resumen> {
    let texto =
        fs::read_to_string(ruta).with_context(|| format!("no se pudo abrir el registro {ruta}"))?;
    let mut resumen = Resumen::default();
    for (i, linea) in texto.lines().enumerate() {
        let leida = leer_linea(linea).with_context(|| format!("en la línea {}", i + 1))?;
        resumen.agregar(&Ok(leida));
    }
    Ok(resumen)
}
```

`.with_context(…)` agrega una frase al error y deja el original como causa. Un `anyhow::Error` se imprime de tres maneras: con `{e}`, solo la frase de más arriba («en la línea 5»); con `{e:#}`, **toda la cadena** en una línea («en la línea 5: estado HTTP inválido: "5O3"»); y con `{e:?}` (lo que imprime `main` al fallar), el mensaje y una lista «Caused by:». Y se puede recorrer con `e.chain()`.

*Diagrama: **`thiserror` frente a `anyhow`.** A la izquierda, `thiserror`, para bibliotecas: el autor define los casos, `derive(Error)` escribe `Display` y `source`, y quien llama puede hacer `match` por variante. A la derecha, `anyhow`, para aplicaciones: un solo tipo que acepta cualquier error y suma contexto en cada capa. Abajo, la frontera: la biblioteca con errores tipados, `main` con `anyhow`.* ([ver el diagrama](https://aaramirez.github.io/rust/08-errores.html#08-diagrama-4))

La regla: **tipos precisos hacia dentro, contexto legible hacia fuera.** La biblioteca `analizador` expone `ErrorDeLinea` (y, si crece, `ErrorDeArchivo`): cada variante es parte de su interfaz, y quien la use puede decidir qué hacer con cada una. La aplicación (`main`, el final del camino) los junta con `anyhow`, agrega contexto y los muestra. En un proyecto real las dos conviven: `thiserror` en la biblioteca y `anyhow` en el binario. Si vienes de Go, `anyhow::Context` es el `fmt.Errorf("…: %w", err)` y `source()` es `errors.Unwrap`; `match` sobre las variantes de un enum hace lo que `errors.Is` y `errors.As` hacen en Go.

Con eso, el analizador tiene dos maneras de tratar el archivo dañado. La **estricta** se detiene en la primera línea mala. La **tolerante** sigue de largo, cuenta lo que pudo leer y guarda cada error con su número de línea, que es lo que Gonzalo quiere:

```
fn analizar_tolerante(ruta: &str) -> Result<(Resumen, Vec<(usize, ErrorDeLinea)>), ErrorDeArchivo> {
    let texto = fs::read_to_string(ruta).map_err(|fuente| ErrorDeArchivo::Lectura {
        ruta: ruta.to_string(),
        fuente,
    })?;
    let mut resumen = Resumen::default();
    let mut danadas = Vec::new();
    for (i, linea) in texto.lines().enumerate() {
        let leida = leer_linea(linea);
        resumen.agregar(&leida);
        if let Err(e) = leida {
            danadas.push((i + 1, e));
        }
    }
    Ok((resumen, danadas))
}
```

Con `registros/danado.log` imprime `10 líneas, 4 peticiones, 4 ilegibles` y una línea por error, con su mensaje y su forma de depuración: `línea 5: estado HTTP inválido: "5O3" [EstadoInvalido("5O3")]`, `línea 6: línea vacía [Vacia]`, `línea 8: nivel desconocido: "FATAL" [NivelDesconocido("FATAL")]` y `línea 9: falta el campo servicio [FaltaCampo("servicio")]`. Esa es la conclusión del problema original: ya no hay líneas que se pierdan en silencio.

Hay otra forma, más corta, de decidir «todo o nada»: un iterador de `Result` se puede juntar en un solo `Result` con `collect`, y se detiene en el primer error (el `collect` del capítulo 7 sabe armar un `Result<Vec<_>, _>`):

```
let todas: Result<Vec<Linea<'_>>, ErrorDeLinea> = texto.lines().map(leer_linea).collect();
```

Con `muestra.log` da `Ok` con las 12 líneas y con `danado.log`, `Err(EstadoInvalido("5O3"))`, el primer error, sin mirar el resto.

> **Laboratorio interactivo: El analizador de registros con un archivo dañado: mira qué error llega y con qué contexto**
>
> Elige el archivo (`muestra.log`, `danado.log` o uno que no existe), el modo (estricto con `thiserror`, tolerante o `anyhow` con contexto) y arregla las líneas dañadas una por una: en el modo estricto, el error se mueve a la siguiente línea mala; en el tolerante, la lista se acorta. Los textos de los errores son los que imprime `cap08_errores`; el cálculo lo simula JavaScript.
>
> Se usa en la página: https://aaramirez.github.io/rust/08-errores.html#08-lab-2

### Práctica (en la terminal): El archivo dañado con tres tratamientos

Desde la raíz del proyecto `analizador-rs` (cómo instalarlo está en el [capítulo 3](https://aaramirez.github.io/rust/03-herramientas.html)). Primero haz una copia del archivo dañado para no tocar el original, que usan las pruebas:

```
# Windows
copy registros\danado.log registros\mio.log

# macOS y Linux
cp registros/danado.log registros/mio.log
```

```
cargo run --example cap08_errores
cargo run --example cap08_errores -- registros/mio.log
cargo run --example cap08_errores -- fallar
cargo run --example cap08_errores -- fallar registros/no-existe.log
cargo run --example cap08_errores -- panico
```

1. Corre el primero y localiza las cuatro secciones: a mano, `thiserror` estricto, tolerante y `anyhow`.
2. Abre `registros/mio.log` y cambia la letra O de `5O3` por un cero. Corre el segundo comando: en el modo estricto, mira en qué línea se detiene ahora.
3. Borra la línea vacía y corre otra vez. Después cambia `FATAL` por `ERROR` y corre otra vez.
4. Corre los dos `fallar` y mira el código de salida (`echo $?` en macOS y Linux; `echo $LASTEXITCODE` en PowerShell). Corre `panico` y compara su código.

**Qué observar:** al arreglar la línea 5, el error pasa a «línea 6: línea vacía»; al borrar esa línea, la siguiente mala (el nivel `FATAL`) pasa a ser la **línea 7**, porque las líneas se numeran de nuevo; al arreglar el nivel, queda «línea 8: falta el campo servicio». Con `fallar`, el programa imprime `Error: línea 5`, una línea en blanco y `Caused by:` con la causa, y sale con código **1**; `panico`, en cambio, imprime `thread 'main' … panicked at …` con el mensaje de `expect` y sale con código **101**. Son dos fallos distintos: uno que el programa **eligió** informar, y otro que fue una **apuesta perdida**. Los mensajes del sistema (el final de «no se pudo leer…») cambian según el sistema operativo.

## `unwrap` y `expect`: cuándo están bien

Hay dos atajos para abrir un `Result` o un `Option` sin escribir el `match`: **`unwrap()`** devuelve el valor y, si hay error, entra en pánico; **`expect("mensaje")`** hace lo mismo pero con un mensaje tuyo. Los dos son un `match` con un `panic!` en la rama de error, y el pánico es justo lo que acabamos de decir que no se debe hacer con errores que se pueden esperar.

```
thread 'main' (30148) panicked at n.rs:5:60:
called `Option::unwrap()` on a `None` value

thread 'main' (32716) panicked at n.rs:7:60:
called `Result::unwrap()` on an `Err` value: "mal"
```

El `unwrap` deja un mensaje genérico, y quien lo lee a las 19:40 de un viernes tiene que adivinar por qué se rompió. Con `expect` el mensaje cuenta la razón (esta salida es de Windows en español; en Linux y macOS la ruta lleva `/` y el sistema dice «No such file or directory»):

```
thread 'main' (26716) panicked at examples\cap08_errores.rs:189:14:
el registro de la noche debe existir: Os { code: 2, kind: NotFound, message: "El sistema no puede encontrar el archivo especificado." }
```

¿Cuándo están bien, entonces? En **tres casos**: en las **pruebas** (`#[test]`), donde un pánico es justo cómo falla una prueba; en los **ejemplos y prototipos** pensados para mostrar una idea corta (por eso los usa este curso en un ejemplo que existe para mostrarlos); y cuando **ya sabes que no puede fallar** y puedes decir por qué, con `expect("…")`: por ejemplo, un número que acabas de comprobar que es positivo, o una expresión regular constante que escribiste tú. Ahí `expect` documenta la suposición.

*Diagrama: **Cuándo están bien `unwrap` y `expect`.** Si el valor puede fallar con datos de fuera (un archivo, la red, el usuario, un texto), se devuelve un `Result` y se usa `?`. Si no, y es una prueba o un ejemplo, o ya lo comprobaste, va `expect` con la razón; `unwrap` solo en pruebas y ejemplos. Si no se cumple ninguna, piénsalo otra vez: probablemente era un `Result`.* ([ver el diagrama](https://aaramirez.github.io/rust/08-errores.html#08-diagrama-5))

En el proyecto, la regla es: **ningún `unwrap` ni `expect` fuera de las pruebas y de los ejemplos hechos para mostrarlos.** Clippy (el revisor de código que viene con `cargo`) puede vigilarlo: las reglas `unwrap_used` y `expect_used` están apagadas por omisión, y se encienden en `Cargo.toml`:

```
[lints.clippy]
unwrap_used = "warn"
expect_used = "warn"
```

Con eso, `cargo clippy` avisa en cada uso («used `unwrap()` on a `Result` value»). Y en las pruebas, que sí pueden usarlos, se escriben con el atributo `#[allow(clippy::unwrap_used)]` en el módulo de pruebas. Otra opción cómoda en las pruebas es que la propia función de prueba devuelva `Result<(), E>` y use `?`, y sea el `Err` el que la haga fallar.

Entre `unwrap` y el `match` completo hay una escalera de atajos que no entran en pánico: `unwrap_or(valor)` (un valor de reserva), `unwrap_or_else(|| …)` (calculado solo si hace falta), `unwrap_or_default()` (el `Default` del tipo) y `if let Ok(v) = …` (solo hacer algo si salió bien). Con ellos el error se maneja, no se ignora.

> **En la práctica.** Las bibliotecas y las herramientas de línea de comandos que más se usan en Rust siguen el mismo reparto que este capítulo: un enum de errores propio hacia adentro (casi siempre con `thiserror`, o a mano) y `anyhow` o `Box<dyn Error>` en `main`. Por eso, cuando abras un proyecto de Rust ajeno, un `fn main() -> Result<(), Box<dyn Error>>` o un `anyhow::Result<()>` al principio, con `?` por todas partes y un `#[derive(Error)]` en un módulo `error.rs`, es la forma que vas a encontrar.

## Lo que te llevas

**Propagar errores con `?` y convertirlos en la frontera entre módulos.** El problema de Gonzalo eran las líneas rotas del registro: ni abortar a la primera ni ignorarlas. Rust ofrece dos mecanismos. Un error que se puede esperar es un **`Result`**, un valor que el compilador obliga a mirar; un bug es un **`panic!`**. El operador **`?`** sustituye el `match` repetido: entrega el valor si salió bien y, si no, termina la función y devuelve el error, **convertido con `From`** al tipo de error de la función. Un tipo de error propio es un enum con un caso por cosa que puede fallar, con `Debug`, `Display` y el trait `Error`, que además guarda la **causa** con `source()`. En una biblioteca se escribe con **`thiserror`**, para que quien llama distinga cada caso; en la aplicación se junta con **`anyhow`**, que suma contexto en cada capa. `unwrap` y `expect` quedan para las pruebas, los ejemplos y lo que ya comprobaste que no puede fallar. Así quedó el analizador: `leer_linea` devuelve `Result`, el modo estricto se detiene en la primera línea mala con su número y el tolerante las cuenta todas. Lo que viene es hacer todo esto en paralelo: en el capítulo [09 Concurrencia sin miedo](https://aaramirez.github.io/rust/09-concurrencia.html), el analizador reparte el registro entre hilos, y los errores de cada hilo vuelven por el mismo camino. Para repasar los tipos de este capítulo: `Result` y `Option` están en el [capítulo 6](https://aaramirez.github.io/rust/06-structs-y-enums.html), y `From`, `Display` y `Debug` en el [capítulo 7](https://aaramirez.github.io/rust/07-traits-y-genericos.html).

## Pruébate

### Pruébate

- **¿Cuál es la diferencia entre un error recuperable y uno irrecuperable en Rust?**
  Respuesta: El recuperable se devuelve como un `Result` y quien llama decide qué hacer (el archivo no existe, una línea dañada). El irrecuperable se señala con `panic!`: el programa imprime un mensaje, desenrolla la pila y el hilo termina; es para bugs o estados que no deberían existir.
- **¿Qué hace exactamente el operador `?` en una expresión como `fs::read_to_string(ruta)?`?**
  Respuesta: Si el resultado es `Ok(v)`, entrega `v` y la función sigue. Si es `Err(e)`, la función termina en ese punto y devuelve `Err(From::from(e))`, el error convertido al tipo de error de la función.
- **¿Por qué el `?` en una función `main` que devuelve `()` no compila?**
  Respuesta: Porque el `?` necesita devolver el error, y `()` no puede. La función tiene que devolver un `Result` (o un `Option`); por eso `main` devuelve `Result<(), E>` en los programas que usan `?`.
- **¿Qué tiene que implementar un tipo para ser un error?**
  Respuesta: `std::error::Error`, que exige `Debug` y `Display` y ofrece el método opcional `source()` para la causa. Con `thiserror`, `#[derive(Error)]` lo escribe por ti.
- **¿Para qué sirve `map_err` y en qué se diferencia de un `From`?**
  Respuesta: `map_err` transforma el error de un `Result` con un closure, y sirve cuando la conversión necesita datos que el error no trae (el número de línea). `From` es una conversión automática y sin datos extra, que el `?` aplica solo.
- **¿Cuándo usar `thiserror` y cuándo `anyhow`?**
  Respuesta: `thiserror` en bibliotecas, para definir un enum de errores que quien llama pueda distinguir caso por caso. `anyhow` en aplicaciones, donde nadie hará `match` sobre el error y basta con agregar contexto y mostrarlo.
- **¿Qué códigos de salida da un programa cuyo `main` devuelve `Err` y uno que entra en pánico?**
  Respuesta: El primero sale con código 1 e imprime `Error: …`; el pánico del hilo principal sale con código 101 e imprime `thread 'main' panicked at …`.
- **¿Cuándo están bien `unwrap` y `expect`?**
  Respuesta: En las pruebas, en los ejemplos hechos para mostrar una idea y cuando ya sabes por qué no puede fallar; en ese caso, con `expect` y la razón escrita. En el código de producción, un error que se puede esperar debe ser un `Result`.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es `Box<dyn Error + Send + Sync>` y por qué `anyhow::Error` exige que el error cumpla `Send` y `Sync`?
   Pista: lee la documentación de `anyhow::Error` y relaciónalo con lo que enseña el capítulo de concurrencia.
2. ¿Qué es el trait `Try` y por qué el `?` funciona con `Result`, `Option` y otros tipos?
   Pista: busca `std::ops::Try` y «FromResidual» en la biblioteca estándar.
3. ¿Qué es `std::process::ExitCode` y cómo se usa para devolver un código de salida propio desde `main`?
   Pista: lee la documentación del módulo `std::process`.
4. ¿Qué hace `std::panic::catch_unwind` y por qué no se debe usar como un `try/catch`?
   Pista: lee su documentación y la sección «Unwinding» del Rustonomicon.
5. ¿En qué casos **no** se puede usar `panic = "abort"` (por ejemplo, en las pruebas o con `catch_unwind`) y por qué?
   Pista: busca «panic» en la sección «Profiles» de The Cargo Book y la documentación de `catch_unwind`.
6. ¿Cómo se comprueba con `assert!(matches!(…))` que una función devuelve una variante concreta de error, aunque la variante lleve datos que no te importan?
   Pista: busca `matches!` en la documentación de `std` y combínalo con un patrón `..`.

## Para saber más

### Para saber más

- [El libro de Rust: errores recuperables con Result](https://doc.rust-lang.org/book/ch09-02-recoverable-errors-with-result.html) · Result, ? y los atajos, en inglés
- [El libro de Rust: panic! o no panic!](https://doc.rust-lang.org/book/ch09-03-to-panic-or-not-to-panic.html) · el criterio oficial para elegir, en inglés
- [La referencia de std::error::Error](https://doc.rust-lang.org/std/error/trait.Error.html) · el trait y su método source, en inglés
- [thiserror en docs.rs](https://docs.rs/thiserror/latest/thiserror/) · los atributos #[error], #[from] y #[source], en inglés
- [anyhow en docs.rs](https://docs.rs/anyhow/latest/anyhow/) · Context, bail! y la cadena de causas, en inglés

---

# Concurrencia sin miedo

*El analizador de Gonzalo Zambrano lee el registro completo de la noche del incidente INC-118, 180.096 líneas, con un solo hilo, y el computador tiene ocho. Repartir el trabajo suena fácil y en la mayoría de los lenguajes es donde nacen los errores más difíciles de encontrar: dos hilos que tocan el mismo dato y un resultado que cambia de una corrida a otra. Este capítulo muestra cómo Rust convierte esos errores en mensajes del compilador: hilos con `std::thread`, los rasgos `Send` y `Sync`, `Arc` y `Mutex`, canales, Rayon para repartir el registro entre núcleos y `async`/`await` con Tokio. Al final el análisis baja de unos 25 ms a unos 7 ms, con el mismo resultado.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/rust/09-concurrencia.html.

## Hilos con `std::thread` y closures con `move`

Gonzalo Zambrano, el ingeniero de plataforma de Tienda Ejemplo, ya tiene un analizador que lee una línea de registro y la convierte en un tipo. Lo corre sobre el archivo completo de la noche de Black Friday, `pedidos-2026-11-27.log`: 180.096 líneas, unos 12 MB, y el análisis tarda unos 25 ms en modo *release*. Es poco, pero el registro de todo un mes de noches como esa sería unas treinta veces más grande, y su computador tiene ocho hilos de ejecución y usa uno. La idea es repartir las líneas entre varios hilos y juntar los resultados. Aquí empieza lo peligroso, y por eso el capítulo se llama «concurrencia sin miedo»: en Rust el miedo se lo lleva el compilador.

> **Imagínalo así.** Imagina un cuaderno de cuentas sobre una mesa y cuatro cajeros que anotan en él a la vez. Dos de ellos leen «total: 10», cada uno suma su venta de 1 y escribe «11». Se vendieron 2 y el cuaderno dice 11, no 12: una venta se perdió y nadie lo notó. Lo mismo ocurre en un programa cuando dos hilos tocan el mismo dato sin ponerse de acuerdo. La solución humana es una de tres: cada cajero lleva su propio cuaderno y se suman al final, hay un solo cuaderno con un candado que usa uno a la vez, o los cajeros se pasan las cuentas por una ventanilla. Rust ofrece las tres, y no deja escribir nada que no sea una de ellas.

Un **hilo** (*thread*) es una línea de ejecución dentro de un programa: todos los hilos comparten la memoria del programa, y el sistema operativo los reparte entre los núcleos del procesador (el detalle por dentro está en [Sistemas operativos, capítulo 4](https://aaramirez.github.io/sistemas-operativos/04-hilos.html)). Lo que el cuaderno de la analogía llama «un dato que dos tocan a la vez» se llama **carrera de datos** (*data race*): dos hilos acceden a la misma memoria en el mismo momento, al menos uno escribe y no hay nada que los ordene. El resultado depende de quién llegue primero y cambia de una corrida a otra, así que el error aparece «a veces» y casi nunca cuando lo buscas.

*Diagrama: **Una carrera de datos, paso a paso.** Dos hilos suman 1 a un contador compartido que vale 10. Cada suma son tres pasos: leer, sumar, escribir. A la izquierda, el orden afortunado: el hilo A termina antes de que B empiece y el contador queda en 12. A la derecha, el orden con mala suerte: A y B leen 10, los dos escriben 11 y se pierde una suma. El error no está en ninguna línea: está en cómo se intercalan los pasos. Rust rechaza el programa que permite esta segunda columna.* ([ver el diagrama](https://aaramirez.github.io/rust/09-concurrencia.html#09-diagrama-1))

En Rust, un hilo se crea con `std::thread::spawn`, que recibe un **closure** (*closure*, una función sin nombre que captura variables de su entorno) y devuelve un `JoinHandle` (*handle*, el «manejador» con el que luego esperas al hilo):

```
use std::thread;

let hilo = thread::spawn(|| {
    println!("hola desde otro hilo");
});
hilo.join().unwrap();
```

El hilo arranca de inmediato; `join` es la forma de esperarlo. Cuando termina, `join` devuelve un `Result`: `Ok` con lo que el closure retornó, o `Err` si el hilo entró en pánico (*panic*, la falla que aborta ese hilo). Un pánico en un hilo no tumba a `main`: lo recibe quien llame a `join`. (En un ejemplo corto, `unwrap` es aceptable; en el proyecto del curso se usa `?` con un mensaje, como en `cap09_hilos`.)

Ahora algo que en otros lenguajes pasa sin avisar. Gonzalo quiere contar con cuatro hilos y escribe lo más natural:

```
let mut contador = 0;
let mut hilos = Vec::new();
for _ in 0..4 {
    hilos.push(thread::spawn(|| {
        for _ in 0..1000 {
            contador += 1;
        }
    }));
}
```

No compila. El compilador dice, abreviado, esto:

```
error[E0373]: closure may outlive the current function, but it borrows `contador`,
              which is owned by the current function
 7 |         hilos.push(thread::spawn(|| {
   |                                  ^^ may outlive borrowed value `contador`
 9 |                 contador += 1;
   |                 -------- `contador` is borrowed here
help: to force the closure to take ownership of `contador` (and any other
      referenced variables), use the `move` keyword
```

El mensaje trae una idea del capítulo 5 aplicada a los hilos. El closure **toma prestado** `contador` (un préstamo, *borrow*), pero nadie sabe cuánto va a vivir el hilo: podría seguir corriendo cuando la función que creó `contador` ya terminó y lo liberó. Por eso `thread::spawn` exige que lo que se le entrega no tome nada prestado de afuera: su firma pide `F: FnOnce() -> T + Send + 'static`. La anotación `'static` es un lifetime (explicado en el [capítulo 5](https://aaramirez.github.io/rust/05-prestamos-y-lifetimes.html)) que dice «no depende de nada que pueda desaparecer». El compilador sugiere la salida: `move`.

Un closure `move` no presta: **se lleva** (mueve) las variables que usa, y desde ese momento son suyas. Es la regla de ownership del [capítulo 4](https://aaramirez.github.io/rust/04-ownership.html), igual que al pasar un valor a una función:

```
let copia = texto.clone();
let hilo = thread::spawn(move || analizar(&copia)); // el hilo se lleva `copia`
let resumen = hilo.join().map_err(|_| "el hilo entró en pánico")?;
// aquí `copia` ya no existe para `main`: es del hilo
```

Con `move`, el ejemplo del contador **sí compila**, y ahí hay una sorpresa honesta: los cuatro hilos imprimen 1000 y ninguno suma al contador de `main`. Un `i32` se *copia* en vez de moverse (es `Copy`, del capítulo 4), así que cada hilo recibió su propio contador. El compilador aceptó el programa porque no hay carrera de datos: no hay datos compartidos. Lo que Gonzalo quería (un solo total) todavía no está. Los apartados que siguen enseñan las tres maneras de lograrlo.

Antes, un segundo modo de lanzar hilos que evita copiar: `thread::scope` (estable desde Rust 1.63, agosto de 2022). Un *scope* garantiza que todos los hilos que se lanzan adentro terminan **antes** de que la función siga, y por eso pueden tomar prestado sin `'static`. Es la forma natural de repartir el registro sin copiarlo, y es lo que usa `cap09_hilos`:

```
let partes = trozos(&texto, 4); // cuatro &str que terminan en un salto de línea
let resumen = thread::scope(|s| -> Result<Resumen, Box<dyn Error>> {
    let manejadores: Vec<_> = partes.iter().map(|p| s.spawn(|| analizar(p))).collect();
    let mut total = Resumen::default();
    for m in manejadores {
        total = total.unir(m.join().map_err(|_| "un hilo entró en pánico")?);
    }
    Ok(total)
})?;
```

Cada hilo analiza su trozo y devuelve un `Resumen`; el hilo principal los une con `Resumen::unir`, el método que Gonzalo puso en `lib.rs` pensando justo en esto. No hay candados y no hay carreras: cada hilo lee su trozo y produce su propio resultado.

### Práctica (en la terminal): Lanza hilos y repártele el registro

Necesitas Rust y el proyecto `analizador-rs` ([cómo instalarlo y descomprimirlo, capítulo 3](https://aaramirez.github.io/rust/03-herramientas.html); el zip está en [analizador-rs.zip](https://aaramirez.github.io/rust/analizador-rs.zip)). Desde la raíz del proyecto:

```
cargo run --example cap09_hilos
cargo run --release --example cap09_hilos -- registros/muestra.log 3
cargo run --release --example cap09_hilos -- registros/muestra.log 100
```

1. Corre la primera línea y mira el resumen: es el de siempre (12 líneas, 10 peticiones).
2. Corre la segunda con 3 hilos y la tercera con 100. Mira cuántos hilos dice que usó.
3. Abre `examples/cap09_hilos.rs`, quita la palabra `move` de la primera parte y corre otra vez.

**Qué observar:** el resumen es idéntico con 1, 3 o 100 hilos pedidos: repartir no cambia el resultado. Con 100 hilos sobre 12 líneas, el programa dice `12 hilos`: la función `trozos` nunca deja un trozo vacío. Sin `move`, el compilador responde con `error[E0373]` y la ayuda «use the `move` keyword», el mismo mensaje de arriba.

## `Send` y `Sync`: lo que puede cruzar entre hilos

Si Rust rechaza el contador compartido, ¿cómo sabe qué sí es seguro compartir? No lo sabe por magia: lo sabe por dos rasgos (*traits*, el capítulo 7) que el compilador pega solo a cada tipo, **`Send`** y **`Sync`**. Son rasgos sin métodos: marcan una propiedad.

- Un tipo es **`Send`** (*Send*, «se puede enviar») si su valor se puede **mover** a otro hilo. Un `String`, un `i32` o un `Vec<String>` lo son: al mover el dueño, el hilo viejo ya no lo toca.
- Un tipo es **`Sync`** (*Sync*, «se puede compartir») si una **referencia compartida** `&T` se puede usar desde varios hilos a la vez. La definición exacta es una frase: `T` es `Sync` si `&T` es `Send`.

El compilador los calcula solos (se llaman *auto traits*): una `struct` es `Send` si todos sus campos lo son. Los casos que importan son los que **no** lo son, y cada uno protege de un error real:

- `Rc<T>` (el contador de referencias del capítulo 5) **no es `Send`**: su contador se actualiza sin ninguna protección, y dos hilos que lo cambien a la vez lo dejarían mal, liberando el valor demasiado pronto o nunca. Para hilos existe `Arc`, que cuenta con operaciones **atómicas** (*atomic*: indivisibles, nadie ve una a medias).
- `RefCell<T>` (el préstamo comprobado al ejecutar, del capítulo 5) **no es `Sync`**: su revisión de préstamos tampoco es atómica.
- Los **punteros crudos** (`*const T`, `*mut T`, de los que habla el [capítulo 11](https://aaramirez.github.io/rust/11-unsafe-y-ffi.html)) no son ni `Send` ni `Sync`: el compilador no sabe nada de a qué apuntan.

*Diagrama: **Qué cruza entre hilos y qué no.** Una tabla de tipos con dos columnas, `Send` («se puede mover a otro hilo») y `Sync` («se puede compartir `&T`»), y una marca verde o roja. `i32`, `String` y `Vec<String>`: las dos marcas verdes. `Arc<T>`: verdes cuando `T` es `Send` y `Sync`. `Mutex<T>`: verdes cuando `T` es `Send` (el candado es lo que lo vuelve seguro de compartir). `Rc<T>`: ninguna, su contador no es atómico. `RefCell<T>`: `Send` sí, `Sync` no. Puntero crudo: ninguna. A la derecha, la firma de `thread::spawn` con su requisito `F: Send + 'static`, que es el filtro por el que pasa todo lo que se lleva un hilo.* ([ver el diagrama](https://aaramirez.github.io/rust/09-concurrencia.html#09-diagrama-2))

El filtro está en la firma de `spawn`, que exige `F: Send`: todo lo que el closure se lleve tiene que ser `Send`. Si Gonzalo probara `Rc` para repartir el contador, vería esto:

```
error[E0277]: `Rc<std::sync::Mutex<i32>>` cannot be sent between threads safely
 10 |         hilos.push(thread::spawn(move || {
    |                    ------------- ^------ within this closure
    |                    required by a bound introduced by this call
    = help: within this closure, the trait `Send` is not implemented for `Rc<std::sync::Mutex<i32>>`
```

Esa es la promesa del título: **no escribes** `unsafe`, no usas ninguna anotación, y el sistema de tipos sigue la pista de cada valor que cruza una frontera de hilo. Es un error de compilación, no uno que aparece a las tres de la mañana. (Un matiz: los `Send` y `Sync` son marcas que pone el compilador, o que alguien pone a mano con `unsafe impl` cuando escribe una abstracción de bajo nivel y garantiza que es correcta; ese camino se ve en el capítulo 11.)

## Estado compartido con `Arc` y `Mutex`

Volvamos al cuaderno de cuentas con un solo candado. Para que cuatro hilos escriban en el mismo dato hacen falta dos piezas, y cada una resuelve un problema distinto.

**`Mutex<T>`** (*mutex*, de *mutual exclusion*, exclusión mutua) es un candado que **contiene** el dato. Se pide con `lock()`, que espera si otro hilo lo tiene, y devuelve una **guardia** (*guard*): un valor que da acceso al dato y que, al salir de alcance, suelta el candado solo. Es el **RAII** (*Resource Acquisition Is Initialization*, el recurso se libera al salir de alcance) del capítulo 4 aplicado a un candado. La diferencia con otros lenguajes es de diseño: en C o Java el candado y el dato son dos cosas separadas y olvidar pedir el candado compila sin problemas; en Rust el dato **está dentro** del `Mutex`, y no hay manera de llegar a él sin pasar por `lock()`.

**`Arc<T>`** (*Atomic Reference Counted*, contador de referencias atómico) permite que varios hilos sean **dueños** de un mismo valor. Es el primo seguro para hilos de `Rc`: cada `clone` suma uno al contador y no copia el dato, y el valor se libera cuando el último dueño desaparece. Como el `Arc` por sí solo solo da acceso de lectura (el compilador lo dice: «cannot assign to data in an `Arc`», `E0594`), se combina con el `Mutex`:

```
let total = Arc::new(Mutex::new(Resumen::default()));
let mut hilos = Vec::new();
for parte in lineas.chunks(cuarto) {
    let total = Arc::clone(&total);        // un dueño más del mismo candado
    let propias = parte.to_vec();          // cada hilo se lleva sus propias líneas
    hilos.push(thread::spawn(move || -> Result<(), &'static str> {
        let mut parcial = Resumen::default(); // el trabajo largo, FUERA del candado
        for linea in &propias {
            parcial.agregar(&leer_linea(linea));
        }
        let mut guardia = total.lock().map_err(|_| "mutex envenenado")?;
        *guardia = std::mem::take(&mut *guardia).unir(parcial);
        Ok(())                             // aquí la guardia suelta el candado
    }));
}
```

*Diagrama: **`Arc<Mutex<T>>`: tres dueños de un mismo candado.** A la izquierda, tres hilos con su propio `Arc`. Cada uno es una flecha hacia el mismo bloque en el montículo. El bloque tiene tres capas: el contador de dueños (aquí 3), el candado (abierto o cerrado, y quién lo tiene) y el dato. Solo el hilo que tiene la guardia llega al dato; los otros esperan en `lock()`. Al terminar, cada hilo suelta su `Arc` y el contador baja. Cuando llega a 0, el bloque se libera.* ([ver el diagrama](https://aaramirez.github.io/rust/09-concurrencia.html#09-diagrama-3))

Dos detalles que ahorran dolor. Primero, **el candado se mantiene el menor tiempo posible**: el hilo hace su trabajo largo (analizar su trozo) fuera, y solo entra al candado para sumar el resultado. Si analizara con la guardia en la mano, los cuatro hilos harían cola y el programa correría con un solo hilo. Segundo, un `Mutex` se **envenena** (*poisoning*): si un hilo entra en pánico mientras tiene la guardia, el dato podría haber quedado a medias, y el siguiente `lock()` devuelve un `Err` para que no se use en silencio. Por eso el código de arriba maneja el resultado de `lock()` con `map_err` y `?` en lugar de `unwrap`.

Hay hermanos del `Mutex`. `RwLock<T>` permite **muchos lectores o un solo escritor**, la regla de préstamos del capítulo 5 aplicada en tiempo de ejecución. Los **atómicos** (*atomics*: `AtomicUsize`, `AtomicBool`) son tipos cuyas operaciones el procesador hace de una sola vez, y sirven cuando el dato es un solo número y el candado sobra: `fetch_add(1, Ordering::Relaxed)` suma sin candado. Y un aviso que el compilador **no** puede dar: un `Mutex` mal usado puede causar un **interbloqueo** (*deadlock*), dos hilos que se esperan el uno al otro para siempre, o un hilo que pide un candado que ya tiene. Rust impide las carreras de datos; no impide los interbloqueos. Cómo nacen y cómo se evitan está en [Sistemas operativos, capítulo 8](https://aaramirez.github.io/sistemas-operativos/08-interbloqueos.html), y los candados mismos en el [capítulo 6](https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html) de ese curso.

Ahora sí, el laboratorio recorre el contador de Gonzalo versión por versión, con los mensajes reales del compilador:

> **Laboratorio interactivo: Una carrera de datos que Rust rechaza: comparte un contador entre hilos y arréglalo paso a paso**
>
> Recorre las cinco versiones del contador con los botones. En cada una verás el código, lo que responde el compilador (los mensajes son los reales de Rust 1.100.1, abreviando las rutas) y el resultado. Debajo, activa «Si el compilador lo dejara pasar» para ver, simulado, el intercalado de dos hilos que pierde una suma, y la versión con `Mutex`, donde los hilos entran de a uno. Lo simulado ilustra la idea: no es una medida de un programa real.
>
> Se usa en la página: https://aaramirez.github.io/rust/09-concurrencia.html#09-lab-1

Pruébalo con `cargo run --example cap09_compartido`: imprime `dueños del Arc al final: 1` (los cuatro hilos ya soltaron sus `Arc` y solo queda el de `main`) y el resumen de siempre. Si en ese archivo cambias `Arc` por `Rc` (con `use std::rc::Rc;`), el compilador responde `error[E0277]: Rc<std::sync::Mutex<Resumen>> cannot be sent between threads safely`: es el filtro `Send` de arriba, en tu propio archivo.

## Canales con `mpsc`

La tercera salida de la analogía: los cajeros no comparten cuaderno; se pasan las cuentas por una ventanilla. Un **canal** (*channel*) es una cola con dos extremos: uno que envía y otro que recibe. En la biblioteca estándar es `std::sync::mpsc`, de *multiple producer, single consumer*: muchos extremos de envío, **un solo** extremo de recepción.

```
let (emisor, receptor) = mpsc::channel::<(usize, Resumen)>();
for (numero, parte) in lineas.chunks(tamano).enumerate() {
    let emisor = emisor.clone();           // cada productor, su extremo de envío
    let propias = parte.to_vec();
    thread::spawn(move || {
        let mut parcial = Resumen::default();
        for linea in &propias {
            parcial.agregar(&leer_linea(linea));
        }
        let _ = emisor.send((numero, parcial)); // `send` MUEVE el valor al canal
    });
}
drop(emisor);                               // sin esto, el `for` de abajo nunca termina
for (numero, parcial) in receptor {         // bloquea hasta que llega algo
    total = total.unir(parcial);
}
```

*Diagrama: **Un canal `mpsc`.** Tres hilos productores a la izquierda, cada uno con su `Sender` (clones del mismo). Cada uno analiza su trozo y llama a `send`, que mueve el `Resumen` a la cola del centro. A la derecha, el hilo principal con el único `Receiver` recibe los resúmenes en el orden en que llegan, no en el orden en que se lanzaron. Cuando los tres `Sender` desaparecen (el hilo termina o se hace `drop`), la cola se cierra y el `for` del receptor termina. En una nota: el valor enviado ya no existe para quien lo envió.* ([ver el diagrama](https://aaramirez.github.io/rust/09-concurrencia.html#09-diagrama-4))

Lo importante está en dos verbos. `send` **mueve** el valor: después de enviarlo, el hilo productor ya no puede tocarlo, porque es la regla de ownership otra vez. Y por eso no hay carrera posible: un dato nunca está en dos hilos a la vez, está en uno o en el otro. Esa es la idea que Go popularizó en una frase (no comuniques compartiendo memoria; comparte memoria comunicando) y que Rust hace cumplir con tipos. Un canal de Go (capítulo [6 de Go](https://aaramirez.github.io/go/06-canales-y-select.html)) deja que varias goroutines reciban del mismo canal; el de `std::sync::mpsc` tiene un único receptor. (Para varios consumidores, el ecosistema ofrece `crossbeam-channel` y `flume`.)

El segundo verbo es el cierre. El receptor sabe que no llegará nada más cuando **todos** los `Sender` desaparecen, y por eso el `drop(emisor)` de `main` es necesario: `main` guardó el original, y mientras exista, la cola sigue «abierta». Es una de las pocas trampas del tema: olvidarlo no es un error de compilación sino un programa que espera para siempre. También hay `sync_channel(n)`, un canal con tope de `n` mensajes: el productor que llena la cola espera, y así un productor rápido no inunda la memoria con un consumidor lento.

Pruébalo con `cargo run --example cap09_canales`, varias veces: el orden de los mensajes «llegó el trozo N» puede cambiar de una corrida a otra (depende de qué hilo termine primero) y el resumen total es siempre el mismo. Si pones en comentario la línea `drop(emisor);`, el programa imprime los tres trozos y se queda colgado (detenlo con Ctrl+C): el receptor sigue esperando porque `main` conserva un `Sender`. Y si después de `emisor.send(...)` usas `parcial.lineas`, el compilador responde `error[E0382]: borrow of moved value: parcial`: el valor ya viajó por el canal.

## Paralelismo de datos con Rayon

Los hilos a mano tienen un costo en trabajo: calcular los trozos, lanzar, esperar, juntar. Cuando lo que quieres es el patrón más común (hacer lo mismo con cada elemento de una colección, en paralelo), existe una biblioteca que lo reduce a una palabra. **Rayon** es un *crate* (la unidad de publicación de Rust, [documentación en docs.rs](https://docs.rs/rayon)) de **paralelismo de datos** (*data parallelism*: la misma operación sobre cada elemento de una colección): convierte un iterador secuencial (capítulo 7) en uno paralelo. Su README lo resume así: es ligero, facilita pasar de una computación secuencial a una paralela y **garantiza que no hay carreras de datos**. Casi siempre basta cambiar `.iter()` por `.par_iter()`.

El analizador de Gonzalo, con Rayon:

```
use rayon::prelude::*;

fn analizar_en_paralelo(texto: &str) -> Resumen {
    texto
        .par_lines()                                   // las líneas, repartidas entre los hilos
        .fold(Resumen::default, |mut parcial, linea| { // cada hilo suma en su propio Resumen
            parcial.agregar(&leer_linea(linea));
            parcial
        })
        .reduce(Resumen::default, Resumen::unir)       // y los parciales se unen
}
```

Se lee en dos tiempos. `fold` recorre las líneas de cada trozo empezando de un `Resumen::default()` propio: nadie comparte nada. `reduce` junta los parciales con `Resumen::unir`, el método de la biblioteca. Es el mismo reparto que se hizo a mano con `thread::scope`, y la misma idea de «cada hilo con su cuaderno y la suma al final», en seis líneas. Si el closure intentara tocar un dato común sin protección, el compilador lo rechazaría por las mismas reglas de `Send` y `Sync`.

*Diagrama: **Rayon reparte el registro entre hilos.** Arriba, el texto del registro (180.096 líneas) partido en trozos. En medio, cuatro hilos de la piscina; cada uno toma un trozo, lo procesa y deja un `Resumen` parcial. Una flecha naranja muestra el **robo de trabajo**: un hilo que se quedó sin trozos toma la mitad de lo que le falta a otro. Abajo, `reduce` une los parciales con `Resumen::unir` hasta quedar un solo `Resumen`. A la derecha, el número de hilos de la piscina (por omisión, uno por procesador lógico; se cambia con `RAYON_NUM_THREADS` o con `ThreadPoolBuilder`).* ([ver el diagrama](https://aaramirez.github.io/rust/09-concurrencia.html#09-diagrama-5))

Rayon mantiene una **piscina de hilos** (*thread pool*): crea los hilos una vez, por omisión uno por procesador lógico, y los reutiliza. Los hilos se reparten el trabajo con **robo de trabajo** (*work stealing*), la misma idea que usa el planificador de Go del [capítulo 5 de Go](https://aaramirez.github.io/go/05-goroutines.html): si un hilo termina su parte, toma la mitad de la de otro, y así no queda ninguno ocioso mientras otro sigue con un trozo grande. Cuántos hilos conviene usar y cuánto se gana lo explican las leyes del rendimiento paralelo en [Computación paralela, capítulo 2](https://aaramirez.github.io/computacion-paralela/02-leyes-del-rendimiento.html).

Así salió en esta máquina (8 hilos de ejecución sobre 4 núcleos físicos, Rust 1.100.1, modo *release*, el registro completo de 12 MB; solo se mide el análisis, no la lectura del disco). Son medianas de varias corridas con el computador en reposo; con otros programas trabajando salieron hasta 9 ms con 8 hilos, y los números exactos cambian en cada computador:

| Hilos de Rayon | Tiempo | Frente al secuencial |
|---|---|---|
| (la biblioteca, un hilo) | unos 25 ms | 1 vez |
| 1 | unos 27 ms | un poco peor: el reparto cuesta |
| 2 | unos 14 ms | unas 1,8 veces más rápido |
| 4 | unos 10 ms | unas 2,5 veces |
| 8 | unos 7 ms | unas 3,6 veces |

La mejora es real, pero no es proporcional: con 8 hilos no se gana 8 veces. Hay tres razones. La primera, los 8 «hilos» son 4 núcleos con dos hilos de ejecución cada uno, que comparten recursos. La segunda, hay trabajo que no se reparte: partir el texto en líneas y unir los parciales. La tercera, con 7 ms de trabajo, lanzar y esperar a los hilos ya pesa. Esa es la **ley de Amdahl** (la parte que no se reparte limita cuánto se gana, que explica el curso de computación paralela) a escala de un ejemplo. Con un registro de un mes, que dura más, se acercaría más al máximo. Y lo importante: **el resultado es idéntico** con 1, 2, 4 u 8 hilos, algo que el ejemplo comprueba con `assert_eq!`.

> **Laboratorio interactivo: El analizador en paralelo: cambia el número de hilos y mira el tiempo con Rayon**
>
> Elige cuántos hilos usa Rayon (1, 2, 4 u 8) y pulsa Iniciar para ver cómo se reparten los trozos del registro, con robo de trabajo. Los tiempos son los **medidos** con `cap09_rayon` en un computador de 4 núcleos y 8 hilos de ejecución, sobre el registro de 180.096 líneas; la animación del reparto es una simulación. Cambia el número de hilos y compara el tiempo con el secuencial. Mira también cuánto se acerca a la mejora ideal.
>
> Se usa en la página: https://aaramirez.github.io/rust/09-concurrencia.html#09-lab-2

### Práctica (en la terminal): Mide tú mismo el reparto

La primera línea genera el registro completo (unos 12 MB, siempre igual). Desde la raíz del proyecto:

```
cargo run --release --example generar
cargo run --release --example cap09_rayon
```

1. Corre la segunda línea tres veces y anota la columna «mediana» de cada fila.
2. Corre `cargo run --example cap09_rayon` (sin `--release`) y compara.
3. Abre `examples/cap09_rayon.rs`, cambia `[1, 2, 4, 8]` por `[1, 3, 6, 16]` y corre de nuevo. Si tu computador tiene menos de 16 hilos de ejecución, ¿qué pasa con la fila de 16?

**Qué observar:** en modo *release* los tiempos son de unas decenas de milisegundos y mejoran al subir los hilos, sin llegar a ser proporcionales; en modo depuración todo tarda varias veces más (el capítulo 3 explica la diferencia). Los números de tu máquina serán otros: lo que se repite es la forma, 1 hilo igual o peor que el secuencial, 2 hilos casi el doble de rápido y cada hilo adicional con menos ganancia. Los `assert_eq!` del ejemplo garantizan que el resumen no cambia.

## `async`/`await`, futuros y Tokio

Hasta aquí el trabajo era de **cálculo**: leer líneas, sumar. Para eso sirven los hilos. Otro caso es el de las tareas que **esperan**: un servidor que atiende miles de conexiones, un programa que lee varios archivos o consulta varios servicios (como el verificador de Gonzalo en Go). Lanzar un hilo por tarea desperdicia memoria (cada hilo reserva su pila, del orden de megabytes) y no escala a miles. La respuesta moderna es `async`/`await`, estable en Rust desde la versión 1.39 (7 de noviembre de 2019).

Una función `async fn` no se ejecuta al llamarla: devuelve un **futuro** (*future*), un valor que representa un trabajo que todavía no se hizo. Es la diferencia con JavaScript, donde una promesa empieza a ejecutarse en cuanto la creas: un futuro de Rust es **perezoso** y no avanza hasta que alguien lo espera con `.await` o se lo entrega a un **ejecutor** (*executor*). Un `.await` dice «aquí puedo esperar; mientras tanto, que corra otra tarea». El compilador convierte cada `async fn` en una máquina de estados (cada `.await` es un punto donde la función puede suspenderse), sin recolector ni hilo por tarea.

Y aquí viene un hecho que sorprende a quien llega de otros lenguajes: **la biblioteca estándar define los futuros y la sintaxis `async`/`await`, pero no trae un ejecutor.** Hay que elegir uno, y el más usado es **Tokio**, un *crate* con un ejecutor de varios hilos, temporizadores, red y archivos asíncronos. Es una decisión de diseño: el lenguaje no obliga a pagar por un ejecutor que no quieres (en un microcontrolador, por ejemplo). El proyecto del curso ya lo declara como dependencia de los ejemplos.

```
async fn leer_y_analizar(ruta: String) -> Result<(String, Resumen), std::io::Error> {
    let texto = tokio::fs::read_to_string(&ruta).await?; // aquí la tarea se suspende
    Ok((ruta, analizar(&texto)))
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn Error>> {
    let mut tareas = JoinSet::new();
    for ruta in rutas {
        tareas.spawn(leer_y_analizar(ruta));   // lanza una tarea y sigue
    }
    while let Some(terminada) = timeout(Duration::from_secs(5), tareas.join_next()).await? {
        let (ruta, resumen) = terminada??;     // un `?` por la tarea y otro por la lectura
        println!("{ruta}: {} líneas", resumen.lineas);
    }
    Ok(())
}
```

`#[tokio::main]` es una macro (el [capítulo 11](https://aaramirez.github.io/rust/11-unsafe-y-ffi.html) explica cómo funcionan) que crea el ejecutor y le entrega `main`. `tokio::spawn` (aquí, a través de un `JoinSet`, que agrupa las tareas) crea una **tarea** (*task*): un futuro que el ejecutor reparte entre sus hilos de trabajo, tantos como núcleos haya. Una tarea es mucho más barata que un hilo: el tutorial de Tokio dice que requiere una sola asignación de memoria y 64 bytes (más lo que guarde su estado), no megabytes de pila, así que se pueden tener decenas de miles. El doble `??` es el patrón de errores del [capítulo 8](https://aaramirez.github.io/rust/08-errores.html): el primero revisa que la tarea no haya entrado en pánico y el segundo, el `Result` de lo que la tarea hacía.

*Diagrama: **Tareas `async` y el ejecutor de Tokio.** A la izquierda, tres tareas (leer `muestra.log`, leer `danado.log` y analizar). Al centro, el ejecutor con una cola de tareas listas y un hilo que llama a `poll` sobre una de ellas. A la derecha, el sistema operativo y el disco. El hilo corre una tarea hasta su siguiente `.await`; ahí la tarea se aparta (queda «esperando el disco») y el hilo pasa a otra; cuando el disco responde, el ejecutor la vuelve a poner en la cola de listas. Debajo, la línea de tiempo con un solo hilo: las esperas de las tres tareas se superponen.* ([ver el diagrama](https://aaramirez.github.io/rust/09-concurrencia.html#09-diagrama-6))

Una regla fina que explica los errores que verás: una tarea solo cede el hilo **en sus `.await`**. Es **cooperativa**. Si una tarea hace un cálculo largo sin ningún `.await`, bloquea al hilo y todas las que comparten ese hilo esperan. Los cálculos pesados (como analizar 12 MB) no van en una tarea `async`: van en `tokio::task::spawn_blocking` o en Rayon. Es una diferencia con las goroutines de Go, que el planificador puede interrumpir aunque no haya un punto de espera (Go lo hace desde la versión 1.14 y lo cuenta el [capítulo 5 de Go](https://aaramirez.github.io/go/05-goroutines.html)); en Rust, cada punto de suspensión está escrito en el código.

El costo de esta elección es que `async` **contagia**: una función que espera tiene que ser `async` y quien la llame también, hasta `main`. Es el mismo problema que en JavaScript y Python, y la razón por la que Go, que eligió ocultar la espera, se siente más simple en servicios de red. El precio de Rust es el control: sin recolector, sin ejecutor impuesto, y con el compilador revisando que lo que cruza entre tareas es `Send`. Una tarea que lanzas con `tokio::spawn` tiene que cumplir `Send + 'static`, la misma exigencia que `thread::spawn`, y los mensajes de error son los que ya conoces. El bucle de eventos de JavaScript se explica en [JavaScript, capítulo 6](https://aaramirez.github.io/javascript/06-event-loop.html).

### Práctica (en la terminal): Tareas que esperan al disco

Desde la raíz del proyecto (la primera compilación de Tokio tarda un poco):

```
cargo run --example cap09_tokio
cargo run --example cap09_tokio -- registros/muestra.log registros/danado.log registros/no-existe.log
```

1. Corre la primera línea y mira el resumen de cada archivo y el total.
2. Corre la segunda: incluye un archivo que no existe.
3. Corre la primera varias veces y mira si el orden de las dos primeras líneas cambia.

**Qué observar:** `muestra.log` tiene 12 líneas y 0 ilegibles, y `danado.log` tiene 10 líneas y 4 ilegibles, así que el total es 22 líneas y 4 ilegibles. Las dos tareas terminan en el orden que el disco decida, que puede variar. Con un archivo inexistente el programa termina con `Error: Os { code: 2, kind: NotFound, … }` (el texto del mensaje depende de tu sistema): el error de la tarea llega a `main` por el segundo `?`.

## Los modelos de concurrencia comparados: hilos, bucle de eventos, goroutines y actores

Rust no tiene un único modelo: ofrece **hilos del sistema** con memoria compartida protegida (este capítulo), **canales** al estilo de las goroutines, **paralelismo de datos** con Rayon y **tareas `async`** con un ejecutor. Cuál conviene según el problema, y cómo se comparan con el bucle de eventos de JavaScript, las goroutines de Go y los actores de Erlang, es el tema de [Backend y APIs, capítulo 3](https://aaramirez.github.io/backend/03-concurrencia.html). Como regla de bolsillo: si esperas la red o el disco, `async`; si calculas, hilos o Rayon; si tienes un estado que muchos tocan, `Arc<Mutex<T>>` o, mejor, un canal.

> **En la práctica.** La promesa de Rayon no es solo de su documentación. En el README del proyecto, el ejemplo es una función que suma los cuadrados de una lista, y la diferencia entre la versión secuencial y la paralela es literalmente `input.iter()` frente a `input.par_iter()`. Detrás de ese cambio de una palabra, los tipos del capítulo (`Send`, `Sync`) siguen revisando cada closure. Por eso un equipo puede convertir un bucle a paralelo con confianza: si compila, y sin `unsafe` de por medio, el compilador ya descartó la carrera de datos.

## Lo que te llevas

**Si compila, en código seguro, no tiene carreras de datos: el sistema de tipos protege la concurrencia.** El problema de Gonzalo era repartir las 180.096 líneas entre los hilos de su computador sin que dos hilos pisen el mismo dato. Rust lo resuelve con las reglas que ya conocías: un closure `move` se lleva sus datos, y `thread::spawn` pide `Send + 'static`; `Send` y `Sync` son marcas que el compilador pone solo y que dejan fuera a `Rc` y `RefCell`; un dato compartido va dentro de un `Arc<Mutex<T>>` y no se toca sin su candado, mientras que un dato enviado por un canal se **mueve** y deja de ser del que lo envió. Rayon reparte el registro entre los hilos y lo hace en unos 7 ms en lugar de unos 25. Para esperar, `async`/`await` con Tokio ofrece tareas baratas, con la regla de que ceden solo en sus `.await`. Rust impide las carreras de datos; no impide los interbloqueos ni los errores de lógica. El siguiente paso es llevar el mismo programa al navegador: el [capítulo 10, WebAssembly](https://aaramirez.github.io/rust/10-webassembly.html).

## Pruébate

### Pruébate

- **¿Qué es una carrera de datos y por qué es difícil de encontrar?**
  Respuesta: Dos hilos acceden a la misma memoria a la vez, al menos uno escribe y nada los ordena. El resultado depende del orden en que se intercalen y cambia de una corrida a otra, así que el error aparece a veces y casi nunca cuando se busca.
- **¿Por qué `thread::spawn(|| contador += 1)` no compila y con `move` sí?**
  Respuesta: Sin `move`, el closure toma prestado `contador`, y el hilo podría vivir más que la función que lo creó. Con `move` el closure se lleva el valor. Pero si es un entero, se copia: cada hilo trabaja con su propia copia y el total de `main` no cambia.
- **¿Qué significan `Send` y `Sync`?**
  Respuesta: `Send`: el valor se puede mover a otro hilo. `Sync`: una referencia compartida `&T` se puede usar desde varios hilos a la vez. El compilador los asigna solo a cada tipo y `thread::spawn` exige `Send`.
- **¿Por qué `Rc` no se puede usar entre hilos y `Arc` sí?**
  Respuesta: Porque el contador de `Rc` se cambia sin protección y dos hilos lo dejarían mal. `Arc` usa operaciones atómicas para el contador, con un pequeño costo.
- **¿Para qué sirve el `Arc` si ya tienes un `Mutex`?**
  Respuesta: El `Mutex` protege el acceso, pero alguien tiene que ser dueño de él. `Arc` deja que varios hilos sean dueños del mismo `Mutex`, y lo libera cuando el último termina.
- **¿Por qué `main` hace `drop(emisor)` antes de recibir del canal?**
  Respuesta: Porque el receptor solo termina cuando todos los `Sender` desaparecen, y `main` conserva el original. Sin el `drop`, el bucle de recepción espera para siempre.
- **¿Qué impide Rust y qué no impide en concurrencia?**
  Respuesta: Impide las carreras de datos. No impide los interbloqueos (dos hilos que se esperan para siempre), ni los errores de lógica, ni que un orden de ejecución produzca un resultado distinto al que querías.
- **¿Cuándo usarías Rayon y cuándo Tokio?**
  Respuesta: Rayon, para repartir un cálculo entre núcleos (analizar millones de líneas). Tokio, para muchas tareas que esperan la red o el disco (un servidor, varias consultas). Un cálculo pesado dentro de una tarea `async` bloquea al hilo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué orden de memoria (`Ordering::Relaxed`, `Acquire`, `Release`, `SeqCst`) hay que elegir al usar un atómico y qué cambia entre ellos?
   Pista: busca «Rust atomics and locks» de Mara Bos y la página de `std::sync::atomic::Ordering`.
2. ¿Qué es `Pin` y por qué los futuros lo necesitan?
   Pista: busca «Rust async book pin».
3. ¿Cómo funciona el robo de trabajo de Rayon por dentro y qué es `rayon::join`?
   Pista: busca la entrada de blog de Niko Matsakis sobre Rayon de 2015.
4. ¿Qué hace `tokio::task::spawn_blocking` y en qué hilos corre?
   Pista: busca «spawn_blocking» en la documentación de Tokio.
5. Además de canales con varios consumidores, ¿qué ofrece `crossbeam` que la biblioteca estándar no tiene (por ejemplo `crossbeam-epoch` o `scope`)?
   Pista: busca «crossbeam-epoch» y «crossbeam-utils» en docs.rs.
6. ¿Qué herramientas detectan interbloqueos y carreras en programas Rust con `unsafe`?
   Pista: busca «Miri» y «loom» (el verificador de modelos de concurrencia de Tokio).

## Para saber más

### Para saber más

- [El libro de Rust: concurrencia sin miedo](https://doc.rust-lang.org/book/ch16-00-concurrency.html) · hilos, canales, Mutex, Arc, Send y Sync, en inglés
- [El Rustonomicon: Send y Sync](https://doc.rust-lang.org/nomicon/send-and-sync.html) · las dos propiedades por dentro, en inglés
- [Fearless Concurrency (2015)](https://blog.rust-lang.org/2015/04/10/Fearless-Concurrency.html) · la entrada del blog de Rust que dio nombre a la idea, en inglés
- [Rayon: la documentación](https://docs.rs/rayon/latest/rayon/) · iteradores paralelos y la piscina de hilos, en inglés
- [Tutorial de Tokio](https://tokio.rs/tokio/tutorial) · tareas, canales y select!, en inglés
- [El libro de async de Rust](https://rust-lang.github.io/async-book/) · futuros, Pin y ejecutores, en inglés
- [async/await estable en Rust 1.39](https://blog.rust-lang.org/2019/11/07/Async-await-stable.html) · el anuncio del 7 de noviembre de 2019, en inglés

---

# Rust en la web: WebAssembly

*Gonzalo Zambrano terminó el analizador de registros, pero sus compañeros de soporte no tienen Rust instalado ni quieren tenerlo: solo quieren abrir una página, soltar el archivo del incidente y ver el resumen. WebAssembly lo hace posible: un formato binario que el navegador valida y compila a código de máquina, y al que Rust sabe compilar sin recolector de basura y sin tiempo de ejecución. En este capítulo compilas el mismo analizador a un módulo de 20.322 bytes, lo llamas desde JavaScript, lo corres dentro de la página y lo mides contra una versión escrita en JavaScript, para saber cuándo vale la pena y cuándo no.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/rust/10-webassembly.html.

## Qué es WebAssembly: una máquina virtual de pila dentro del navegador

El analizador de Gonzalo Zambrano ya resume los 180.096 registros de la noche del incidente INC-118 (el de Black Friday, con 14.100 peticiones malas) en una fracción de segundo. Pero lo corre un ingeniero con Rust instalado. El equipo de soporte, que también quiere mirar el registro, abre el navegador y nada más. La pregunta de este capítulo es si el mismo código de Rust, el que ya compila y pasa sus pruebas, puede correr dentro de una página web.

> **Imagínalo así.** Imagina una oficina sin puertas, con una sola ventanilla. Quien está afuera solo puede pasar papelitos con números; quien está adentro trabaja en su propio escritorio, con sus propias carpetas, y no puede asomarse a ninguna otra oficina. Para pedirle algo, afuera escriben los datos en una carpeta que la oficina les presta, anotan en qué estante la dejaron y pasan por la ventanilla solo ese número. Adentro leen la carpeta, trabajan y devuelven números por la misma ventanilla. **WebAssembly** es esa oficina: un programa que vive aislado y solo se comunica con el exterior por una ventanilla de números.

**WebAssembly** (*WebAssembly*, abreviado **Wasm**: «ensamblador web») es un formato de código binario para una **máquina virtual de pila** (*stack-based virtual machine*: una máquina imaginaria que hace sus cuentas con una pila de valores, como una calculadora de las de notación polaca). No es un lenguaje que escribas a mano: es el *destino* al que otros lenguajes, entre ellos Rust, C, C++ y Go, se compilan. El navegador recibe el archivo `.wasm`, lo **valida** (comprueba, antes de correr nada, que cada instrucción recibe operandos del tipo correcto), lo compila a código de máquina de tu procesador y lo ejecuta. Cómo es el formato por dentro (las secciones, los tipos, el control estructurado y la validación) está en [Compiladores, capítulo 11](https://aaramirez.github.io/compiladores/11-webassembly.html); aquí basta con tres ideas.

1. **Un módulo** (*module*) es el archivo `.wasm`: una lista de funciones, una memoria y lo que importa y exporta. Se **instancia** (*instantiate*): el navegador crea una copia viva, con su propia memoria.
2. **En la primera versión del estándar solo hay cuatro tipos de números**: enteros de 32 y 64 bits (`i32`, `i64`) y decimales de 32 y 64 bits (`f32`, `f64`). Las versiones posteriores sumaron vectores (`v128`) y referencias, pero este módulo solo usa números. Un texto, una lista o un `struct` no existen en la frontera: hay que convertirlos en números y en bytes.
3. **La memoria es un solo arreglo de bytes**, la **memoria lineal** (*linear memory*), que el módulo lee y escribe por su dirección y que el exterior también puede ver. Es lo único que el módulo puede tocar; lo demás, solo si el anfitrión se lo da.

Ese aislamiento hace que sea seguro correr un `.wasm` de cualquiera: es una **caja de arena** (*sandbox*). Un módulo no puede leer tus archivos, abrir conexiones ni cambiar la página a menos que el anfitrión (*host*: el programa que lo carga, aquí el navegador) le entregue una función para hacerlo. El módulo del analizador, de hecho, no pide nada: no importa ninguna función.

*Diagrama: **Del código Rust a la página.** A la izquierda, el código Rust (la biblioteca `analizador` y `wasm/src/lib.rs`, con funciones `extern "C"`). `cargo build` con el destino `wasm32-unknown-unknown` lo compila a un `.wasm` de 20.322 bytes, que el navegador baja con `fetch`. Dentro del navegador hay dos mundos separados por una **frontera** por la que solo pasan números: JavaScript, que llama a `reservar`, `analizar_texto` y `campo`, y la instancia del módulo, con su memoria lineal. JavaScript puede cambiar la página (el **DOM**, *Document Object Model*: el árbol de elementos que la forma); el módulo no puede tocarla directamente.* ([ver el diagrama](https://aaramirez.github.io/rust/10-webassembly.html#10-diagrama-1))

Dos aclaraciones que evitan confusiones. Wasm no es «Rust para la web»: es un formato que muchos lenguajes producen, y Rust es solo uno, aunque de los que mejor encajan porque no necesita **recolector de basura** (*garbage collector*) ni un tiempo de ejecución grande que viaje dentro del archivo. Y Wasm no reemplaza a JavaScript: lo acompaña. JavaScript sigue siendo quien carga el módulo, toca la página y atiende los clics.

## De asm.js (2013) a WebAssembly (2017)

La idea de correr código compilado en el navegador es anterior. En 2013, Mozilla propuso **asm.js**: un subconjunto de JavaScript, escrito de tal forma que los motores podían reconocerlo y compilarlo casi como código nativo. Servía, pero tenía un costo que se hizo evidente: había que bajar y *analizar* un JavaScript enorme, y en un teléfono ese análisis se volvía el cuello de botella. El 17 de junio de 2015, Brendan Eich, el creador de JavaScript, anunció que empezaba el trabajo entre navegadores para un formato binario más compacto y rápido de analizar: WebAssembly, con el sufijo `.wasm`.

Según la tabla de compatibilidad de MDN (*Mozilla Developer Network*, la documentación web de Mozilla), Firefox 52 y Chrome 57 lo activaron en marzo de 2017; Safari 11 y Edge 16 siguieron ese otoño. En noviembre de 2017, los grupos de los cuatro motores acordaron que el diseño inicial (el **MVP**, *minimum viable product*: la versión mínima útil) estaba completo. El 5 de diciembre de 2019, el W3C (*World Wide Web Consortium*, el organismo de estándares de la web) publicó WebAssembly 1.0 como Recomendación. El estándar sigue avanzando: el 17 de septiembre de 2025 se anunció la versión 3.0, con memorias de 64 bits, memorias múltiples y recolección de basura administrada por el motor, entre otras cosas.

*Diagrama: **Línea de tiempo de WebAssembly.** De izquierda a derecha, con azul para el estándar y los navegadores, verde para WASI (Wasm fuera del navegador) y ámbar para el mundo de Rust: asm.js (2013), el anuncio (17-6-2015), Firefox 52 y Chrome 57 (marzo de 2017), los cuatro motores (noviembre de 2017), Wasm 1.0 como Recomendación (5-12-2019), WASI 0.2 (2024), el cierre de la organización `rustwasm` y Wasm 3.0 (2025) y WASI 0.3 (junio de 2026).* ([ver el diagrama](https://aaramirez.github.io/rust/10-webassembly.html#10-diagrama-2))

Rust llegó pronto: en 2018 se creó un grupo de trabajo oficial de Rust y WebAssembly, y de él salieron las herramientas que verás en la sección siguiente. Ese grupo se archivó en 2024 por inactividad, y en 2025 se anunció el cierre de la organización `rustwasm` de GitHub; las herramientas que siguen vivas, `wasm-bindgen` y `wasm-pack`, se mudaron a una organización propia. Es una buena advertencia general sobre este ecosistema: cambia rápido, y una guía de 2019 puede mandarte a un sitio que ya no se mantiene.

## De Rust a Wasm: el destino `wasm32-unknown-unknown`, `wasm-bindgen` y `wasm-pack`

Compilar a Wasm es compilar para otra «plataforma», igual que compilarías para otro sistema operativo: eliges un **destino** (*target*). El destino mínimo se llama `wasm32-unknown-unknown`: procesador de Wasm de 32 bits, sin fabricante y sin sistema operativo. Se agrega con `rustup` (el cap. 3 explica esa herramienta) y se usa con `cargo build --target`. Hay que saber qué trae y qué no. Según la documentación de `rustc`, la biblioteca estándar existe, pero casi todo lo que necesita un sistema operativo no funciona: `println!` no hace nada, `std::fs` siempre devuelve errores y `std::thread::spawn` entra en pánico (por eso el Rayon del [capítulo 9](https://aaramirez.github.io/rust/09-concurrencia.html) no sirve tal cual aquí). Sí funcionan `core`, `alloc` y las partes de `std` que solo calculan, sin pedirle nada al sistema: números, cadenas, `Vec`, `HashMap` (que vive en `std`, no en `alloc`), iteradores y todo el sistema de tipos. Es exactamente lo que necesita el analizador, que solo recibe texto y devuelve cifras.

El paquete `wasm/` del proyecto es el puente. Tiene su propio `Cargo.toml`, con una línea nueva:

```
[lib]
crate-type = ["cdylib"]

[dependencies]
analizador = { path = ".." }

[profile.release]
opt-level = "s"
lto = true
codegen-units = 1
panic = "abort"
strip = true
```

`crate-type = ["cdylib"]` pide una biblioteca dinámica «para otros lenguajes», que en este destino es el `.wasm`. El perfil `release` busca un archivo **pequeño**, porque el navegador lo descarga entero antes de ejecutarlo: `opt-level = "s"` optimiza el tamaño, `lto` (*link-time optimization*, optimización al enlazar) elimina lo que no se usa, `panic = "abort"` evita llevar la maquinaria de desenrollar la pila y `strip` quita los nombres de depuración. Sin esas líneas, el mismo módulo en *release* pesa **1.605.643 bytes**, y en modo depuración, **2.017.350**; con ellas, **20.322 bytes**: unas 100 veces menos que en depuración y unas 80 veces menos que el *release* sin ajustar.

### Práctica (en la terminal): Compila el analizador a WebAssembly y mide el módulo

Necesitas Rust (el [capítulo 3](https://aaramirez.github.io/rust/03-herramientas.html) explica cómo instalarlo) y el proyecto `analizador-rs`. Desde su carpeta:

```
rustup target add wasm32-unknown-unknown
cd wasm
cargo build --release --target wasm32-unknown-unknown
cargo build --target wasm32-unknown-unknown
```

Mira el tamaño de los dos archivos que quedan en `target/wasm32-unknown-unknown/`, el de `release/` y el de `debug/`, llamados `analizador_wasm.wasm`:

```
# Windows (PowerShell)
Get-ChildItem target\wasm32-unknown-unknown -Recurse -Filter analizador_wasm.wasm | Select-Object FullName, Length

# macOS y Linux
ls -l target/wasm32-unknown-unknown/release/analizador_wasm.wasm target/wasm32-unknown-unknown/debug/analizador_wasm.wasm
```

Después abre `wasm/Cargo.toml`, cambia `opt-level = "s"` por `opt-level = "z"` y compila otra vez en *release*.

**Qué observar:** el módulo de *release* mide 20.322 bytes y el de depuración, 2.017.350 (el mismo tamaño en cualquier máquina con la misma versión de Rust; los bytes exactos pueden diferir, porque el archivo incrusta rutas como `src\lib.rs`). Si quitas del `Cargo.toml` las líneas del perfil `release` y compilas otra vez en *release*, el módulo pasa a 1.605.643 bytes. Con `"z"` el resultado es un poco mayor, 20.692 bytes: `"s"` y `"z"` optimizan el tamaño con distinta agresividad y a veces ganan o pierden poco, así que conviene medir. Fíjate también en que `cargo` no descargó nada de crates.io: `analizador-wasm` solo depende de la biblioteca del proyecto.

Para que JavaScript pueda llamar al módulo, las funciones se exportan con `extern "C"` (la convención de llamadas de C, que Wasm usa como lingua franca) y `#[unsafe(no_mangle)]` (que mantiene el nombre tal cual, para que JavaScript lo encuentre). Con este camino «a mano» tú escribes el pegamento. Hay dos herramientas que lo escriben por ti.

**`wasm-bindgen`** (*wasm-bindgen*, «enlace entre Wasm y JavaScript») es una biblioteca y una herramienta de línea de comandos. Anotas tu función con `#[wasm_bindgen]` y ella genera el **código pegamento** (*glue code*): un archivo `.js` que convierte un `&str` o un `String` en bytes en la memoria y de vuelta, y un `.d.ts` con los tipos para TypeScript. Con ella el analizador se escribiría así (sin ejecutar aquí, solo para que veas la diferencia):

```
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
pub fn analizar(texto: &str) -> String {
    analizador::analizar(texto).to_string()
}
```

**`wasm-pack`** (*wasm-pack*) es el director de orquesta: un solo comando, `wasm-pack build --target web`, ejecuta `cargo`, luego `wasm-bindgen` y deja una carpeta `pkg/` con el `.wasm`, el `.js`, el `.d.ts` y un `package.json`, lista para publicarse en npm (el registro de paquetes de JavaScript) o importarse desde un empaquetador. En octubre de 2026, según crates.io, las versiones eran `wasm-bindgen` 0.2.130 y `wasm-pack` 0.15.1, y ambas viven hoy en la organización `wasm-bindgen` de GitHub.

*Diagrama: **Tres caminos de Rust a WebAssembly.** Fila 1, a mano (la que usa el proyecto): Rust con `extern "C"`, `cargo build` con el destino Wasm, el `.wasm` y un JavaScript escrito a mano que reserva, copia y lee los números. Fila 2, con `wasm-bindgen`: la anotación `#[wasm_bindgen]`, un `.wasm` crudo y la herramienta que genera el `.wasm` final junto con el `.js` y el `.d.ts`. Fila 3, con `wasm-pack`: un comando que encadena `cargo`, `wasm-bindgen` y `wasm-opt` y deja `pkg/`, listo para npm o un empaquetador.* ([ver el diagrama](https://aaramirez.github.io/rust/10-webassembly.html#10-diagrama-3))

El curso va por el camino a mano porque deja ver qué pasa de verdad en la frontera. Las herramientas no lo cambian: lo esconden. Y cuando las uses, aparecerá la misma pregunta que ahora: ¿cuántas veces y con cuántos datos cruzas la ventanilla?

### Práctica (en el navegador): Mira el WebAssembly que genera Rust en Compiler Explorer

No instalas nada. Abre [godbolt.org](https://godbolt.org/), elige el lenguaje **Rust** y un compilador `rustc` reciente (1.85 o más). En la casilla de opciones del compilador escribe `-C opt-level=3 --target wasm32-unknown-unknown --crate-type=cdylib --edition 2024` y pega:

```
#[unsafe(no_mangle)]
pub extern "C" fn suma(a: i32, b: i32) -> i32 {
    a + b
}

#[unsafe(no_mangle)]
pub extern "C" fn suma_hasta(n: u32) -> u32 {
    let mut total = 0;
    for i in 1..=n {
        total += i;
    }
    total
}
```

A la derecha verás el ensamblador que genera para Wasm **LLVM** (*Low Level Virtual Machine*, el motor de compilación que Rust comparte con C y C++), muy parecido al texto de WebAssembly (**WAT**, *WebAssembly Text format*). Busca `suma` y después `suma_hasta`. Cambia `opt-level=3` por `opt-level=0` y mira otra vez las dos.

**Qué observar:** con `opt-level=3`, `suma` son cuatro instrucciones de la máquina de pila: `local.get 1`, `local.get 0`, `i32.add` y el fin de la función, sin direcciones ni registros, y de `suma_hasta` no queda ningún `loop`: el compilador reemplazó el bucle completo por una fórmula. Con `opt-level=0`, `suma` crece a unas 20 líneas (la comprobación de desbordamiento de la suma, que termina en una llamada a `panic_const_add_overflow`) y `suma_hasta` es largo y usa `block`, `loop` y `br_if`, las estructuras de control de Wasm (en lugar de saltos libres). Rust no «traduce» tu código: lo optimiza con LLVM y recién entonces lo baja a Wasm.

## Hablar con JavaScript y con el DOM

Ahora, el problema real: el analizador recibe un `&str`, y a la frontera solo cruzan números. La solución es la oficina de la analogía: JavaScript pide un bloque de memoria al módulo, escribe allí los bytes del texto y le pasa dos números, la **dirección** y el **largo**. El módulo exporta cinco funciones en `wasm/src/lib.rs`: `reservar`, `liberar`, `analizar_texto`, `campo` y `contar_primos` (el cálculo del laboratorio 2). Las que mueven el texto son estas:

```
#[unsafe(no_mangle)]
pub extern "C" fn reservar(n: usize) -> *mut u8 {
    Box::into_raw(vec![0u8; n].into_boxed_slice()).cast::<u8>()
}

#[unsafe(no_mangle)]
pub unsafe extern "C" fn analizar_texto(dir: *const u8, n: usize) -> u32 {
    // SEGURIDAD: `dir` y `n` describen un bloque que dio `reservar`, ya inicializado
    let bytes = unsafe { std::slice::from_raw_parts(dir, n) };
    let Ok(texto) = std::str::from_utf8(bytes) else { return 0 };
    let resumen = analizar(texto); // la misma función del cap. 4 al 8
    /* … se guarda en ULTIMO … */
    1
}

#[unsafe(no_mangle)]
pub extern "C" fn campo(i: u32) -> f64 { /* 0 líneas, 1 peticiones … 10 promedio, 11 la más lenta */ }
```

(`liberar` devuelve el bloque.) Hay `unsafe` porque una dirección que llega de afuera es un puntero crudo, algo que Rust no puede verificar (y `from_utf8` comprueba que los bytes sean texto válido en **UTF-8**, *Unicode Transformation Format de 8 bits*, la forma estándar de guardar texto como bytes): el [capítulo 11](https://aaramirez.github.io/rust/11-unsafe-y-ffi.html) explica cómo se encierra eso con un comentario `// SEGURIDAD:` y una interfaz pequeña. Fíjate en que `analizar` es **la misma función** de siempre: el módulo no tiene una versión «para la web» del análisis.

Del lado de JavaScript, el pegamento son unas diez líneas:

```
const { instance } = await WebAssembly.instantiate(bytes, {});   // el segundo argumento: lo que el módulo importa (nada)
const w = instance.exports;

function analizar(texto) {
  const datos = new TextEncoder().encode(texto);                 // la cadena de JavaScript a bytes UTF-8
  const dir = w.reservar(datos.length);                          // el módulo reserva el bloque en SU memoria
  new Uint8Array(w.memory.buffer, dir, datos.length).set(datos); // JavaScript escribe los bytes allí
  w.analizar_texto(dir, datos.length);                           // el módulo analiza: recibe dos números
  w.liberar(dir, datos.length);                                  // se devuelve el bloque
  return [0, 1, 2, 3].map((i) => w.campo(i));                    // y se leen los resultados
}
```

*Diagrama: **La frontera solo deja pasar números, así que el texto viaja por la memoria.** Arriba a la izquierda, JavaScript convierte la cadena en 870 bytes (las 12 líneas de `muestra.log`). A la derecha, la memoria lineal del módulo, de 18 páginas de 64 KiB (*kibibytes*: 1 KiB son 1.024 bytes, así que una página son 65.536 bytes) y 1.179.648 bytes en total, con un bloque de 870 bytes en la dirección 1.114.120. Debajo, los cinco pasos: `reservar` devuelve la dirección, JavaScript escribe los bytes, `analizar_texto` recibe dirección y largo, `campo` devuelve cada cifra y `liberar` devuelve el bloque.* ([ver el diagrama](https://aaramirez.github.io/rust/10-webassembly.html#10-diagrama-4))

Hay un detalle que muerde a todos la primera vez. `w.memory.buffer` es una vista de la memoria en un momento dado: si el módulo la **hace crecer** (`memory.grow`, lo que ocurre cuando `reservar` necesita más espacio), el navegador deja inválida la vista anterior y entrega otra. Por eso el código lee `memory.buffer` *después* de llamar a `reservar`. Y la memoria de Wasm solo crece: aunque `liberar` devuelva el bloque al módulo, el navegador no recupera las páginas. El laboratorio lo muestra con el registro de la noche completa.

> **Laboratorio interactivo: El analizador de registros compilado a Wasm, corriendo en la página: elige un registro o suelta un archivo y mira el resultado**
>
> El `.wasm` de este laboratorio es el real: se compiló de `wasm/` con Rust 1.100.1 y está incrustado en la página en base64 (20.322 bytes), así que funciona sin red. Elige `muestra.log`, `danado.log` o la noche de INC-118 (180.096 líneas, que la página genera con el mismo generador de `examples/generar.rs`), o suelta un archivo tuyo de texto: no sale de tu computadora. Mira el resumen que calcula el módulo, la franja de memoria donde JavaScript escribió el texto, cuánto cuesta copiarlo y cuánto crece la memoria. Para las tres opciones fijas, la página compara con lo que imprime `cargo run --example analizar`.
>
> Se usa en la página: https://aaramirez.github.io/rust/10-webassembly.html#10-lab-1

**Y el DOM.** El DOM es de JavaScript. Un módulo de Wasm no puede cambiar un `<div>` por sí mismo: tiene que pedírselo a JavaScript por una función **importada** o devolverle datos para que él los escriba, como hace `index.html`. `wasm-bindgen` y las bibliotecas `web-sys` y `js-sys` generan esas importaciones para que desde Rust parezca que llamas al DOM directamente, pero detrás hay una llamada a JavaScript, con su costo. De ahí viene la regla de oro de la sección siguiente: Wasm brilla cuando hace mucho trabajo por cada cruce de la frontera, no cuando cruza mil veces para hacer poco.

### Práctica (en la terminal): Sirve la página del proyecto y mira el módulo desde las herramientas de desarrollo

Con `analizador_wasm.wasm` compilado en la práctica de compilar el módulo (la de `cargo build --release --target wasm32-unknown-unknown`), desde la carpeta `analizador-rs`:

```
# Windows (PowerShell)
Copy-Item wasm\target\wasm32-unknown-unknown\release\analizador_wasm.wasm web\analizador.wasm

# macOS y Linux
cp wasm/target/wasm32-unknown-unknown/release/analizador_wasm.wasm web/analizador.wasm
```

```
# Windows (PowerShell)
cd web
python -m http.server 8000

# macOS y Linux
cd web
python3 -m http.server 8000
```

(En Windows, si `python` no se reconoce, prueba `py -m http.server 8000`.) Abre `http://localhost:8000/` (no sirve abrir el archivo con doble clic: el navegador no carga `.wasm` desde `file://`), pulsa «Usar la muestra de 12 líneas», abre las herramientas de desarrollo (F12), mira la pestaña **Red** (*Network*) y recarga. Después, en la **Consola**, pega:

```
WebAssembly.Module.exports(await WebAssembly.compile(await (await fetch('analizador.wasm')).arrayBuffer()))
```

Detén el servidor con Ctrl+C.

**Qué observar:** el resumen es idéntico al de `cargo run --example analizar`: 12 líneas, 10 peticiones, promedio 432.2 ms, más lenta 2003 ms. En la pestaña Red, `analizador.wasm` baja como 20 KB de tipo `wasm`. La consola lista seis exportaciones: las cinco funciones (`reservar`, `liberar`, `analizar_texto`, `campo` y `contar_primos`) y `memory` (la memoria lineal también se exporta, y por eso JavaScript puede escribir en ella). Cambia `.exports` por `.imports`: la lista sale vacía, el módulo no le pide nada a JavaScript.

## Cuándo conviene: cálculo pesado, imágenes, juegos, código existente

WebAssembly suele presentarse como «velocidad casi nativa». Es cierto con matices, y el laboratorio siguiente existe para que los midas en tu máquina. Dos versiones de cada función, en JavaScript y en Wasm, hacen lo mismo y dan el mismo resultado: contar primos por división de prueba (un cálculo numérico puro) y analizar el registro (que mueve texto).

> **Laboratorio interactivo: La misma función en JavaScript y en Wasm, con el tiempo de cada una**
>
> Elige qué función comparar (`contar_primos`, un cálculo numérico, o `analizar`, el analizador sobre un registro de texto), el tamaño del trabajo y cuántas corridas, y pulsa Medir. La página corre las dos versiones en tu navegador, una tras otra, con `performance.now()`, comprueba que dan el mismo resultado y dibuja la mediana de cada una; en la versión de texto, la barra de Wasm incluye el tiempo de copiar el texto a su memoria. Los tiempos dependen de tu máquina y de tu navegador, así que no hay una respuesta única: prueba los dos tamaños extremos y varias corridas.
>
> Mide tu navegador y tu máquina, en vivo: nadie puede decirte el resultado de antemano. El módulo es el mismo `.wasm` de 20.322 bytes del laboratorio anterior.
>
> Se usa en la página: https://aaramirez.github.io/rust/10-webassembly.html#10-lab-2

Cada máquina da cifras distintas, pero el patrón se repite. En el equipo donde se escribió el capítulo (4 núcleos físicos y 8 hilos, con V8, el motor de JavaScript de Chrome, ejecutado desde Node, un programa que corre JavaScript fuera del navegador), contar los primos hasta 2.000.000 tardó **unos 300 ms** en JavaScript, **unos 210 ms** en Wasm y **unos 300 ms** en código nativo de Rust compilado en *release*: tres números del mismo orden. Un motor moderno de JavaScript compila el código caliente a código de máquina, así que en un cálculo numérico simple la ventaja de Wasm es moderada. Analizar los 180.096 registros fue otra historia: unos 200 ms en JavaScript frente a **unos 30 a 45 ms** en Wasm, más **unos 30 ms** de copiar los 12 MB a la memoria del módulo: en Node, unas 3 veces más rápido contando la copia. La diferencia viene de que Rust no crea objetos intermedios (las `&str` son vistas del texto original, como vio el [capítulo 5](https://aaramirez.github.io/rust/05-prestamos-y-lifetimes.html)) y no hay recolector que limpiar. Y el costo de la copia es el precio de la frontera. En Chrome, en la misma máquina, el laboratorio dio resultados parecidos: Wasm unas 1,9 veces más rápido en los primos hasta 1.000.000 y unas 1,9 veces más rápido en el registro completo contando la copia (unas 4 veces sin contarla).

Con eso se entiende cuándo conviene:

- **Cálculo pesado**: simulaciones, compresión, criptografía, análisis de datos grandes. Mucho trabajo por cada cruce de la frontera.
- **Imágenes, audio y video**: filtros y códecs. [Squoosh](https://github.com/GoogleChromeLabs/squoosh), la aplicación de Google para comprimir imágenes en el navegador, usa códecs escritos en C, C++ y Rust compilados a Wasm.
- **Juegos y motores 3D**: motores que ya existen en C++ y que se llevan al navegador.
- **Código existente**: la mejor razón de todas. Los creadores de Figma publicaron en 2017 que pasar su motor, escrito en C++, de asm.js a WebAssembly dividió por tres el tiempo de carga; Adobe llevó Photoshop al navegador, con Emscripten (la herramienta que compila C y C++ a Wasm) y Wasm; y el proyecto SQLite publica una compilación oficial de su base de datos a Wasm.

Y cuándo **no**: si el cuello de botella es la red, la base de datos o el DOM, Wasm no ayuda; si cada llamada hace poco y cruza la frontera miles de veces, el cruce se come la ganancia; y si el JavaScript ya alcanza, el módulo agrega una herramienta de construcción, un archivo más y un lenguaje más sin ganar nada. Mide primero.

*Diagrama: **¿Pasar una parte a Wasm? Tres preguntas.** Primero: ¿lo lento es un cálculo y no la red ni el DOM? Si no, JavaScript basta. Segundo: ¿cada llamada hace mucho trabajo y cruza pocas veces la frontera? Si no, agrupa el trabajo en lotes. Tercero: ¿ya tienes el código en Rust, C o C++, o lo quieres igual en el servidor y el navegador? Si no, mide primero. Si sí, lleva esa parte a Wasm. A la derecha, los lugares donde ayuda: cálculo pesado, imágenes y video, juegos y código existente.* ([ver el diagrama](https://aaramirez.github.io/rust/10-webassembly.html#10-diagrama-5))

> **En la práctica.** Casi ninguna aplicación grande está escrita «toda en Wasm». Lo habitual es lo que hace el analizador de Gonzalo: la interfaz, los clics y la red siguen en JavaScript, y se compila a Wasm el **núcleo** que hace el trabajo difícil, a menudo una biblioteca que ya existía. El editor de diseño Figma es un ejemplo público: su motor de dibujo es C++ compilado a Wasm, y la interfaz alrededor es web normal.

## Wasm fuera del navegador: WASI y el modelo de componentes

Un módulo Wasm es un programa portátil y aislado; nada lo ata al navegador. **WASI** (*WebAssembly System Interface*, interfaz de sistema para WebAssembly) define cómo un módulo habla con el mundo fuera de la web: archivos, reloj, números al azar, red. El mismo principio de la ventanilla vale aquí: el módulo solo puede abrir lo que el anfitrión (un **entorno de ejecución** o *runtime*, como Wasmtime, Wasmer o WasmEdge) le conceda. Eso lo hace atractivo para **plugins** (extender un programa con código de terceros sin confiarle el equipo), funciones de borde (*edge functions*: programas pequeños que corren en servidores cercanos al usuario) y servicios pequeños.

Hay tres hitos publicados: WASI 0.1, 0.2 y 0.3; el 0.3 agrega **async** nativo. Para Rust, el destino se llama `wasm32-wasip1` (antes `wasm32-wasi`) para el 0.1, `wasm32-wasip2` para el 0.2, que produce un **componente** (*component*), y `wasm32-wasip3` para el 0.3, que en Rust 1.100.1 es un destino de nivel 2 (*Tier 2*: se compila y se distribuye con `rustup`, con menos pruebas que los de nivel 1). El **modelo de componentes** (*component model*) define módulos con interfaces tipadas, escritas en un lenguaje llamado **WIT** (*WebAssembly Interface Types*, «tipos de interfaz»), de modo que piezas hechas en lenguajes distintos se conecten sin pasar por HTTP (*Hypertext Transfer Protocol*, el protocolo de la web) ni por texto. Es el trabajo más activo del ecosistema, y por lo mismo cambia rápido: antes de usarlo, revisa la documentación actual.

*Diagrama: **Un mismo Rust, tres destinos.** El código se compila con `wasm32-unknown-unknown` para el navegador (la **API** de JavaScript, *Application Programming Interface*: sin archivos ni red propios), con `wasm32-wasip1` para un entorno WASI (archivos, reloj y red solo si el anfitrión los concede) o con `wasm32-wasip2` o `wasm32-wasip3` para un componente (WASI 0.2 y 0.3; interfaces WIT entre piezas de distintos lenguajes). Los tres usan el mismo formato `.wasm`.* ([ver el diagrama](https://aaramirez.github.io/rust/10-webassembly.html#10-diagrama-6))

## Axum y los servidores en Rust

Rust también se usa del otro lado de la página, en el servidor. Axum, el *framework* (un armazón de código ya hecho sobre el que se construye una aplicación) más usado para escribir servicios web en Rust, y la comparación con los de otros lenguajes están en [Backend y APIs, capítulo 8](https://aaramirez.github.io/backend/08-frameworks.html). La web como plataforma (JavaScript, el DOM, los módulos) tiene su propio curso: [Aplicaciones web](https://aaramirez.github.io/aplicaciones-web/temario.html).

## Lo que te llevas

**Llevar código compilado al navegador por las partes que lo necesitan, no por toda la aplicación.** Gonzalo quería que su equipo mirara el registro del incidente sin instalar Rust. Compiló el mismo `analizador`, sin cambiarle una línea, a un `.wasm` de 20.322 bytes con `cargo build --release --target wasm32-unknown-unknown`, y lo llamó desde una página: JavaScript reserva un bloque en la memoria del módulo, escribe allí el texto y pasa dos números, la dirección y el largo. La **frontera** solo deja pasar números, y cada cruce cuesta; por eso Wasm gana cuando hace mucho trabajo por llamada (el análisis de 180.096 líneas, en Chrome, unas dos veces más rápido que su gemelo en JavaScript contando la copia del texto y unas cuatro sin contarla) y casi no gana en un cálculo simple que un motor moderno ya compila bien. `wasm-bindgen` y `wasm-pack` escriben el pegamento por ti; WASI y los componentes llevan el mismo formato fuera del navegador. La regla práctica: mide, y pasa a Wasm solo el núcleo que lo necesita. Queda una pregunta que este capítulo dejó abierta: ¿cómo se encierra el `unsafe` de `reservar` y `analizar_texto` en una interfaz que nadie pueda usar mal? Es el tema del capítulo [11, `unsafe` y la interfaz con otros lenguajes (FFI, *foreign function interface*)](https://aaramirez.github.io/rust/11-unsafe-y-ffi.html).

## Pruébate

### Pruébate

- **¿Qué tipos de datos pueden cruzar la frontera entre JavaScript y un módulo de Wasm?**
  Respuesta: En el MVP y en este módulo, solo números: `i32`, `i64`, `f32` y `f64`. Un texto cruza como bytes escritos en la memoria lineal del módulo, más dos números: la dirección y el largo.
- **¿Por qué `reservar` devuelve una dirección y JavaScript escribe allí en lugar de pasar el texto como argumento?**
  Respuesta: Porque una función de Wasm no puede recibir una cadena: la memoria lineal es lo único que ambos lados comparten, así que el texto se deja en ella y se pasan los números que lo localizan.
- **¿Por qué el código lee `memory.buffer` después de llamar a `reservar` y no antes?**
  Respuesta: Porque `reservar` puede hacer crecer la memoria (`memory.grow`), y entonces el navegador invalida la vista anterior y entrega una nueva; una vista vieja apuntaría a un búfer inservible.
- **¿Por qué el módulo de depuración pesa 2.017.350 bytes y el de *release*, 20.322?**
  Respuesta: El de depuración conserva información de depuración y no optimiza ni elimina código sin usar; el de *release* usa `opt-level = "s"`, `lto`, `panic = "abort"` y `strip`, y es unas cien veces menor.
- **¿Puede un módulo de Wasm cambiar el DOM por sí solo?**
  Respuesta: No. Tiene que pedírselo a JavaScript con una función importada, o devolverle datos para que JavaScript los escriba. `wasm-bindgen` y `web-sys` generan esas importaciones, pero detrás sigue habiendo una llamada a JavaScript.
- **Una función de Wasm se llama 100.000 veces para sumar dos números cada vez. ¿Conviene?**
  Respuesta: Seguramente no: cada cruce de la frontera cuesta más que la suma. Conviene agrupar el trabajo y pasar un lote por llamada.
- **¿Qué diferencia hay entre `wasm32-unknown-unknown` y `wasm32-wasip2`?**
  Respuesta: El primero no asume nada del anfitrión (se usa con JavaScript y el navegador); el segundo produce un componente que habla con el mundo por interfaces WASI 0.2 y WIT, en un entorno como Wasmtime. Para WASI 0.3 existe `wasm32-wasip3`.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es `wasm-opt` y cuánto puede reducir un `.wasm` que ya compiló `cargo` con `opt-level = "s"`?
   Pista: busca «Binaryen wasm-opt».
2. ¿Cómo hace un navegador para compilar un módulo mientras todavía lo está descargando?
   Pista: busca «WebAssembly.instantiateStreaming» y «streaming compilation».
3. ¿Para qué sirve `SharedArrayBuffer` y por qué Wasm con hilos exige ciertas cabeceras en la página (el aislamiento de origen cruzado)?
   Pista: busca «cross-origin isolation SharedArrayBuffer».
4. ¿Cómo se escribe una interfaz en WIT, con qué tipos, y qué herramienta genera el código de Rust a partir de ella?
   Pista: busca «WIT component model wit-bindgen».
5. ¿Qué instrucciones vectoriales (*SIMD*, una instrucción sobre varios datos a la vez) ofrece WebAssembly y cuándo las usa el compilador sin que lo pidas?
   Pista: busca «WebAssembly fixed-width SIMD».

## Para saber más

### Para saber más

- [WebAssembly.org](https://webassembly.org/) · el sitio oficial: especificaciones, estado de las características y noticias, en inglés
- [Anuncio de WebAssembly 3.0](https://webassembly.org/news/2025-09-17-wasm-3.0/) · qué trae la versión de septiembre de 2025, en inglés
- [MDN: WebAssembly](https://developer.mozilla.org/en-US/docs/WebAssembly) · guías para cargar y usar módulos desde JavaScript, en inglés
- [La guía de wasm-bindgen](https://wasm-bindgen.github.io/wasm-bindgen/) · el libro oficial de la herramienta, en inglés
- [Sunsetting the rustwasm GitHub org](https://blog.rust-lang.org/inside-rust/2025/07/21/sunsetting-the-rustwasm-github-org/) · el aviso de 2025 sobre el cierre de la organización y el destino de wasm-bindgen y wasm-pack, en inglés
- [El destino wasm32-unknown-unknown](https://doc.rust-lang.org/rustc/platform-support/wasm32-unknown-unknown.html) · qué funciona y qué no de la biblioteca estándar, en inglés
- [WASI.dev](https://wasi.dev/) · la interfaz de sistema de WebAssembly y sus versiones, en inglés

---

# `unsafe`, FFI y cuándo elegir Rust

*Todo el curso Rust prometió que el compilador impide los errores de memoria, y cada promesa tiene una letra pequeña: hay cosas que el compilador no puede comprobar, y para ellas Rust ofrece `unsafe`. Este capítulo es la letra pequeña, contada sin miedo. Qué permite `unsafe` y qué sigue vigilando el compilador, cómo se encierra lo inseguro en un módulo pequeño con una interfaz segura, cómo habla Rust con C y con Python (el analizador de Gonzalo Zambrano como módulo de Python), qué son las macros, cuándo conviene Rust frente a Go u otro lenguaje y cómo pedirle a un asistente de inteligencia artificial (IA) código que respete las reglas del proyecto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/rust/11-unsafe-y-ffi.html.

## Qué permite `unsafe` y qué sigue verificando el compilador

El analizador de Gonzalo Zambrano ya lee registros, maneja errores y reparte el trabajo entre hilos, y en todo el camino no escribió una sola línea `unsafe`. Pero la biblioteca estándar que usa, por dentro, sí las tiene: un `Vec` administra memoria cruda y un `Mutex` habla con el sistema operativo, y nada de eso lo puede comprobar el compilador. La pregunta de este apartado es cómo conviven las dos cosas: un lenguaje que promete seguridad y una palabra reservada que dice «aquí no te puedo ayudar».

> **Imagínalo así.** Piensa en un edificio con puertas de seguridad. Casi todo el edificio funciona con tarjeta: el sistema verifica quién entra a cada oficina y no deja pasar a nadie a donde no le corresponde. Hay un cuarto de máquinas con una puerta sin sistema: ahí entra un técnico con una llave física y la **promesa** de que sabe lo que hace. El resto del edificio sigue vigilado, y el técnico no puede abrir la oficina de contabilidad por tener la llave del cuarto de máquinas. Y lo habitual es que ese cuarto sea pequeño, con un cartel que dice por qué es seguro entrar. `unsafe` es esa llave: no apaga el sistema, **abre cinco puertas concretas** a quien promete cuidar lo que hay detrás.

La palabra `unsafe` (*inseguro*) se usa de cuatro formas: un **bloque** `unsafe { … }`, una función `unsafe fn`, un rasgo `unsafe trait` y la implementación `unsafe impl`. En los cuatro significa lo mismo: «el compilador no puede comprobar esto; lo garantizo yo». Dentro de un bloque `unsafe` se pueden hacer **cinco cosas** que fuera no se pueden, y solo cinco:

1. **Desreferenciar** (*dereference*) **un puntero crudo** (leer o escribir lo que hay en la dirección a la que apunta).
2. **Llamar a una función `unsafe`**, incluidas las que vienen de C.
3. **Acceder a una variable `static` mutable** (`static mut`: una variable global, que vive durante todo el programa y que cualquiera puede cambiar).
4. **Implementar un rasgo `unsafe`** (como `Send` y `Sync`, del [capítulo 9](https://aaramirez.github.io/rust/09-concurrencia.html)).
5. **Acceder a un campo de una `union`** (una estructura de C donde varios campos comparten los mismos bytes).

Un **puntero crudo** (*raw pointer*, `*const T` o `*mut T`) es la dirección de un valor sin ninguna de las garantías de una referencia: puede ser nulo, apuntar a memoria ya liberada o estar mal alineado, y no cuenta préstamos. Crearlo es seguro; **usarlo** no. Es lo más cercano a un puntero de C, el lenguaje de los errores de memoria del [capítulo 1](https://aaramirez.github.io/rust/01-por-que-rust.html). Sin el bloque, el compilador se detiene. Estos son los mensajes reales:

```
error[E0133]: dereference of raw pointer is unsafe and requires unsafe block
 4 |     let leido = *puntero;
   |                 ^^^^^^^^ dereference of raw pointer
   = note: raw pointers may be null, dangling or unaligned; they can violate aliasing
           rules and cause data races: all of these are undefined behavior
```

```
error[E0133]: call to unsafe function `dividir` is unsafe and requires unsafe block
 6 |     println!("{}", dividir(10, 2));
   |                    ^^^^^^^^^^^^^^ call to unsafe function
```

```
error[E0133]: access to union field is unsafe and requires unsafe block
 8 |     println!("{}", n.real);
   |                    ^^^^^^ access to union field
   = note: the field may not be properly initialized: using uninitialized data
           will cause undefined behavior
```

```
error[E0200]: the trait `Seguro` requires an `unsafe impl` declaration
 3 | impl Seguro for Caja {}
   | ^^^^^^^^^^^^^^^^^^^^
help: add `unsafe` to this trait implementation
```

Aparece una expresión que conviene definir: **comportamiento indefinido** (*undefined behavior*, UB). No es «un error que se nota»: es que el programa rompió una regla del lenguaje y, desde ese momento, **cualquier cosa puede pasar**: un fallo inmediato, un resultado equivocado que aparece una semana después, o un programa que parece funcionar y es explotable. El compilador, además, asume que el UB no ocurre y optimiza a partir de esa suposición, así que el daño puede aparecer lejos de la línea culpable. Los errores de memoria de C del capítulo 1 son UB; la promesa de Rust es que **el código seguro nunca tiene UB**, y `unsafe` es el lugar donde esa promesa pasa a manos de quien escribe el bloque. Cómo se explotan en la práctica está en [Seguridad informática, capítulo 3](https://aaramirez.github.io/seguridad-informatica/03-errores-de-memoria.html).

*Diagrama: **Las cinco cosas de `unsafe`, y lo que no cambia.** Un círculo grande es todo el Rust seguro: tipos, ownership, préstamos, lifetimes, `Send` y `Sync`, límites de los arreglos. Dentro, un recuadro pequeño y de otro color es el bloque `unsafe`, con las cinco puertas que abre: desreferenciar un puntero crudo, llamar a una función `unsafe`, usar un `static mut`, implementar un rasgo `unsafe` y leer un campo de una `union`. Una nota dice lo importante: el bloque `unsafe` no apaga el verificador de préstamos ni los tipos; dentro del bloque se siguen revisando.* ([ver el diagrama](https://aaramirez.github.io/rust/11-unsafe-y-ffi.html#11-diagrama-1))

El error más común es creer que `unsafe` es «el modo sin reglas». No lo es. Dentro de un bloque `unsafe`, el verificador de préstamos **sigue funcionando**, los tipos **siguen comprobándose** y un índice fuera de rango en un arreglo **sigue produciendo pánico**. Lo único que cambia es la lista de cinco permisos. Por eso un bloque `unsafe` se puede (y se debe) hacer pequeño: cada línea de más es una línea que un revisor tiene que auditar a mano. Tres detalles de la edición 2024 refuerzan esto: las declaraciones `extern` ahora se escriben `unsafe extern` (estable desde Rust 1.82, octubre de 2024); dentro de una `unsafe fn` cada operación peligrosa vuelve a necesitar su propio bloque `unsafe`, y el compilador avisa si falta; y tomar una referencia a un `static mut` es un error de compilación, porque casi siempre es UB.

La contraparte práctica es mostrar cuánto `unsafe` hay de verdad: poco, y concentrado. En el proyecto del curso, **ninguna** línea del analizador lo necesita. La regla de estilo del proyecto lo dice así: `unsafe` solo **encapsulado** y con un comentario `// SEGURIDAD:` que explique por qué es correcto. Eso es lo que sigue.

## Abstracciones seguras sobre código inseguro

La idea central del capítulo, y la mejor práctica de la comunidad: no se evita `unsafe`, se **encierra**. Se escribe en un módulo o una función pequeña, con una interfaz que **no se puede usar mal**. Quien llama a esa función no escribe `unsafe`, y si la función está bien escrita, no puede provocar UB sin importar lo que haga.

El ejemplo clásico es repartir un trozo mutable en dos mitades que se puedan usar a la vez, como hace `split_at_mut` de la biblioteca estándar. Con las reglas de préstamos del [capítulo 5](https://aaramirez.github.io/rust/05-prestamos-y-lifetimes.html), el intento ingenuo no compila:

```
fn partir_en_dos<T>(datos: &mut [T], medio: usize) -> (&mut [T], &mut [T]) {
    (&mut datos[..medio], &mut datos[medio..])
}
```

```
error[E0499]: cannot borrow `*datos` as mutable more than once at a time
 2 |     (&mut datos[..medio], &mut datos[medio..])
   |     ---------------------------^^^^^----------
   |     |     |                    |
   |     |     |                    second mutable borrow occurs here
   |     |     first mutable borrow occurs here
   = help: use `.split_at_mut(position)` to obtain two mutable non-overlapping sub-slices
```

El compilador no sabe que `[..medio]` y `[medio..]` no se tocan; para él ambos son «un préstamo mutable de `datos`». Nosotros sí lo sabemos, y se lo decimos con `unsafe`:

```
fn partir_en_dos<T>(datos: &mut [T], medio: usize) -> (&mut [T], &mut [T]) {
    let largo = datos.len();
    assert!(medio <= largo, "el corte {medio} no cabe en {largo} elementos");
    let puntero = datos.as_mut_ptr();
    // SEGURIDAD: `puntero` sale de un `&mut [T]` válido para `largo` elementos, y
    // `medio <= largo` (lo comprobó el `assert!` de arriba). Los dos trozos cubren
    // `[0, medio)` y `[medio, largo)`: no se solapan, así que no hay dos `&mut` al
    // mismo elemento. Ambos viven mientras viva el préstamo de `datos`.
    unsafe {
        (
            slice::from_raw_parts_mut(puntero, medio),
            slice::from_raw_parts_mut(puntero.add(medio), largo - medio),
        )
    }
}
```

Mira cómo está construida la frontera. La firma de la función, su **API** (*Application Programming Interface*, la interfaz que ofrece), es **segura**: no dice `unsafe`, y quien la llama no necesita escribirlo. Dentro, todo lo que el compilador sí puede comprobar (la longitud, el `assert!`) está **fuera** del bloque `unsafe`; adentro queda lo mínimo. El comentario `// SEGURIDAD:` (en inglés, *SAFETY:*, en la mayoría de los proyectos) es la **prueba**: enumera las condiciones que `from_raw_parts_mut` exige y explica por qué aquí se cumplen. Si el `assert!` desaparece, la función sigue compilando, pero ahora es **incorrecta**: `partir_en_dos(&mut v, 99)` crearía un trozo que se sale del arreglo, con UB, desde una función que dice ser segura (en modo depuración, la resta `largo - medio` se desborda y entra en pánico, y eso lo disimula; en *release* no hay esa red de seguridad). A eso se le llama una función **no sólida** (*unsound*): una API segura que puede causar UB. Es el único pecado grave en este terreno.

*Diagrama: **La frontera `unsafe` dentro de una abstracción segura.** Tres capas, de afuera hacia adentro. Afuera, el código del llamador: usa `partir_en_dos(&mut v, 4)` sin `unsafe`. En medio, la función segura: comprueba `medio <= largo` con `assert!` (verificado por el compilador y por el programador). Adentro, un recuadro pequeño: el bloque `unsafe` con el comentario `// SEGURIDAD:`. Una flecha de entrada dice «el contrato: lo que el llamador no puede violar» y una de salida, «el resultado: dos trozos que no se solapan». La frontera se marca con una línea gruesa.* ([ver el diagrama](https://aaramirez.github.io/rust/11-unsafe-y-ffi.html#11-diagrama-2))

Tres reglas de oficio salen de aquí. **La seguridad es una propiedad de la interfaz**: da igual cuántas líneas `unsafe` haya dentro si ninguna combinación de llamadas seguras puede romper la promesa. **Cada bloque lleva su comentario `// SEGURIDAD:`** (en la comunidad, `// SAFETY:`; Clippy, el revisor de código que viene con `cargo`, tiene una regla, `undocumented_unsafe_blocks`, desactivada por omisión, que busca justo la palabra inglesa, así que este proyecto, que escribe `SEGURIDAD`, revisa con la vista y con un `grep`). Las funciones públicas `unsafe fn` llevan además una sección `# Safety` en su documentación con las condiciones que debe cumplir el llamador. Y **cuando la condición no la puede garantizar la función, la función es `unsafe fn`**: así el llamador asume el contrato y el compilador lo obliga a escribir `unsafe` en su llamada. El mismo `partir_en_dos` sin el `assert!` debería declararse `unsafe fn`:

```
error[E0133]: call to unsafe function `partir_en_dos` is unsafe and requires unsafe block
14 |     let (a, b) = partir_en_dos(&mut v, 2);
   |                  ^^^^^^^^^^^^^^^^^^^^^^^^ call to unsafe function
```

Para encontrar UB existe una herramienta, **Miri**, un intérprete de Rust que ejecuta el programa y detiene la corrida cuando algo rompe las reglas (acceso fuera de límites, uso de memoria liberada, punteros mal alineados). Se instala con `rustup` en el canal *nightly* y vale la pena en cualquier *crate* (un paquete de código de Rust) con `unsafe`; no la usamos aquí. Y por si quieres ver más: la biblioteca estándar misma está llena de estas abstracciones (`Vec`, `String`, `Rc`, `Mutex`), con muchos ojos sobre cada bloque `unsafe`.

> **Laboratorio interactivo: La frontera insegura: marca el bloque `unsafe` de una función y mira qué garantías se pierden adentro**
>
> Elige qué líneas de `partir_en_dos` van dentro del bloque `unsafe`, si la función incluye su `assert!` y cómo se declara (`fn` o `unsafe fn`). El laboratorio te dice si compila (con los mensajes reales de Rust 1.100.1, abreviando rutas), cuántas líneas tendría que auditar un revisor y si la función quedó sólida o no. Prueba el mínimo (el bloque de las líneas 4 a 7, que encierra solo las dos llamadas a `from_raw_parts_mut`), mete todo adentro y quita el `assert!`.
>
> Se usa en la página: https://aaramirez.github.io/rust/11-unsafe-y-ffi.html#11-lab-1

### Práctica (en la terminal): Una abstracción segura, con hilos

Desde la raíz del proyecto `analizador-rs` ([capítulo 3](https://aaramirez.github.io/rust/03-herramientas.html)):

```
cargo run --example cap11_seguro
cargo clippy --example cap11_seguro -- -D warnings
```

1. Corre el ejemplo: llena un arreglo desde dos hilos, cada uno con su mitad, sin candados.
2. Abre `examples/cap11_seguro.rs`, borra la instrucción `assert!(...)` completa (son 4 líneas, porque `rustfmt` la reparte) y vuelve a correr Clippy y el ejemplo.
3. Vuelve a poner el `assert!`; en `main`, cambia el 4 por 99 en `partir_en_dos(&mut contadores, 4)` y corre.

**Qué observar:** el primer comando imprime `[1, 1, 1, 1, 2, 2, 2, 2]` y, para los resúmenes, `hilo 0: 1 petición, 0 con 5xx` y `hilo 1: 1 petición, 1 con 5xx`. Sin el `assert!`, el programa **sigue compilando**, y Clippy no se queja: el compilador no ve el problema, y es la lección. Con el `assert!` y un corte de 99, el programa se detiene con un pánico claro (`el corte 99 no cabe en 8 elementos`) en lugar de un acceso fuera de límites.

## FFI: llamar a C desde Rust y a Rust desde C

Mucho del software que importa está escrito en C, y muchos lenguajes hablan entre sí a través de **su** interfaz: el sistema operativo, las bibliotecas de criptografía, las de bases de datos. La **FFI** (*Foreign Function Interface*, interfaz de funciones externas) es el mecanismo para llamar código escrito en otro lenguaje. Para Rust, ese otro lenguaje es casi siempre C, porque C tiene una **ABI** estable (*Application Binary Interface*, la convención de bajo nivel de cómo se pasan argumentos y resultados entre funciones), que todos los lenguajes saben imitar.

Dos hechos de C que el lector probablemente no conoce, y que explican toda la FFI. Uno: en C **no existe `String`**: un texto es una secuencia de bytes que termina en un byte cero (`'\0'`), y una función recibe un **puntero** a la primera letra y camina hasta encontrar el cero. Dos: en C nadie comprueba nada de lo que pasa por esa frontera, ni la longitud ni si el puntero es válido. Veamos una función real de la biblioteca estándar de C, `strlen`, que cuenta cuántos bytes tiene un texto. Su declaración en C es:

```
size_t strlen(const char *s);
```

Línea a línea: `size_t` es un entero sin signo del tamaño de un puntero (el resultado: cuántos bytes); `strlen` es el nombre; `const char *s` es «un puntero a un carácter que no voy a modificar», es decir, la dirección del primer byte del texto. Para llamarla desde Rust:

```
use std::ffi::{CString, c_char, c_int};

unsafe extern "C" {
    fn strlen(texto: *const c_char) -> usize;
    safe fn abs(n: c_int) -> c_int;
}

fn largo_en_c(texto: &str) -> Result<usize, Box<dyn Error>> {
    let texto_c = CString::new(texto)?;            // agrega el cero final
    // SEGURIDAD: `texto_c.as_ptr()` apunta a un texto terminado en cero que sigue vivo
    // durante toda la llamada, y `strlen` solo lee hasta ese cero.
    Ok(unsafe { strlen(texto_c.as_ptr()) })
}
```

El bloque `unsafe extern "C" { … }` declara lo que **C tiene**, y Rust confía en que la declaración es cierta, porque no puede ver dentro de C (de ahí el `unsafe`: si te equivocas de tipos, el UB es tuyo). `"C"` es la ABI. Los tipos `c_char` y `c_int` son los de C, que cambian de tamaño según el sistema. Cada función declarada se llama con `unsafe`, salvo las que se marcan `safe fn`, como `abs` (valor absoluto de un entero), que no tiene condiciones: acepta cualquier entero. La marca `safe` la pone quien escribe la declaración, y es también una promesa.

`CString` es la pieza que traduce entre los dos mundos: un `String` de Rust no termina en cero (guarda su longitud aparte) y puede contener ceros en el medio, y C creería que ahí termina el texto. `CString::new` agrega el cero final y **falla** si hay uno en el medio. En sentido contrario, `CStr` es una vista prestada de un texto de C. Y desde Rust 1.77 existen literales como `c"hola"`, ya terminados en cero.

*Diagrama: **Qué pasa en la llamada a `strlen`.** Cuatro pasos de izquierda a derecha. ① El `&str` de Rust (`"réplica 9…"`: bytes más una longitud). ② `CString::new` copia los bytes y agrega un byte cero al final; falla si ya hay uno adentro. ③ El puntero `as_ptr()` viaja por la frontera, a la función de C, que camina byte por byte hasta el cero. ④ El número vuelve como `usize` a Rust. Abajo, un dibujo de la memoria: los bytes del texto y el cero final destacado. La región de la frontera está marcada con la palabra `unsafe`.* ([ver el diagrama](https://aaramirez.github.io/rust/11-unsafe-y-ffi.html#11-diagrama-3))

Con este programa el ejemplo `cap11_ffi` imprime, entre otras cosas, que Rust y C dicen lo mismo para el texto ASCII (*American Standard Code for Information Interchange*, el código de 128 caracteres sin tildes; 71 bytes) y para uno con tilde (24 bytes: la «é» y la «ó» ocupan dos). Y que un texto con un cero en medio falla de forma limpia en Rust (`nul byte found in provided data at position: 5`) en lugar de llegar a C y acortarse sin avisar. Ese `largo_en_c` es una abstracción segura en miniatura, exactamente como la del apartado anterior.

### Práctica (en la terminal): Llama a C desde Rust

Desde la raíz del proyecto. No necesitas un compilador de C: `strlen` y `abs` vienen con el sistema.

```
cargo run --example cap11_ffi
```

1. Corre el ejemplo y compara «Rust dice» con «C dice» para las dos líneas de texto.
2. Abre `examples/cap11_ffi.rs` y quita el `unsafe` de la llamada a `strlen` (deja solo `strlen(texto_c.as_ptr())`). Compila.
3. Cambia `safe fn abs` por `fn abs` y llama a `abs(-503)` sin `unsafe`. Compila.

**Qué observar:** el primer comando imprime `Rust dice 71 bytes`, `C dice 71 bytes`, la línea de la «réplica 9» con 22 caracteres y 24 bytes en los dos, `abs(-503) = 503` y el error del byte cero. Sin `unsafe`, el compilador responde `error[E0133]: call to unsafe function `strlen` is unsafe and requires unsafe block`. Y `fn abs` (sin `safe`) da el mismo error: dentro de `unsafe extern`, las funciones son inseguras hasta que se marcan.

En el sentido contrario, **Rust llamado desde C**, hay que hacer tres cosas: usar la ABI de C (`extern "C"`), conservar el nombre de la función en el binario (`#[unsafe(no_mangle)]`, porque Rust normalmente lo altera) y compilar como biblioteca de C (`crate-type = ["cdylib"]` para una dinámica o `"staticlib"` para una estática). Un ejemplo mínimo que cuenta saltos de línea:

```
use std::ffi::{CStr, c_char};

/// Cuenta los saltos de línea de un texto de C.
///
/// # Safety
///
/// `texto` debe ser nulo o apuntar a un texto de C válido, terminado en cero,
/// que nadie modifique mientras dura la llamada.
#[unsafe(no_mangle)]
pub unsafe extern "C" fn contar_lineas(texto: *const c_char) -> usize {
    if texto.is_null() {
        return 0;
    }
    // SEGURIDAD: el contrato de `# Safety` obliga al llamador a dar un texto de C
    // válido, terminado en cero, y ya comprobamos que no es nulo.
    let texto = unsafe { CStr::from_ptr(texto) };
    texto.to_bytes().iter().filter(|&&b| b == b'\n').count()
}
```

La función es `unsafe extern "C" fn`, no una `extern "C" fn` a secas, por la regla de arriba: desreferencia un puntero que llega de afuera y no puede comprobar que apunte a un texto válido, así que ese contrato lo asume el llamador y queda escrito en `# Safety`. C y Python no verifican nada de esto: es su responsabilidad entregar un texto bien formado.

Y el programa en C que la usa (se muestra como texto: es la forma, no un ejemplo que corra en el proyecto):

```
#include <stdio.h>
#include <stddef.h>

size_t contar_lineas(const char *texto);   // la declaración: dónde está lo que existe en Rust

int main(void) {
    printf("%zu\n", contar_lineas("a\nb\nc\n"));   // imprime 3
    return 0;
}
```

Para el ejemplo de C: `#include` trae las declaraciones de la biblioteca estándar, `size_t` es el entero sin signo de antes, la línea con `contar_lineas` le dice al compilador de C que esa función existe en otro archivo (la biblioteca de Rust), y `printf` imprime con `%zu` para un `size_t`. Dos precauciones: un **pánico no debe cruzar la frontera** (desde Rust 1.81, uno que intente salir de una función `extern "C"` aborta el programa), y el archivo de cabecera de C se escribe a mano o con la herramienta `cbindgen`.

Una biblioteca así la puede cargar cualquier lenguaje con FFI, no solo C. Python lo hace con el módulo `ctypes` de su biblioteca estándar, sin instalar nada:

```
import ctypes
d = ctypes.CDLL("./libcontar.so")          # .dll en Windows, .dylib en macOS
d.contar_lineas.argtypes = [ctypes.c_char_p]
d.contar_lineas.restype = ctypes.c_size_t
print(d.contar_lineas(b"a\nb\nc\n"))       # 3
```

*Diagrama: **Python llama a `contar_lineas`, paso a paso.** Tres participantes arriba, cada uno con su línea de vida: el programa de Python, el módulo `ctypes` y la función `contar_lineas` de la biblioteca de Rust. Las flechas se leen de arriba hacia abajo, con el tiempo. ① Python carga la biblioteca con `ctypes.CDLL`. ② Declara los tipos: `argtypes` (el argumento es un `c_char_p`, un texto de C) y `restype` (el resultado es un `c_size_t`). ③ Llama a `contar_lineas(b"a\nb\nc\n")`. ④ `ctypes` pasa a Rust un puntero al primer byte del texto: ahí se cruza la frontera. ⑤ Rust cuenta los saltos de línea y obtiene 3. ⑥ El 3 vuelve a Python como un entero. A la derecha, las tres fases: preparar, cruzar la frontera y volver. Si Python declara mal los tipos, nadie lo detecta: Rust recibiría basura.* ([ver el diagrama](https://aaramirez.github.io/rust/11-unsafe-y-ffi.html#11-diagrama-4))

*Diagrama: **Rust, C y Python en un mismo programa.** Tres columnas. A la izquierda, programas de otros lenguajes: C (con su archivo de cabecera) y Python con `ctypes`. En el centro, la frontera: la ABI de C, una caja con los rótulos `extern "C"`, `#[unsafe(no_mangle)]` y punteros crudos. A la derecha, la biblioteca de Rust (`cdylib`): la función `pub unsafe extern "C" fn contar_lineas`, con su sección `# Safety`, y el análisis en Rust seguro por dentro. Una segunda línea más abajo muestra Python con PyO3: el módulo de Rust que Python importa como si fuera suyo, sin que quien lo usa vea ningún puntero. A la derecha, el sentido contrario: Rust llamando a `strlen` de la biblioteca de C.* ([ver el diagrama](https://aaramirez.github.io/rust/11-unsafe-y-ffi.html#11-diagrama-5))

## Rust dentro de Python con PyO3: el analizador de registros como módulo de Python

`ctypes` obliga a hablar con punteros y a declarar los tipos a mano. **PyO3** (*PyO3*) es un *crate* que hace la parte difícil: convierte funciones y estructuras de Rust en un **módulo de Python** que se importa con `import`, con objetos y excepciones de verdad. Con **maturin** (la herramienta que compila y empaqueta módulos de PyO3) se instala en un entorno virtual con `pip`. Gonzalo, que además de Go y Rust tiene a su equipo en Python, puede darles su analizador como módulo, sin copiar el código:

```
use pyo3::exceptions::PyOSError;
use pyo3::prelude::*;

/// Lo que Python ve: un objeto con los números del resumen.
#[pyclass(get_all)]
struct Resumen {
    lineas: usize,
    peticiones: usize,
    errores_5xx: usize,
    promedio_ms: f64,
    mas_lenta_ms: u32,
}

/// Lee un archivo de registros y devuelve su resumen.
#[pyfunction]
fn analizar_archivo(ruta: &str) -> PyResult<Resumen> {
    let texto = std::fs::read_to_string(ruta).map_err(|e| PyOSError::new_err(e.to_string()))?;
    let r = analizador::analizar(&texto);
    Ok(Resumen {
        lineas: r.lineas,
        peticiones: r.peticiones,
        errores_5xx: r.estados_5xx,
        promedio_ms: r.ms_promedio(),
        mas_lenta_ms: r.ms_max,
    })
}

#[pymodule]
fn analizador_py(m: &Bound<'_, PyModule>) -> PyResult<()> {
    m.add_class::<Resumen>()?;
    m.add_function(wrap_pyfunction!(analizar_archivo, m)?)?;
    Ok(())
}
```

Los atributos `#[pyclass]`, `#[pyfunction]` y `#[pymodule]` son **macros** (el apartado siguiente explica qué son) que escriben el código de enlace con el intérprete de Python. El `Cargo.toml` del módulo declara `crate-type = ["cdylib"]`, depende de `analizador = { path = ".." }` y de `pyo3` (la versión actual al escribir esto es la 0.30). Y desde Python:

Desde la carpeta del módulo (una subcarpeta del proyecto, por eso el registro está en `../registros/`; si no tienes el archivo de la noche del incidente, lo genera `cargo run --release --example generar` desde la raíz del proyecto):

```
# Windows (PowerShell)
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install maturin
maturin develop --release
python -c "import analizador_py; print(analizador_py.analizar_archivo('../registros/pedidos-2026-11-27.log').errores_5xx)"

# macOS y Linux
python3 -m venv .venv
source .venv/bin/activate
pip install maturin
maturin develop --release
python3 -c "import analizador_py; print(analizador_py.analizar_archivo('../registros/pedidos-2026-11-27.log').errores_5xx)"
```

Debería imprimir `14100`, las peticiones malas de la noche del incidente. El análisis corre en Rust, sin el intérprete de Python en el camino, y, si hiciera falta, se podría repartir entre núcleos con Rayon (el [capítulo 9](https://aaramirez.github.io/rust/09-concurrencia.html)). Es el modo en que muchas bibliotecas de Python lo hacen: el resto de Python queda igual, y la parte lenta se reescribe en Rust. Aquí el módulo se muestra como texto: es la forma del código, comprobada con `cargo check`, no un ejemplo del proyecto.

## Macros: declarativas y procedurales

Has usado macros desde el primer capítulo: `println!`, `vec!`, `assert!` y `format!` llevan un signo de exclamación porque son macros, no funciones. Una **macro** (*macro*) es código que **escribe código** antes de que el programa se compile: el compilador la expande y compila el resultado. Se usan para lo que una función no puede hacer: recibir un número variable de argumentos (`println!`), generar muchas implementaciones parecidas o definir una sintaxis nueva. Si vienes de C, el preprocesador (`#define`) hace algo parecido a ciegas, sustituyendo texto; las macros de Rust trabajan sobre la estructura del código y son **higiénicas** (una variable que la macro crea no choca con las del llamador). Cómo funcionan por dentro está en [Lenguajes de programación, capítulo 14](https://aaramirez.github.io/lenguajes-de-programacion/14-objetos-modulos-y-macros.html).

Hay dos familias.

**Las macros declarativas** (`macro_rules!`) funcionan como un `match` sobre el código: cada brazo tiene un patrón y un resultado. El ejemplo del proyecto, `cap11_macros`, define `linea!` para armar líneas del registro sin repetir la hora y el servicio:

```
macro_rules! linea {
    ($h:literal, $m:literal, $s:literal; $nivel:ident $metodo:ident $ruta:literal $estado:literal, $ms:literal) => {
        format!(
            "2026-11-27T{:02}:{:02}:{:02}-05:00 {} pedidos {} {} {} {}ms",
            $h, $m, $s, stringify!($nivel), stringify!($metodo), $ruta, $estado, $ms
        )
    };
}

let l = linea!(19, 40, 2; ERROR POST "/api/v1/pedidos" 503, 2003);
// "2026-11-27T19:40:02-05:00 ERROR pedidos POST /api/v1/pedidos 503 2003ms"
```

Cada `$nombre:tipo` es un fragmento de código que la macro captura (`literal`, `ident`, `expr`…) y `stringify!` lo convierte en texto. Fíjate en que `ERROR` y `POST` no son cadenas ni variables: son **identificadores sueltos**, y la macro los trata como texto. Con una función eso no se podría escribir. Dentro de una prueba, líneas así ahorran mucha repetición.

**Las macros procedurales** son otra cosa: una macro procedural es una **función de Rust** que recibe los *tokens* del código (las piezas de la sintaxis) y devuelve otros. Se escriben en un crate especial (`proc-macro = true`) y, por lo general, con las bibliotecas `syn` (para leer el código) y `quote` (para generarlo). Hay tres tipos:

- **De derivación** (`#[derive(Debug)]`): reciben una definición de tipo y generan una implementación de un rasgo. `thiserror`, del capítulo 8, escribe con `#[derive(Error)]` el `Display` y el `Error` que `ErrorDeLinea` escribe a mano en `lib.rs`.
- **De atributo** (`#[tokio::main]`, `#[pyfunction]`): reciben un elemento y lo reescriben. `#[tokio::main]` envuelve tu `async fn main` en la creación del ejecutor y un `block_on`, como viste en el capítulo 9.
- **Con forma de función** (`sql!(…)`): se llaman como una macro declarativa, pero por dentro corren código de Rust arbitrario.

*Diagrama: **Qué hace una macro, y cuándo.** Una línea de tiempo de la compilación, de izquierda a derecha: el código fuente con la macro (`linea!(19, 40, 2; …)` o `#[derive(Error)]`); la **expansión**, donde el compilador llama a la macro y reemplaza la llamada por el código que genera; después la comprobación de tipos y de préstamos sobre ese código ya expandido; por último, el programa. Dos carriles: arriba, la macro declarativa (patrones y plantillas dentro del mismo archivo); abajo, la procedural (una función en su propio crate, que recibe y devuelve tokens). Una nota dice que todo esto ocurre antes de ejecutar nada.* ([ver el diagrama](https://aaramirez.github.io/rust/11-unsafe-y-ffi.html#11-diagrama-6))

La comprobación es lo importante: la macro expande **antes** de que el compilador revise tipos y préstamos. Código generado por una macro que rompe una regla sale como un error de compilación, igual que si lo hubieras escrito tú. Eso sí, los errores dentro de una macro pueden ser difíciles de leer, así que conviene usarlas con moderación: primero una función, luego un genérico (capítulo 7) y la macro como último recurso.

### Práctica (en el navegador): Mira en qué se convierte una macro

Abre el [Rust Playground](https://play.rust-lang.org/) (gratuito, sin registro). Pega este programa, que es una versión reducida de `examples/cap11_macros.rs`:

```
macro_rules! linea {
    ($h:literal, $m:literal, $s:literal; $nivel:ident $metodo:ident $ruta:literal $estado:literal, $ms:literal) => {
        format!(
            "2026-11-27T{:02}:{:02}:{:02}-05:00 {} pedidos {} {} {} {}ms",
            $h, $m, $s, stringify!($nivel), stringify!($metodo), $ruta, $estado, $ms
        )
    };
}

fn main() {
    println!("{}", linea!(19, 40, 2; ERROR POST "/api/v1/pedidos" 503, 2003));
}
```

1. Pulsa *Run* y mira la salida.
2. En el menú *Tools*, elige *Expand macros*.
3. Quita las comillas de la ruta (`POST /api/v1/pedidos 503`) y pulsa *Run*.

**Qué observar:** la salida es la línea del registro, `2026-11-27T19:40:02-05:00 ERROR pedidos POST /api/v1/pedidos 503 2003ms`. La expansión muestra la llamada ya convertida en un `format!` con los argumentos puestos. El cambio del paso 3 da `error: no rules expected `/``: ningún patrón de `macro_rules!` calza con lo que escribiste, y el compilador lo dice como cualquier otro error. En tu computador, `cargo run --example cap11_macros` imprime tres líneas armadas, `macro contar!: 3 líneas armadas` y el resumen (`promedio 1348.3 ms`).

## Cuándo elegir Rust y cuándo Go, C++ u otro lenguaje

Rust no es mejor que los demás: es una buena respuesta a **ciertos** problemas, a un costo. El costo es real: una curva de aprendizaje de semanas o meses (ownership, lifetimes, el verificador de préstamos), compilaciones más lentas que las de Go, y un ecosistema más joven que el de C++, Java o Python en algunas áreas. A cambio, entrega tres cosas que pocos lenguajes dan juntas: **velocidad de lenguaje de sistemas, sin recolector de basura y sin errores de memoria** en el código seguro.

Por eso Rust gana terreno en tres lugares: los **sistemas** donde C y C++ dominaban (el soporte inicial de Rust en el núcleo de Linux llegó en la versión 6.1, de diciembre de 2022), los **componentes que corren dentro de otro programa** (un módulo de Python, una pieza de WebAssembly del [capítulo 10](https://aaramirez.github.io/rust/10-webassembly.html)) y las herramientas donde importan el rendimiento y la fiabilidad. La comparación con el lenguaje hermano de este curso es la que más se pregunta, y coincide con la de [Go, capítulo 10](https://aaramirez.github.io/go/10-donde-brilla.html):

|  | Rust | Go |
|---|---|---|
| Memoria | sin recolector: el dueño libera | con recolector de basura (pausas muy breves, pero hay) |
| Errores de memoria | no pueden ocurrir en código seguro | no hay `free` ni aritmética de punteros; las carreras de datos sí son posibles |
| Concurrencia | hilos, canales, `async`; el compilador impide las carreras de datos | goroutines y canales; el detector de carreras las encuentra en pruebas |
| Aprender | curva empinada | curva suave: un lenguaje pequeño |
| Compilar | más lento | muy rápido |
| Brilla en | sistemas, embebidos, WebAssembly, bibliotecas para otros lenguajes | servicios de red, herramientas de línea de comandos, infraestructura |

No es una pelea: el curso de Go dice, para el mismo caso, que cuando hace falta «control total de la memoria» o «latencias que no admiten ninguna pausa» se usa C, C++ o Rust, y este capítulo dice lo que Go dice del suyo: para un servicio de red con mucha concurrencia, un equipo que necesita producir pronto y un despliegue de un solo binario, Go es una elección excelente. Y **C++** sigue siendo la respuesta cuando hay una base de código enorme que reescribir sería caro, o un motor de juegos o una biblioteca gráfica que ya está en C++. **Python** y **R** siguen siendo el terreno de la ciencia de datos; **TypeScript**, el de las interfaces web.

Una verdad incómoda, para el caso de Gonzalo: **su analizador no necesitaba Rust**. Leer 12 MB de registros lo hace igual de bien un programa en Go o en Python, y se escribe más rápido. Rust gana cuando los registros son terabytes y cada milisegundo cuesta, cuando el analizador corre en un dispositivo pequeño, cuando hay que ofrecerlo a otros lenguajes como módulo (como con PyO3), o cuando va dentro del navegador (WebAssembly). Eligió Rust porque la meta de este curso era enseñar justo lo que el lenguaje aporta.

*Diagrama: **Un árbol para elegir lenguaje.** Un árbol de preguntas de arriba hacia abajo. «¿Pausas de un recolector inaceptables, o memoria muy limitada?» Sí: Rust (o C o C++ si hay código heredado). No: «¿Es un servicio de red, una herramienta de línea de comandos o infraestructura?» Sí: Go (o Rust si el rendimiento manda). No: «¿Es ciencia de datos o aprendizaje automático?» Sí: Python o R. No: «¿Es una interfaz de usuario o corre en el navegador?» Sí: TypeScript (y Rust compilado a WebAssembly para las partes pesadas). Una nota final: «Un equipo que ya domina otro lenguaje y un problema que ese lenguaje resuelve bien: cambiar cuesta más de lo que ahorra».* ([ver el diagrama](https://aaramirez.github.io/rust/11-unsafe-y-ffi.html#11-diagrama-7))

> **Laboratorio interactivo: Elige un lenguaje: responde sobre tu proyecto y mira la recomendación con sus razones**
>
> Responde cinco preguntas sobre un proyecto (el tipo de programa, si aceptas pausas de un recolector, la experiencia del equipo, qué pesa más y cuánto tiempo hay para aprender). El laboratorio puntúa Rust, Go, C++, Python y TypeScript y muestra el orden con las razones de cada punto. Es una guía de conversación, no un oráculo: cambia una respuesta y mira qué se mueve.
>
> Se usa en la página: https://aaramirez.github.io/rust/11-unsafe-y-ffi.html#11-lab-2

## Prompts para generar Rust de producción

Un *prompt* (la instrucción escrita que le das a un asistente) bien armado importa, porque los asistentes de **IA** (inteligencia artificial) escriben Rust que **compila** con facilidad, y ese es justo el problema: compilar es una barrera baja. El código generado suele llenarse de `unwrap()` por todas partes, de `clone()` para callar al verificador de préstamos y, a veces, de `unsafe` innecesario. El método general para programar con asistentes está en [Ingeniería de software, capítulo 11](https://aaramirez.github.io/desarrollo-de-aplicaciones/11-programar-con-ia.html); aquí van las cuatro reglas de Rust, que son las del proyecto del curso:

1. **Los errores se devuelven con `Result` y con contexto.** Funciones que fallan devuelven `Result`; `main` también, y usa `?`. Los errores de una biblioteca son un `enum` (con `thiserror`); en las aplicaciones, `anyhow` con `.context("al leer el registro")` dice **qué** se intentaba.
2. **Nada de `unwrap` ni `expect` fuera de las pruebas.** Un `unwrap` es un pánico esperando a ocurrir en producción. Los únicos lugares válidos son las pruebas y los ejemplos que existen justamente para mostrarlo.
3. **`unsafe` solo encapsulado y justificado.** Si el asistente propone `unsafe`, que lo explique con un `// SEGURIDAD:` y lo deje dentro de una función segura. Lo más probable es que no haga falta.
4. **Clippy limpio, formato limpio, pruebas verdes.** `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings` y `cargo test` sin avisos.

Un prompt que las incluye:

```
Escribe en Rust (edición 2024, Rust 1.85 o más nuevo) una función que lea un archivo de
registros y devuelva un `Resumen`, usando la biblioteca `analizador` del proyecto.
Reglas:
- Devuelve `Result` y propaga con `?`; usa `anyhow` con `.context(...)` en `main`.
- Prohibido `unwrap` y `expect` fuera de las pruebas.
- Sin `unsafe`. Si crees que hace falta, explica por qué antes de escribirlo.
- Sin `clone()` innecesario: prefiere tomar prestado (`&str`, `&[T]`).
- Incluye pruebas con `muestra.log` y con `danado.log`.
- El código debe pasar `cargo clippy --all-targets -- -D warnings`.
```

Y una revisión, porque el asistente puede equivocarse con el mismo aplomo con que acierta: **corre las tres herramientas**, busca a mano las palabras `unwrap`, `expect` y `unsafe` (por ejemplo con `grep -rn`, un comando que busca texto dentro de los archivos, o con la búsqueda del editor) y lee cada `clone()` con una pregunta: ¿qué préstamo evita? Si el asistente no sabe justificar un bloque `unsafe`, no se acepta.

> **En la práctica.** La biblioteca estándar de Rust usa exactamente esta técnica. Si abres la documentación de `split_at_mut` en [doc.rust-lang.org/std](https://doc.rust-lang.org/std/primitive.slice.html#method.split_at_mut) y pulsas el botón `source`, verás una función con firma segura y, adentro, un bloque `unsafe` con `from_raw_parts_mut`, igual que `partir_en_dos`, y un comentario que explica por qué es correcto. Lo mismo ocurre con `Vec`, `String`, `Rc` y `Mutex`. Esa es la evidencia de que «encerrar lo inseguro» funciona: millones de programas usan esas funciones sin escribir `unsafe`, y cuando aparece un fallo, hay un solo lugar donde buscar.

## Lo que te llevas

**Encerrar lo inseguro en un módulo pequeño con una interfaz segura.** `unsafe` no apaga el compilador: añade cinco permisos (desreferenciar un puntero crudo, llamar a una función `unsafe`, usar un `static mut`, implementar un rasgo `unsafe` y leer un campo de una `union`) y deja a quien lo escribe la promesa de que no hay comportamiento indefinido. Esa promesa se mantiene pequeña: el bloque `unsafe` lleva un `// SEGURIDAD:` que la prueba, y la función que lo envuelve es segura y no se puede usar mal; si no se puede garantizar, se declara `unsafe fn`. La FFI usa el mismo patrón: `unsafe extern "C"` declara lo que C tiene y una envoltura segura (`CString`, comprobaciones) lo esconde; si lo que se ofrece hacia afuera no puede comprobar sus argumentos, la función se declara `unsafe extern "C" fn`; hacia afuera, `extern "C"` y `#[unsafe(no_mangle)]` ofrecen Rust a C, a Python con `ctypes` o a un módulo de PyO3. Las macros escriben código antes de compilar: declarativas con `macro_rules!`, procedurales con una función de Rust. Y elegir Rust es elegir sus ventajas (sin recolector, sin errores de memoria) y pagar su curva de aprendizaje: vale la pena donde esas ventajas importan. El curso termina aquí; el analizador de Gonzalo lee el registro de la noche de Black Friday, cuenta las 14.100 peticiones malas, lo hace en paralelo, corre en el navegador y se importa desde Python, y solo hay `unsafe` en un lugar, pequeño y explicado.

## Pruébate

### Pruébate

- **¿Qué cinco cosas permite `unsafe` que el código seguro no permite?**
  Respuesta: Desreferenciar un puntero crudo, llamar a una función `unsafe` (incluidas las de C), acceder a una variable `static mut`, implementar un rasgo `unsafe` y acceder a un campo de una `union`.
- **¿Qué sigue verificando el compilador dentro de un bloque `unsafe`?**
  Respuesta: Todo lo demás: los tipos, el verificador de préstamos y los límites de los arreglos. `unsafe` no apaga el compilador; solo agrega los cinco permisos.
- **¿Qué es el comportamiento indefinido y por qué es peor que un error normal?**
  Respuesta: Es romper una regla del lenguaje: desde ahí, cualquier cosa puede pasar (un fallo, un resultado equivocado, una vulnerabilidad), y el compilador optimiza suponiendo que no ocurre, así que el daño aparece lejos de la línea culpable.
- **¿Qué es una función «no sólida» (*unsound*)?**
  Respuesta: Una función que dice ser segura (no es `unsafe fn`) pero que, con algún uso permitido, puede causar comportamiento indefinido. Es el error grave de una abstracción segura mal escrita.
- **¿Por qué `CString::new` puede fallar?**
  Respuesta: Porque C termina el texto en el primer byte cero, y si el texto de Rust trae un cero en el medio, C lo vería más corto de lo que es. `CString::new` agrega el cero final y rechaza los que están en medio.
- **¿Qué hacen `extern "C"` y `#[unsafe(no_mangle)]` en una función de Rust?**
  Respuesta: `extern "C"` la declara con la convención de llamada de C; `no_mangle` conserva su nombre en el binario (Rust normalmente lo altera) para que C, Python o cualquier otro lenguaje la encuentren.
- **¿Cuál es la diferencia entre una macro declarativa y una procedural?**
  Respuesta: La declarativa (`macro_rules!`) se escribe como un `match` de patrones sobre el código, dentro del mismo crate. La procedural es una función de Rust, en su propio crate, que recibe y devuelve tokens: derivación, atributo o con forma de función.
- **¿Cuándo eliges Rust y cuándo Go?**
  Respuesta: Rust cuando hay que controlar la memoria sin pausas de recolector, embeber el código en otro lenguaje, llegar al navegador con WebAssembly o garantizar la ausencia de errores de memoria. Go para servicios de red, herramientas de línea de comandos e infraestructura, donde pesan escribir pronto y desplegar un solo binario.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué reglas exactamente rompe un programa que tiene comportamiento indefinido en Rust, y dónde están enumeradas?
   Pista: busca «behavior considered undefined» en la Referencia de Rust.
2. ¿Qué es `MaybeUninit` y para qué sirve?
   Pista: busca «MaybeUninit» en la documentación de `std::mem`.
3. ¿Qué hace `cbindgen` y cuándo se prefiere frente a escribir la cabecera de C a mano?
   Pista: busca «cbindgen» en GitHub.
4. ¿Qué problema resuelve el crate `bindgen` y en qué se diferencia de `cbindgen`?
   Pista: busca «rust-lang bindgen».
5. ¿En qué casos una `macro_rules!` no es higiénica (por ejemplo con nombres de funciones o de campos) y cómo se evita el choque?
   Pista: busca «macro_rules hygiene» y «`$crate`» en la Referencia de Rust.
6. ¿Qué tipos de comportamiento indefinido no detecta Miri, aunque el programa tenga `unsafe`, y por qué depende de las pruebas que lo ejecuten?
   Pista: busca «Miri limitations» en el README de rust-lang/miri.

## Para saber más

### Para saber más

- [El libro de Rust: Rust inseguro](https://doc.rust-lang.org/book/ch20-01-unsafe-rust.html) · las cinco acciones de unsafe y cómo encapsularlas, en inglés
- [El Rustonomicon](https://doc.rust-lang.org/nomicon/) · el libro oscuro de unsafe: UB, Send y Sync, la FFI y el manejo de memoria, en inglés
- [La referencia de Rust: macros](https://doc.rust-lang.org/reference/macros-by-example.html) · cómo funcionan macro_rules! y las procedurales, en inglés
- [La guía de ediciones: edición 2024](https://doc.rust-lang.org/edition-guide/rust-2024/index.html) · unsafe extern, unsafe_op_in_unsafe_fn y static mut, en inglés
- [PyO3: la guía del usuario](https://pyo3.rs/) · módulos de Python escritos en Rust, en inglés
- [Maturin](https://www.maturin.rs/) · compilar y publicar módulos de Rust para Python, en inglés
- [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/) · cómo diseñar una interfaz segura y agradable, en inglés

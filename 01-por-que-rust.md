---
titulo: "Por qué Rust: los errores de memoria de C y C++"
curso: "Rust"
posicion: "Capítulo 01 de 11"
url: https://aaramirez.github.io/rust/01-por-que-rust.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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

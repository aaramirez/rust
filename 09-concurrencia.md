---
titulo: "Concurrencia sin miedo"
curso: "Rust"
posicion: "Capítulo 09 de 11"
url: https://aaramirez.github.io/rust/09-concurrencia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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

---
titulo: "Rust en la web: WebAssembly"
curso: "Rust"
posicion: "Capítulo 10 de 11"
url: https://aaramirez.github.io/rust/10-webassembly.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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

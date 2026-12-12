---
titulo: "Herramientas: rustup, cargo y compañía"
curso: "Rust"
posicion: "Capítulo 03 de 11"
url: https://aaramirez.github.io/rust/03-herramientas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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

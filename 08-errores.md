---
titulo: "Errores con `Result` y el operador `?`"
curso: "Rust"
posicion: "Capítulo 08 de 11"
url: https://aaramirez.github.io/rust/08-errores.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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

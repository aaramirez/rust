---
titulo: "`unsafe`, FFI y cuándo elegir Rust"
curso: "Rust"
posicion: "Capítulo 11 de 11"
url: https://aaramirez.github.io/rust/11-unsafe-y-ffi.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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

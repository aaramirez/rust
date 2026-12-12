---
titulo: "Traits, genéricos, closures e iteradores"
curso: "Rust"
posicion: "Capítulo 07 de 11"
url: https://aaramirez.github.io/rust/07-traits-y-genericos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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

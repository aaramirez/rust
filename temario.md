---
titulo: "Tabla de contenido"
curso: "Rust"
url: https://aaramirez.github.io/rust/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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

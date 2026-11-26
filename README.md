# Bastión Huellas · Refuerzo de Microsoft Access

Juego educativo de refuerzo para Bases de Datos I. Una veterinaria abre con su base vacía y los datos sucios vienen por
ella: quien juega arma las defensas tal como se hace en Access, nivel por nivel, y al final descarga la base que defendió
en un archivo `.accdb` real.

https://mariadsalazar.github.io/refuerzo-microsoft-access/

## Objetivos de aprendizaje

Al terminar el juego, el estudiante:

1. Elige el tipo de dato adecuado para cada campo según el uso del dato (identificar, calcular, cobrar, ordenar, marcar).
2. Aplica las propiedades de campo justas para cada regla del negocio: clave principal, requerido, indexado sin
   duplicados, regla de validación y valor predeterminado.
3. Crea relaciones uno a varios y decide cuándo exigir integridad referencial y cuándo usar las opciones en cascada.
4. Escribe consultas de selección y de actualización con la sintaxis de Access (comodines `*`, fechas entre `#`,
   `BETWEEN`, `AND`, parámetros) y lee el aviso de filas afectadas antes de confirmar.
5. Diseña un formulario de carga con el control adecuado para cada campo, lo vincula con un subformulario y lo usa
   para registrar datos reales.
6. Reconoce y corrige los mensajes de error más frecuentes de Access.

## Contenidos

| Nivel | Tema | Lo que se hace |
|---|---|---|
| 1 · Los tipos | Tipos de datos | Asignar Texto corto, Número, Moneda, Fecha/Hora o Sí/No y ver qué les pasa a los datos al entrar |
| 2 · Las propiedades | Propiedades de campo | Poner los escudos justos: lo malo rebota y lo bueno entra |
| 3 · El puente | Relaciones | Unir las tablas por el campo correcto y elegir integridad y cascadas según lo que pide el negocio |
| 4 · El lago de consultas | SQL en Access | Completar consultas `SELECT` y `UPDATE` que atrapen exactamente las filas pedidas |
| 5 · La ventanilla | Formularios | Armar el formulario, vincular el subformulario y atender a una fila de clientes |
| 6 · Revoltijo | Errores de Access | Reparar a contrarreloj los líos más comunes de la semana |

## Dinámica

- Se entra con nombre y apellido. No hay cuentas ni contraseñas.
- Cada nivel se desbloquea al resolver el anterior y da de una a tres estrellas según los errores cometidos.
- El progreso queda guardado en el navegador del equipo; se puede cerrar y seguir después.
- Duración aproximada: entre 25 y 40 minutos.

## Evidencia para el docente

Al terminar, el juego entrega dos archivos:

- **Certificado PNG** con el nombre, las estrellas de cada nivel, la fecha y un código de verificación. Es lo que se sube
  a la tarea.
- **Huellas.accdb**, una base de Access real con las tablas, reglas, relación, consultas y formularios que se trabajaron.

El código del certificado se comprueba en la página `#revisar` del mismo juego con la clave que tiene el docente.

## Privacidad y seguridad

- No usa servidores, cookies, analítica ni servicios de terceros. No envía ningún dato: el nombre y el progreso quedan
  solo en el almacenamiento local del navegador.
- Política de seguridad de contenido estricta: el sitio no puede conectarse a ninguna dirección externa.
- El contenido de cada nivel va cifrado y solo se abre al resolver el anterior.

## Requisitos

- Un navegador actualizado (Chrome, Edge, Firefox o Safari), en computadora o celular.
- Para abrir `Huellas.accdb`: Microsoft Access 2016 o posterior.
- Si la red no permite abrir sitios `github.io`, el docente puede entregar el juego como un solo archivo HTML que funciona
  sin internet.

## Estructura

| Archivo | Contenido |
|---|---|
| `index.html` | Página del juego |
| `app.js` | Lógica del juego |
| `datos.js` | Contenido cifrado de los niveles y de la base final |
| `estilos.css` | Estilos |

## Referencias

- Microsoft. *Introducción a los tipos de datos y propiedades de campo*. Soporte de Microsoft 365.
- Microsoft. *Guía de relaciones de tablas*. Soporte de Microsoft 365.
- Microsoft. *Referencia de SQL de Access*. Microsoft Learn.
- Silberschatz, A., Korth, H. F. y Sudarshan, S. (2020). *Database System Concepts* (7.ª ed.). McGraw-Hill.

## Aviso

Juego educativo, no afiliado a Microsoft. «Microsoft Access» es una marca de Microsoft y se menciona solo para indicar
qué se practica. Todos los dibujos, sonidos y datos de ejemplo son propios del juego.

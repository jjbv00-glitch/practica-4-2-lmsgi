# Casos de prueba del formulario de alta

Pruebas ejecutadas con Chromium sobre `formulario.html`. Para cada caso se parte de estos datos: Ana Prueba, `ana@example.com`, `+34 666 777 888`, `12/05/1990` y contraseña de prueba `Taller123`. Todos los datos son de ejemplo.

| Caso | Qué se probó | Qué ocurrió | Captura |
|---|---|---|---|
| 01. Alta completa | Se introdujeron los datos de ejemplo. Se rellenaron número de empleado, URL y observaciones. Se eligieron departamento y turno, se marcaron dos áreas y se adjuntó un PDF. | Se mostró el aviso de datos válidos. El turno permite una opción y las casillas permiten varias. | [01](evidencias/4_1_01_completo.png) |
| 02. Correo vacío | Se dejó vacío el correo. | Chromium bloqueó el alta y llevó el foco al correo. | [02](evidencias/4_1_02_correo_vacio.png) |
| 03. Teléfono incorrecto | Se escribió `abc123`. | Chromium rechazó el formato y llevó el foco al teléfono. | [03](evidencias/4_1_03_telefono.png) |
| 04. Fecha futura | Se introdujo `01/01/2027`. | Chromium rechazó la fecha porque supera el límite. | [04](evidencias/4_1_04_fecha_futura.png) |
| 05. Solo campos obligatorios | Se dejó vacío el bloque del taller y se usó `Taller12`, de ocho caracteres. | Se mostró el aviso de datos válidos. | [05](evidencias/4_1_05_minimos.png) |
| 06. Contraseña corta | Se escribió `Taller1`, de siete caracteres. | Chromium bloqueó el alta y señaló la longitud mínima. | [06](evidencias/4_1_06_contrasena.png) |
| 07. Persona menor de edad | Se introdujo `01/06/2010`. | Chromium rechazó la fecha porque supera el límite. | [07](evidencias/4_1_07_menor.png) |
| 08. Correo sin formato válido | Se escribió `ana` en el campo de correo. | Chromium indicó que faltaba la arroba. | [08](evidencias/4_1_08_correo_formato.png) |

Tras «Saltar al contenido», Tab recorre todos los campos y los botones. Las flechas cambian el turno y Espacio marca una casilla. «Limpiar» restablece los controles. El [árbol de accesibilidad de Chromium](evidencias/4_1_accesibilidad_chromium.txt) muestra las etiquetas y los grupos.

[Nu HTML Checker](evidencias/nu_formulario.json) revisó el archivo final de forma local y devolvió cero errores y cero avisos. Durante las pruebas, Chromium no envió ninguna petición POST.

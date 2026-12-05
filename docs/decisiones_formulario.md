# Decisiones del formulario de alta

El formulario sirve para dar de alta a una persona del taller en Workshop Manager. La prueba se hace con datos de ejemplo. El navegador comprueba las reglas HTML y muestra un aviso si todos los campos son válidos. La página no envía ni guarda los datos.

| Requisito | Atributo HTML | Qué comprueba el navegador | Qué comprobaría el servidor | Casos |
|---|---|---|---|---|
| Nombre obligatorio | `type="text"` y `required` | Que se ha escrito un valor | Que llegue un nombre válido | 01 y 05 |
| Correo obligatorio con formato válido | `type="email"` y `required` | Que el campo tenga un correo con formato válido | Que el formato sea válido y si el correo ya está registrado | 01, 02 y 08 |
| Teléfono español | `type="tel"`, `required` y `pattern` | Que respete el formato +34 666 777 888 | Que el valor recibido respete ese mismo formato | 01 y 03 |
| Fecha de nacimiento no futura y mayor de 18 años | `type="date"`, `required` y `max` | Que la fecha esté dentro del límite de la práctica | Que la edad sea válida el día del alta | 01, 04 y 07 |
| Contraseña de ocho caracteres como mínimo | `type="password"`, `required` y `minlength="8"` | Que tenga como mínimo ocho caracteres | Que el valor recibido cumpla la longitud mínima | 05 y 06 |
| Datos opcionales del taller | `number`, `url`, `select`, `radio`, `checkbox`, `textarea` y `file` | Comprueba el número y la URL si se rellenan. Deja elegir un turno y varias áreas. El selector ofrece PDF | Que las opciones sean válidas y que el archivo recibido sea realmente un PDF | 01 y 05 |

Para la práctica del 21 de noviembre de 2026, el límite del HTML se ha fijado en el 20 de noviembre de 2008. La fecha de la demostración explica ese valor. En una aplicación que siguiera en uso habría que actualizar el límite.

Cada campo tiene su etiqueta. Las instrucciones de formato están junto al campo y se enlazan con `aria-describedby`. `fieldset` y `legend` indican qué controles forman un grupo.

# DemoTG

Aplicación Flask de demostración que administra un registro de animales y protege sus rutas con clave de API y lista de orígenes.

| | |
|---|---|
| Trabajo de grado | Detección de vulnerabilidades de la configuración de seguridad en aplicaciones Flask mediante el uso de pruebas de mutación |
| Autores | Harold Andrés Montaño Hurtado y Juan Steban Veloza Guevara |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2025 |
| Repositorios del trabajo | [cors_cfg_security](https://github.com/cardel-trabajos-de-grado/C23-cors_cfg_security) (generador de mutantes), [Prueba2](https://github.com/cardel-trabajos-de-grado/C23-Prueba2) (caso de estudio que cita el documento), [DemoTG](https://github.com/cardel-trabajos-de-grado/C23-DemoTG) (aplicación Flask con base de datos), [EJ_FlaskAPP](https://github.com/cardel-trabajos-de-grado/C23-EJ_FlaskAPP) (ejemplo de Flask), [MutPy_ej](https://github.com/cardel-trabajos-de-grado/C23-MutPy_ej) y [MutPy_SimpleTests](https://github.com/cardel-trabajos-de-grado/C23-MutPy_SimpleTests) (ejemplos con MutPy), [Pdf_TG](https://github.com/cardel-trabajos-de-grado/C23-Pdf_TG) (comparación de metodologías) |
| Repositorio original | [Juan0419/DemoTG](https://github.com/Juan0419/DemoTG) |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C23-configuracion-web/ |

## De qué trata

El trabajo usa pruebas de mutación para detectar fallas en la configuración de seguridad de aplicaciones Flask. DemoTG es una de las aplicaciones de ejemplo. El documento del trabajo no la cita por su nombre: su caso de estudio es Prueba2. Su configuración vive en clases aparte, con los mismos atributos que modifica el generador de mutantes de cors_cfg_security.

## Cómo funciona

`configuration/configuration.py` define `CORSConfig`, con ocho atributos de CORS, y `AppConfig`, con la clave de API. La función `verify_api_key` exige que la cabecera `x-api-key` coincida con esa clave y que `Origin` esté en la lista de orígenes. Si algo falla, la respuesta es 401.

| Método y ruta | Qué hace | Pide clave |
|---|---|---|
| `GET /` | Muestra la tabla de animales en HTML | No |
| `GET /animals-json` | Devuelve los animales en JSON | Sí |
| `POST /add_animal` | Agrega un animal | Sí |
| `PUT /update/<id>` | Actualiza un animal | Sí |
| `DELETE /delete/<id>` | Elimina un animal | Sí |

Para agregar o actualizar se envía un JSON con los campos `Nombre`, `Especie` y `Peso`.

## Ramas

La rama principal tiene la versión más reciente de la aplicación, con la configuración en clases y las pruebas de `/animals-json`. Para ver los ensayos de mutación conviene mirar [DemoTG-addSecurity](https://github.com/cardel-trabajos-de-grado/C23-DemoTG/tree/DemoTG-addSecurity), que se separó en agosto de 2024 y llega hasta octubre. Trae lo siguiente:

| Archivo | Contenido |
|---|---|
| `modifier.py` | Busca una variable en un archivo de configuración y cambia su valor con el módulo `ast` |
| `one_conf.py`, `test/test_security.py` | Función sobre la configuración de producción y la prueba que comprueba que `TESTING` sea falso |
| `debugging_test.py` | Llama a MutPy y a unittest desde Python |
| `README.md` | Órdenes de MutPy y notas sobre el depurador `pdb` |

Esa rama no tiene la verificación de orígenes ni `requirements.txt`.

## Tecnologías

Python, Flask 2.3.3, Flask-Cors 3.0.10, MySQL y unittest.

## Estructura del repositorio

```
App.py                           rutas y verificación de acceso
configuration/configuration.py   clases de configuración
templates/                       páginas HTML
test_app.py                      pruebas
requirements.txt
```

## Cómo ejecutarlo

Los pasos salen del código y no se volvieron a probar.

1. Instalar las dependencias. `App.py` importa dos paquetes que no están en `requirements.txt`:

   ```bash
   pip install -r requirements.txt
   pip install flask-mysqldb flask-socketio
   ```
2. Crear en MySQL la base `flaskanimals` con la tabla `animals`, cuyas columnas son `idanimals`, `animalname`, `species` y `weight`. El repositorio no trae el script.
3. Ajustar en `App.py` los datos de conexión.
4. Ejecutar `python App.py`, que abre el puerto 3000. Las pruebas se corren con `python -m unittest test_app`.

Las pruebas cubren el acceso desde los dos orígenes permitidos, el rechazo de un origen desconocido y los métodos HTTP de `/animals-json`. Son las mismas comprobaciones de la tabla 6.1 del documento, que las reporta como aprobadas.

## Limitaciones

- La página principal enlaza a `/edit/<id>`, ruta que `App.py` no define.
- El botón de eliminar usa un enlace común (`GET`), mientras que la ruta solo acepta `DELETE`. El formulario para agregar tampoco envía la clave ni el JSON que la ruta espera.

## Licencia

El repositorio no declara licencia.

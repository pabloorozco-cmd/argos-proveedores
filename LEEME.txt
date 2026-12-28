# Argos · Portal provisional de proveedores

App provisional para proveedores y transportistas de Argos Guatemala, hecha con Streamlit y Supabase.
Es un puente mientras se construye la version definitiva dentro de ARGOS Pulse. No toca Odoo.

## Que hace

| Quien | Que puede hacer |
|---|---|
| Proveedor | Registrar su empresa, subir sus documentos, cargar facturas (XML de la FEL) y ver que se le pago y que se le debe |
| Transportista | Lo mismo, mas su flota (unidades y pilotos), el enlace de cada piloto y asignar unidad y piloto a cada viaje |
| Piloto | Con su enlace personal y un PIN: ver sus viajes, avisar que salio y registrar la entrega con fotos |
| Personal de Argos | Invitar personas, revisar empresas y documentos, aprobar flota, aprobar o rechazar facturas, registrar pagos, crear viajes y ver la bitacora |

## Como entra cada quien

- **Nadie se registra solo.** Argos crea una invitacion: un enlace de un solo uso que vence a las 72 horas. La persona pone su contraseña (12 caracteres o mas).
- **Contraseña olvidada:** Argos crea un enlace nuevo en Invitaciones, "Cambiar una contraseña".
- **Piloto:** el transportista genera su enlace y se lo manda por WhatsApp. La primera vez crea un PIN de 4 numeros. Cinco errores lo bloquean; un enlace nuevo lo destraba.
- **Primer usuario de Argos:** se crea una sola vez desde la pantalla de entrada, con el codigo `BOOTSTRAP_CODE` de los secretos.

## Seguridad, en corto

- La base esta cerrada por defecto: todas las tablas tienen RLS sin politicas y las llaves publicas no tienen permisos. Solo la app, con su llave de servidor, lee y escribe.
- Los archivos viven en un deposito privado y se abren solo desde la app.
- Ninguna clave esta en el codigo: todas van en los secretos de Streamlit. El archivo `.streamlit/secrets.toml` esta en `.gitignore`.
- Las contraseñas las guarda Supabase. De los enlaces y del PIN se guarda solo la huella.
- Cada accion deja rastro en la bitacora: quien, que y cuando.
- El XML de las facturas se lee con `defusedxml`. Las fotos se achican y se les quitan los datos ocultos.

## Publicarla en Streamlit Community Cloud

1. En Supabase, proyecto **argos-proveedores**, Project Settings, API Keys: copiar la URL, la llave publica y la llave secreta.
2. En Supabase, Authentication, Sign In / Providers: apagar "Allow new users to sign up".
3. En share.streamlit.io: New app, este repo, rama `main`, archivo `app.py`.
4. En Advanced settings, Secrets, pegar los seis nombres de `.streamlit/secrets.toml.example` con sus valores.
5. Desplegar. Con la direccion final de la app, corregir `APP_URL` en Secrets.
6. Abrir la app y crear el primer usuario de Argos con el `BOOTSTRAP_CODE`.

## Lo que queda mas simple que en el diseño

- Sin modo sin señal: el piloto necesita internet para registrar la entrega.
- Sin lector del codigo de la licencia: se cargan los datos y las fotos, y Argos los revisa.
- La firma de quien recibe es una foto del comprobante firmado.
- Los pagos los registra Argos a mano. No hay ordenes de compra ni lectura de Odoo.
- No manda correos: los enlaces los copia y los manda una persona.

## Pruebas

```
python tests/test_puras.py       # validaciones y lectura de la factura
python tests/test_columnas.py    # el codigo contra el esquema
python tests/test_pantallas.py   # recorrido de las pantallas con una base de mentira
```

## Carpetas

- `app.py`: la entrada y las tres puertas.
- `core/`: configuracion, base de datos, ingreso, archivos, validaciones y lectura de la FEL.
- `vistas/`: proveedor, piloto y panel de Argos.
- `sql/`: el esquema, tal como se aplico en Supabase.

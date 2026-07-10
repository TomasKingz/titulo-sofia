# Configuración

## Formspree (formulario de archivo audiovisual)

`formularios/archivo-audiovisual.html` usa Formspree solo para enviar los **metadatos y enlaces** generados por Cloudinary después de que todos los archivos se subieron correctamente. Formspree nunca recibe los archivos binarios.

### Dónde reemplazar el endpoint

En el bloque `<script>` del archivo, cerca de la configuración de Cloudinary:

```js
const FORM_ENDPOINT = "TU_ENDPOINT_DE_FORMSPREE";
```

Reemplaza el placeholder por el endpoint público de tu formulario de Formspree (por ejemplo `https://formspree.io/f/xxxxxxx`).

### Qué datos se envían

- `nombre_o_seudonimo`
- `consentimiento` (`"Aceptado"`)
- `cantidad_archivos`
- Por cada archivo subido, campos numerados desde `1`:
  - `archivo_1_url` (la `secure_url` de Cloudinary)
  - `archivo_1_tipo`
  - `archivo_1_formato`
  - `archivo_2_url`, `archivo_2_tipo`, `archivo_2_formato`, etc.

No se envían archivos, URLs temporales locales (`blob:`), el nombre original del archivo ni `public_id`.

### Notas de seguridad

- El endpoint de Formspree es público y puede permanecer en el frontend.
- No incluyas claves privadas, tokens ni credenciales en este archivo ni en el código.
- Los archivos permanecen alojados en Cloudinary; Formspree solo recibe sus enlaces (`secure_url`) y metadatos asociados.

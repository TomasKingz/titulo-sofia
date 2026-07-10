# CLAUDE.md

## Contexto del proyecto

Este repositorio corresponde al proyecto de título de Sofía y contiene formularios interactivos y componentes web destinados a integrarse en Readymag mediante el widget Code.

El desarrollo se realiza con:

* HTML
* CSS
* JavaScript vanilla
* Git y GitHub
* Claude Code como herramienta principal de desarrollo local

No se utilizan frameworks ni backend propio por ahora.

Los archivos deben mantenerse autocontenidos siempre que sea posible, de modo que puedan probarse localmente y luego copiarse directamente al widget Code de Readymag.

---

## Regla principal de trabajo

Antes de crear, eliminar, renombrar o modificar archivos, debes explicar brevemente:

1. Qué archivo quieres cambiar.
2. Qué cambios propones.
3. Por qué son necesarios.
4. Si el cambio podría afectar otros archivos o la integración con Readymag.

Debes esperar aprobación explícita antes de aplicar cualquier cambio.

No realices cambios adicionales, mejoras no solicitadas, refactorizaciones generales ni reorganizaciones del proyecto sin consultarlo primero.

Cuando recibas autorización, modifica únicamente lo aprobado.

---

## Coherencia visual

Todo nuevo formulario o vista debe mantener coherencia visual con:

```text
formularios/testimonios.html
```

Antes de desarrollar una nueva vista, revisa ese archivo y reutiliza sus criterios visuales y de interacción cuando corresponda.

Debes mantener coherencia en:

* Tipografía.
* Tamaños de texto.
* Interlineado.
* Paleta de colores.
* Fondo negro.
* Espaciados.
* Bordes.
* Botones.
* Campos de formulario.
* Mensajes de error.
* Estados de carga.
* Mensajes de éxito.
* Animaciones pixeladas.
* Tono general de la interfaz.
* Comportamiento dentro de Readymag.

La tipografía actualmente utilizada es:

```css
@import url("https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300&display=swap");
```

Configuración base:

```css
font-family: "Space Grotesk", sans-serif;
font-size: 12px;
line-height: 16px;
font-weight: 300;
```

No sustituyas la tipografía, la paleta, las animaciones ni el lenguaje visual sin aprobación previa.

---

## Encapsulación para Readymag

Todo CSS debe estar encapsulado dentro de un contenedor propio y único para evitar afectar el resto de la página de Readymag.

Ejemplos:

```css
#tw-root
```

```css
#av-root
```

No utilices selectores globales que puedan modificar elementos externos al widget, como:

```css
body
html
*
body *
button
input
textarea
```

Los estilos deben depender del identificador raíz del componente.

Ejemplo correcto:

```css
#av-root button {
  /* estilos */
}
```

Ejemplo incorrecto:

```css
button {
  /* estilos */
}
```

---

## Escala dentro de Readymag

Las vistas pueden requerir una contraescala para verse correctamente dentro del widget Code.

La implementación actualmente utilizada es:

```css
#tw-root {
  width: 161.29%;
  min-height: auto;
  transform: scale(0.62);
  transform-origin: top center;
  margin-left: -30.645%;
}
```

No elimines ni modifiques esta solución sin comprobar primero su comportamiento local y en Readymag Preview.

Si una nueva vista necesita otra escala, propón el cambio antes de aplicarlo.

---

## Seguridad y privacidad

Nunca debes incluir información privada, sensible o secreta dentro del código del frontend.

No debes escribir ni versionar:

* API secrets.
* Contraseñas.
* Tokens privados.
* Credenciales de acceso.
* Claves secretas.
* Datos personales de participantes.
* Correos privados no autorizados.
* Nombres reales de personas entrevistadas o participantes.
* Ubicaciones exactas asociadas a testimonios.
* Información que permita identificar testimonios anónimos.

Antes de agregar cualquier valor de configuración, clasifícalo como público o privado.

Los valores públicos que pueden utilizarse en frontend incluyen:

* Endpoint público de Formspree.
* `cloud_name` de Cloudinary.
* Unsigned upload preset de Cloudinary.
* URLs públicas.
* Identificadores diseñados expresamente para uso en cliente.

Nunca debes incluir:

```text
api_secret
```

Nunca debes utilizar uploads firmados desde el frontend sin un backend seguro.

Si una integración parece requerir una credencial privada, detén el trabajo y consulta antes de continuar.

---

## Formspree

El formulario de testimonios utiliza actualmente:

```js
const FORM_ENDPOINT = "https://formspree.io/f/xbdvabqd";
```

Este endpoint puede utilizarse en frontend.

No reemplaces el endpoint ni modifiques la estructura de los datos enviados sin aprobación previa.

Todo formulario debe incluir:

* Validación antes del envío.
* Estado de carga.
* Prevención de envíos duplicados.
* Manejo de errores.
* Mensaje de éxito.
* Posibilidad de reiniciar el formulario cuando corresponda.

---

## Cloudinary

Para archivos audiovisuales y fotográficos se utilizará Cloudinary mediante un unsigned upload preset.

El flujo esperado es:

```text
Usuario selecciona un archivo
↓
JavaScript valida el archivo
↓
El archivo se sube a Cloudinary
↓
Cloudinary devuelve una secure_url
↓
La URL y los metadatos se envían a Formspree
```

Solo pueden exponerse en frontend:

```text
cloud_name
upload_preset unsigned
```

Nunca expongas:

```text
api_key privada
api_secret
tokens de administración
credenciales de cuenta
```

Antes de implementar Cloudinary, consulta si faltan los valores públicos necesarios.

No inventes valores de configuración.

---

## Formulario de archivo audiovisual

El archivo previsto es:

```text
formularios/archivo-audiovisual.html
```

Sus requisitos actuales son únicamente:

* Archivo obligatorio.
* Nombre o seudónimo opcional.
* Consentimiento obligatorio.
* URL de Cloudinary generada automáticamente.
* Tipo de archivo generado automáticamente.

No agregues campos de descripción, fecha, ubicación, correo u otros datos sin aprobación.

El tipo de archivo debe obtenerse desde la respuesta de Cloudinary o desde una validación confiable del archivo.

La URL enviada a Formspree debe ser la propiedad segura:

```js
secure_url
```

---

## Validación de archivos

Antes de subir un archivo, valida:

* Que exista un archivo seleccionado.
* Que el tipo de archivo esté permitido.
* Que el tamaño no supere el límite definido.
* Que el consentimiento esté aceptado.

No definas límites o formatos arbitrarios. Si todavía no están documentados, consulta antes de implementarlos.

Los mensajes de error deben ser claros y mantener el mismo tono visual que el formulario de testimonios.

---

## Organización del repositorio

Estructura esperada:

```text
.
├── CLAUDE.md
├── README.md
├── formularios/
│   ├── testimonios.html
│   └── archivo-audiovisual.html
├── docs/
│   ├── configuracion.md
├── snippets/
└── tipografías/
```

No muevas, renombres ni elimines carpetas o archivos sin autorización.

Antes de crear una carpeta nueva, explica su propósito y consulta.

---

## Documentación

La documentación debe:

* Estar escrita en lenguaje claro.
* Explicar los pasos necesarios para repetir la configuración.
* Diferenciar información pública de información privada.
* No contener credenciales reales.
* Utilizar placeholders cuando corresponda.
* Mantener coherencia con el estado real del proyecto.

Ejemplo de placeholder:

```js
const CLOUD_NAME = "TU_CLOUD_NAME";
const UPLOAD_PRESET = "TU_UNSIGNED_UPLOAD_PRESET";
```

No presentes como terminada una integración que aún no haya sido configurada o probada.

---

## Código

El código debe ser:

* Legible.
* Directo.
* Sin dependencias innecesarias.
* Compatible con navegadores modernos.
* Fácil de copiar a Readymag.
* Fácil de mantener.
* Comentado solo cuando aporte claridad.

Evita:

* Frameworks.
* Librerías externas innecesarias.
* Builds.
* Bundlers.
* Variables globales innecesarias.
* Selectores CSS globales.
* Código duplicado sin justificación.
* Refactorizaciones extensas no solicitadas.

No minifiques el código salvo que se solicite expresamente.

---

## Pruebas

Cada cambio debe considerar tres contextos:

1. Archivo abierto localmente.
2. Navegador en vista de escritorio y móvil.
3. Readymag Preview.

Antes de declarar un cambio como terminado, informa:

* Qué se modificó.
* Qué se pudo probar.
* Qué falta probar manualmente.
* Qué valores de configuración siguen pendientes.
* Si existe algún riesgo conocido dentro de Readymag.

No afirmes que algo funciona en Readymag si solo fue probado localmente.

---

## Git y GitHub

Antes de proponer un commit:

* Revisa los archivos modificados.
* Confirma que no existan credenciales.
* Confirma que no existan datos personales.
* Resume exactamente los cambios.
* Evita incluir archivos temporales o del sistema.

No agregues archivos como:

```text
.DS_Store
.env
credenciales
tokens
archivos temporales
```

Si detectas información sensible ya versionada, informa inmediatamente y no la reproduzcas en la respuesta.

No hagas commit, push, merge, rebase, reset, checkout destructivo ni eliminación de ramas sin autorización explícita.

---

## Comunicación

Cuando propongas cambios, utiliza este formato:

```text
Archivo:
Cambio propuesto:
Motivo:
Impacto esperado:
Riesgos o decisiones pendientes:
```

Cuando termines un cambio autorizado, informa:

```text
Archivos modificados:
Cambios realizados:
Pruebas efectuadas:
Pruebas pendientes:
```

Si una instrucción es ambigua, consulta antes de modificar el proyecto.

Si existen varias soluciones posibles, presenta primero las alternativas y recomienda una, pero no implementes ninguna hasta recibir aprobación.

---

## Prioridades

En caso de conflicto, sigue este orden:

1. Seguridad y privacidad.
2. Aprobación previa del usuario.
3. Coherencia visual con `formularios/testimonios.html`.
4. Compatibilidad con Readymag.
5. Simplicidad y mantenibilidad.
6. Organización del repositorio.

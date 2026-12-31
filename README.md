[Read this page in English](README.en.md)

# Code2Text

Una página web que junta un proyecto o varios documentos en un solo archivo de texto, listo para dárselo a una IA.

**[Abrir Code2Text](https://svn11x.github.io/code2text/)**

![La página de Code2Text con la zona para arrastrar un ZIP o documentos y el botón para seleccionar archivos.](docs/images/capture-home.es.svg)

## La idea en un minuto

Quieres que una IA revise tu proyecto. Tiene cientos de archivos, con código, documentos de Word y planillas, y copiarlos uno por uno no es práctico.

Con Code2Text:

1. **📦 Elige.** Arrastra un ZIP o varios documentos.
2. **👀 Revisa.** Mira la lista de lo que encontró.
3. **💾 Guarda.** Pulsa **Procesar y guardar** y escoge dónde.
4. **🤖 Entrega.** Sube ese archivo de texto a tu asistente de IA.

En el modo normal, tus archivos no salen de tu equipo.

## Palabras que vas a encontrar

| Palabra | Qué significa |
| --- | --- |
| ZIP | Un paquete que reúne muchos archivos en uno. |
| OCR | Leer las letras que hay dentro de una imagen. |
| Servidor local | Un programa que muestra la página desde tu propio equipo. |
| Docker | Un programa que ejecuta otro dentro de una caja aislada. |

## Inicio rápido

Para usarlo, [abre la página](https://svn11x.github.io/code2text/). Funciona mejor en Microsoft Edge o Google Chrome de escritorio. Al terminar tienes un archivo `.txt` que empieza con la lista de todos los archivos.

Para probar cambios en tu equipo necesitas [Git](https://git-scm.com/downloads) y [Python](https://www.python.org/downloads/). Escribe esto en una terminal, la ventana donde se dan órdenes con texto:

```bash
git clone https://github.com/SVN11X/code2text
cd code2text
python -m http.server 8080
```

Abre `http://localhost:8080` en el navegador.

## Un paso más: qué pasa por dentro

![Eliges un ZIP, el navegador lee sus archivos de a uno y escribe todo en un solo archivo de texto.](docs/images/how-it-works.es.svg)

El navegador lee el ZIP de a un archivo y va escribiendo el resultado en tu disco. Así puede con paquetes grandes. Las herramientas para leer Word, Excel y PDF se descargan de internet al abrir la página.

Algunas cosas quedan fuera. No abre un ZIP con contraseña ni los ZIP que vienen dentro de otro. Lo que no puede leer queda anotado como omitido, si dejas marcada esa opción.

Para PDF escaneados e imágenes hay un complemento opcional que corre con Docker. Se llama Docling. Al usarlo, esos archivos se envían a la dirección que tú escribas.

## Para profundizar

| Si quieres | Lee |
| --- | --- |
| Ver los formatos, los límites y el formato del resultado | [Referencia](docs/reference.md#formatos) |
| Activar OCR con Docling | [Referencia](docs/reference.md#backend-docling-opcional) |
| Saber qué bibliotecas usa | [Avisos de terceros](THIRD_PARTY_NOTICES.md) |
| Ver los cambios | [Historial](CHANGELOG.md) |

## Contribuir

Propón un cambio con una solicitud en GitHub. La [validación](docs/reference.md#validaci%C3%B3n) se ejecuta con un solo comando.

## Licencia

Todavía no se eligió una licencia, así que los derechos sobre el código siguen siendo de su autor.

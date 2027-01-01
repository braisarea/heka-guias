# heka-guias

Catálogo de guías de lectura para **Heka**, una app Android que funciona como biblioteca personal y compañero de lectura **sin spoilers**: indicas por qué capítulo vas y solo te enseña los personajes, lugares y notas que ya conoces.

Desde la app se puede ver este catálogo y añadir una guía a un libro de la biblioteca.

## ⚠️ Las guías cuentan la historia completa

Cada guía recoge personajes, lugares y notas **de todo el libro, hasta el final**, cada uno con el capítulo en que aparece. No están pensadas para leerlas directamente: Heka las importa y solo muestra lo que corresponde al capítulo por el que vas. **Si abres un archivo de la carpeta `guias/`, te encontrarás el desenlace.**

`indice.json` sí se puede mirar sin miedo: solo dice de qué libro es cada guía y cuántos elementos trae, nunca su contenido.

## Qué hay aquí

| Archivo | Qué es |
|---|---|
| `indice.json` | La lista de guías: libro, autor, títulos alternativos, claves de Open Library, autor de la guía, hasta qué capítulo llega, cuántos personajes, lugares y notas trae, archivo, tamaño y SHA-256. |
| `guias/` | Un archivo por guía, en formato `heka-guia` versión 1 (JSON). |
| `LICENSE` | Texto completo de la licencia CC BY 4.0. |
| `.gitattributes` | `* -text`: Git no cambia los finales de línea (ver más abajo). |

## Guías disponibles

| Libro | Autor | Guía de | Capítulos | Personajes | Lugares | Notas |
|---|---|---|---|---|---|---|
| Alicia en el país de las maravillas | Lewis Carroll | Heka | Completa | 22 | 9 | 30 |
| El maravilloso mago de Oz | L. Frank Baum | Heka | Completa | 23 | 15 | 45 |

## Proponer una guía

1. **Escríbela con tus palabras.** No copies texto del libro, de una traducción ni de otras webs: las descripciones y las notas tienen que ser tuyas.
2. Usa el formato `heka-guia` versión 1. Lo más fácil es partir de una de las guías de `guias/` (sabiendo que te destripará ese libro) y probar la tuya en Heka con **Importar guía**: la app la valida entera y dice qué falla y en qué elemento.
3. Pon tu nombre en el campo `autor` de la guía. Si el libro está en Open Library, añade la clave de la obra (`/works/OL…W`) en `clavesOpenLibrary`; mejor una clave segura que varias dudosas, porque una adaptación con otro capitulado recibiría una guía que no es suya.
4. Envíala como *pull request* (o abre un *issue* con el archivo) en la carpeta `guias/`. El nombre del archivo solo puede llevar minúsculas sin tildes, cifras y guion bajo, y terminar en `.json` (por ejemplo, `la_isla_del_tesoro.json`).

Al proponer una guía aceptas publicarla con la licencia de abajo y con tu nombre como autor. Quien mantiene el repositorio la revisa, genera de nuevo `indice.json` y la publica.

## Licencia

Las guías se publican con la licencia **[Creative Commons Atribución 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.es)**. Puedes copiarlas, adaptarlas y compartirlas, también con fines comerciales, siempre que **cites al autor de cada guía** (el campo `autor` del archivo, que también aparece como `autorGuia` en el índice), enlaces la licencia e indiques si has hecho cambios. El texto legal completo está en `LICENSE`.

Los títulos y los nombres de personajes y lugares pertenecen a sus obras; las guías solo los mencionan para describirlas.

## No es oficial

Este catálogo **no es oficial** ni está afiliado, patrocinado ni aprobado por los autores de los libros, sus herederos, sus editoriales o sus traductores. Tampoco por Open Library: las claves de `clavesOpenLibrary` solo sirven para reconocer de qué obra es cada guía.

## Privacidad

Heka solo descarga `indice.json` y los archivos de `guias/`. No envía nada de tu biblioteca ni de tu lectura.

## Para quien mantiene el repositorio

- **No quites `.gitattributes`.** Con `* -text`, Git guarda los archivos tal cual. Si en Windows cambiara los finales de línea, el SHA-256 del índice no coincidiría con lo que descarga la app y esta rechazaría la guía.
- **Después de añadir o cambiar una guía, genera de nuevo el índice** desde el repositorio de Heka (pasa cada guía por el mismo validador que la app):

  ```
  .\gradlew.bat testDebugUnitTest --tests "com.heka.app.data.guia.IndiceCatalogoTest" -Pcatalogo=<carpeta de heka-guias> -PescribirIndice
  ```

  Sin `-PescribirIndice`, solo comprueba que el índice coincide con los archivos.
- Sube el índice y las guías en el mismo *commit*. Aun así, durante unos minutos después de publicar, la app puede recibir el índice nuevo con la guía antigua (o al revés) por las cachés de GitHub; en ese caso pide intentarlo de nuevo pasados unos minutos.

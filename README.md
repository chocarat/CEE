# CEE · Toma de datos

> **Aviso.** Esta aplicación se ha creado para uso personal de su autor y se publica tal cual, sin garantía de ningún tipo. Quien la utilice lo hace bajo su exclusiva responsabilidad. El autor no responde de los daños, pérdidas de datos o perjuicios derivados de su uso, ni de la exactitud de los documentos que genera, que debe revisar y firmar el técnico competente. No sustituye al criterio profesional ni a la normativa aplicable.

PWA para tomar datos in situ del Certificado de Eficiencia Energética de edificios existentes y generar un Word de apoyo.

**Abrir la app:** https://chocarat.github.io/CEE/index.html

## Qué hace
- Recoge los datos generales del certificado: expediente, peticionario, dirección del edificio o elemento, referencia catastral y tipo.
- Registra la visita en una única ficha de inspección: ACS, acabados y envolvente, huecos, electricidad y renovables.
- Anota los huecos uno a uno (ventanas, puertas, lucernarios, escaparates) y calcula la superficie por orientación.
- Permite marcar las fotos (mano alzada, flecha, círculo, recuadro) y hacer ráfagas de fotos.
- Genera un Word con los datos y las fotografías para pasarlos después al programa de certificación.
- Muestra una vista previa en pantalla del documento antes de generar el Word.
- Funciona sin conexión una vez instalada. Solo la generación del Word y la vista previa necesitan internet, para cargar las librerías.
- Sincroniza con una carpeta (OneDrive) para trabajar entre móvil y ordenador.

## Cómo funciona

### Sin servidor
No hay cuenta ni servidor propio. La app se descarga desde GitHub Pages y todos los datos se guardan en el navegador del dispositivo (IndexedDB). Es independiente del resto de apps de la suite, aunque comparten dominio.

### Un CEE, una visita
Cada **CEE** corresponde a un certificado, con tres tipos: edificio residencial completo, pequeño terciario o vivienda individual dentro de un edificio. El tipo adapta la ficha: en terciario aparece la actividad del local, y en residencial los dormitorios, el lavadero y, para el edificio completo, el número de viviendas.

### Qué se anota in situ
- **Vivienda o local:** planta, superficie útil si se conoce y tipología.
- **ACS:** tipo, estado, antigüedad, capacidad y marca, con foto de la etiqueta del equipo.
- **Envolvente:** suelo, muros de fachada y cubierta, con cámara de aire y aislamiento. Si no se sabe, queda «Por defecto», que es la opción que usa el programa de certificación cuando no hay datos.
- **Huecos:** tipo, dimensiones, cantidad, marco, vidrio, persiana, fachada y orientación. Se pueden duplicar para los huecos parecidos.
- **Electricidad:** potencia contratada estimada, con foto del cuadro o de la factura.
- **Renovables:** fotovoltaica y solar térmica, con sus datos básicos.

### Vista previa
El botón **Vista previa** (en Inicio y en Datos generales) genera el Word y lo muestra en pantalla, a ancho completo y con zoom, sin guardar ni descargar nada. Desde la vista previa se puede cerrar o generar el Word. Es una representación aproximada: el aspecto exacto es el del archivo .docx abierto en Word.

### Carga ligera
La lista de CEE es solo un índice. Los datos completos de cada CEE se cargan al abrirlo y se guardan por separado. Así la app arranca rápido aunque haya muchos certificados con fotos.

### Fotos
Las fotos se reducen para que la app y el Word no pesen demasiado. Con una carpeta de guardado elegida, los originales a resolución completa se guardan en `Fotos`, con una subcarpeta por expediente. Las fotos de una ráfaga que no se asignan a ninguna ficha se descartan de la app al cerrarla, pero los originales permanecen en la carpeta.

### Carpeta de guardado
En Ajustes se elige una carpeta, normalmente dentro de OneDrive. La app escribe en ella:
- Los Word generados, opcionalmente en una subcarpeta por expediente.
- Los originales de las fotos.
- La copia automática (`cee-autocopia.json`).
- La carpeta `Intercambio`, con un JSON por CEE.

### Tres tipos de copia
| Copia | Contenido | Para qué sirve |
|---|---|---|
| Copia automática | Ajustes y lista de CEE | Recuperar la estructura |
| Exportar JSON | Copia completa, con todos los CEE y fotos | Copia de seguridad total |
| Intercambio | Un JSON por CEE (`cee-….json`) | Pasar el trabajo entre dispositivos |

### Trabajar en varios dispositivos
Los datos generales se rellenan cómodamente en el ordenador y la visita se hace en el móvil. Con **Sincronizar con la carpeta**, la app lee los JSON de `Intercambio` y trae los CEE nuevos o actualizados. El servicio de sincronización de archivos (OneDrive, FolderSync) mueve los JSON entre dispositivos.

## Instalación
En Chrome, abre la dirección y pulsa **Instalar** en la barra de direcciones (ordenador) o **Añadir a pantalla de inicio** (móvil).

## Archivos
| Archivo | Función |
|---|---|
| `index.html` | La app completa |
| `sw.js` | Funcionamiento sin conexión |
| `manifest.json` | Datos de instalación e iconos |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Iconos |
| `guia.pdf` | Guía de uso (botón ? de la app) |

## Historial de versiones
### v2.1
- Vista previa en pantalla del documento antes de generar el Word (botones «Vista previa» junto a «Generar Word»).
- Aviso de uso en «Acerca de».
- Guía de uso ilustrada y actualizada.

### v2.0
- Registro y ajustes ligeros.
- Datos de cada CEE cargados al abrirlo y guardados por separado.
- Intercambio con un JSON por CEE.
- Fotos no asignadas a fichas descartadas al cerrar la ráfaga (los originales quedan en la carpeta).

### v1.x
- Versiones iniciales (sin documentar).

## Autor y licencia
© 2026 Javier Peña Alcalde. Licencia MIT.
Usa [docx](https://github.com/dolanmiu/docx) (MIT) para generar el Word y [docx-preview](https://github.com/VolodymyrBaydalka/docxjs) (Apache-2.0) para la vista previa.

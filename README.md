# Guía de Sincronización: Anki + Git (CrowdAnki)

Este repositorio contiene las tarjetas de Anki versionadas en formato JSON. Sigue estos pasos para descargar el mazo por primera vez, importarlo a tu aplicación y mantenerlo actualizado con Git.

---

## 🛠️ Configuración Inicial (Solo la primera vez)

1. **Instalar CrowdAnki en Anki:**
   * Abre Anki.
   * Ve a: Herramientas > Complementos > Descargar complemento.
   * Introduce el código: 1788670778
   * Haz clic en Aceptar y reinicia Anki para activar el plugin.

2. **Clonar este repositorio:**
   Abre tu terminal en Arch Linux y ejecuta los siguientes comandos para descargar el proyecto:
   
   > git clone <URL_DE_ESTE_REPOSITORIO>
   > cd <NOMBRE_DE_LA_CARPETA>

---

## 📥 IMPORTAR (Bajar cambios de Git a Anki)
*Haz esto al iniciar tu sesión de estudio si hay cambios nuevos en el repositorio remoto que quieras repasar.*

1. **Actualizar tu carpeta local desde la terminal:**
   
   > git pull origin main

2. **Cargar los cambios en Anki:**
   * Abre Anki.
   * Ve a la barra superior y selecciona: Archivo > Importar.
   * Navega hasta la carpeta de este repositorio y selecciona el archivo .json principal del mazo.
   * **Nota:** CrowdAnki actualizará el contenido de las tarjetas automáticamente SIN perder tu progreso de repaso, intervalos ni tu historial de estudio personal.

---

## 📤 EXPORTAR (Subir tus cambios de Anki a Git)
*Haz esto cuando crees tarjetas nuevas, corrijas errores de ortografía o agregues notas y quieras guardarlas en el repositorio Git.*

1. **Exportar desde Anki hacia tu repositorio:**
   * En Anki, ve a: Archivo > Exportar.
   * En el desplegable de Formato, selecciona: CrowdAnki JSON representation.
   * En el desplegable de Mazo, selecciona el mazo específico de este proyecto.
   * **Crucial:** Elige como ruta de destino la carpeta local de este repositorio Git.

2. **Confirmar y subir los cambios desde la terminal:**
    Ejecuta estos comandos en tu terminal para enviar los cambios a Git:
   
   > git add .
   > git commit -m "Añadidas o modificadas tarjetas de un tema"
   > git push origin main

---


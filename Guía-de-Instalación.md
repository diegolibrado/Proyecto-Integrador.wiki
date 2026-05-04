# Guía de Instalación y Configuración

Sigue estos pasos para ejecutar la aplicación del Estudio de Moda Payo-Vallecano.

---

## 1. Requisitos Previos

Para garantizar que las versiones de los programas sean compatibles, asegúrate de tener las mínimo las siguientes versiones:

*   **Java**: Versión 21.0.9 LTS.
*   **MySQL**: Versión 9.6.0.
*   **Eclipse**: Versión 2025-09 (4.37.0).

---

## 2. Configuración de la Base de Datos

1.  Abre **MySQL Workbench** (o tu terminal de preferencia).
2.  Crea el esquema principal escribiendo lo siguiente en un nuevo script:

>_CREATE DATABASE Payo-Vallecano;_
        
3.  **Importar Tablas**: Con el archivo `Base de Datos (script)` en la carpeta `Bases de Datos` del repositorio, lo ejecutamos en MySQL y tendremos las tablas ya en nuestro ordenador.

---

## 3. Configuración del Proyecto en Eclipse 

1.  **Descargar**: Descargamos el proyecto del repositorio en nuestro ordenador.
2.  **Importar**:
    *   En Eclipse, ve a File -> Open Projects from File System -> Directory -> Buscamos el proyecto donde lo hayamos descargado.
3.  **Configurar el Build Path**:
    *   Hacemos clic derecho en el proyecto -> 'Properties' -> 'Java Build Path'.
    *   En la pestaña 'Libraries', asegúrate de que el conector de MySQL esté añadido. Si no aparece, debemos arrastrar el archivo .jar a la carpeta, darle clic derecho y seleccionar build path, y estara listo.
4.  **Conexión**: Revisa la clase 'Modelo' (en el paquete modelo) y ajusta tu 'usuario' y 'contraseña' de MySQL si son distintos a los originales.

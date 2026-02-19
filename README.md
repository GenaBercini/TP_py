# Sistema de Gestión de Promociones - Proyecto Acedemico

Este proyecto consiste en un sistema informático desarrollado en Python para gestionar descuentos y promociones en los locales de un reconocido shopping de la ciudad de Rosario.

## Descripción General

El sistema conecta a tres actores principales: el **Administrador** del shopping, los **Dueños de Locales** y los **Clientes**. Su objetivo principal es facilitar la creación, aprobación y utilización de ofertas comerciales, respetando las políticas del centro comercial y segmentando los beneficios según la categoría de los clientes.

## Roles y Funcionalidades

### 1. Administrador
Es el encargado de la gestión global y el cumplimiento de las políticas comerciales.
*   **Gestión de Locales y Usuarios**: Crea los perfiles de los locales y las cuentas de acceso para sus dueños.
*   **Moderación de Ofertas**: Aprueba o deniega las promociones propuestas por los dueños de los locales.
*   **Novedades**: Publica novedades dirigidas a segmentos específicos de clientes (con fecha de expiración automática).
*   **Reportes**: Accede a reportes gerenciales para monitorear la utilización de los descuentos en todo el shopping.

### 2. Dueños de Locales
Gestionan las ofertas de sus propios comercios.
*   **Creación de Promociones**: Definen las ofertas con sus condiciones (fechas, días válidos, descripción, categoría de cliente requerida).
*   **Gestión de Solicitudes**: Aprueban o rechazan las solicitudes de descuento realizadas por los clientes en el momento de la compra.
*   **Monitoreo**: Visualizan reportes sobre el uso de sus promociones.

### 3. Clientes
Usuarios finales que disfrutan de los beneficios.
*   **Registro**: Crean su propia cuenta utilizando un correo electrónico y contraseña.
*   **Búsqueda de Ofertas**: Consultan locales y visualizan las promociones vigentes disponibles para su categoría.
*   **Uso de Promociones**: Solicitan la aplicación de descuentos ingresando el código del local y seleccionando la oferta deseada.
*   **Novedades**: Reciben noticias y comunicados filtrados por su nivel de cliente.

## Características del Sistema

### Promociones
Cada oferta se define por:
*   **Vigencia**: Rango de fechas (desde/hasta).
*   **Días permitidos**: Días específicos de la semana (Lunes a Domingo) en los que aplica.
*   **Categoría objetivo**: Nivel de cliente requerido para acceder.
*   **Descripción**: Detalle del beneficio (ej. "20% pago contado", "2x1").

### Categorización de Clientes
El sistema asigna automáticamente una categoría al cliente ('Inicial', 'Medium', 'Premium') basada en su historial de uso de promociones.
*   **Premium**: Accede a **todas** las promociones y novedades (Premium + Medium + Inicial).
*   **Medium**: Accede a promociones y novedades **Medium** e **Inicial**.
*   **Inicial**: Accede solo a promociones y novedades **Inicial**.

## Stack Tecnológico
*   **Lenguaje**: Python
*   **Persistencia**: Archivos binarios (uso de biblioteca `pickle` y `os` pathing).
*   **Interfaz**: Consola (CLI) con menús interactivos.

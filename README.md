# Especificación — GOLDVE Dashboard Hybrid

## 1. Qué es

GOLDVE Dashboard Hybrid es el panel híbrido del ecosistema GOLDVE: un monolito PHP que inyecta su configuración en una aplicación de página única (SPA, «Ecosystem Manager»), de modo que servidor y cliente comparten una sola fuente de configuración. Combina la API heredada del ecosistema con endpoints derivados de constantes, la capa Web3 del ecosistema y un conjunto de utilidades de seguridad acompañado de sus propias pruebas. Resuelve la convivencia, en un solo despliegue, del panel de gestión, la API y la experiencia de usuario del ecosistema.

## 2. Estado

Proyecto **rescatado, reparado y probado en 2026-11**: las reparaciones de su capa de datos y de codificación quedaron verificadas en las pruebas del rescate, realizadas contra una base de datos con datos sembrados; las reparaciones y sus pruebas constan en el archivo interno del autor. El proyecto conserva copias anidadas de varios de sus módulos, que forman parte de su estado real y se mantienen tal cual. Las credenciales de los archivos de configuración viajan como marcadores.

## 3. Arquitectura y componentes

- **Shell híbrido PHP→JS:** el servidor compone la página e inyecta la configuración del sistema en la aplicación cliente al servirla.
- **SPA «Ecosystem Manager»:** aplicación de página única con enrutador propio que presenta el panel y los módulos del ecosistema.
- **Backend API:** la API heredada del ecosistema (datos del sistema, datos del usuario, registro de preventa y de conexiones) más endpoints alimentados desde constantes (tokens fiduciarios y datos metodológicos).
- **Capa de acceso a datos:** conexión y consultas a la base de datos del ecosistema para los endpoints.
- **Inicialización del sistema:** módulo que arranca la configuración GOLDVE en el cliente.
- **Utilidades de seguridad:** sanitización de entradas, limitación de tasa y seguimiento de transacciones, con su batería de pruebas propia.
- **Capa Web3:** gestión de billetera y de la cadena, e integración con los contratos del ecosistema.
- **Capa de configuración:** configuración del backend por entornos, con las credenciales como marcadores y el nombre de la base de datos enmascarado.

Flujo de datos: el shell sirve la SPA con la configuración ya inyectada; la SPA consulta la API del backend para los datos del sistema y del usuario; la capa Web3 interactúa con los contratos desde el navegador, y las utilidades de seguridad protegen las entradas y las operaciones en el cliente.

## 4. Stack tecnológico

- **Lenguajes:** PHP, JavaScript, HTML y CSS; SQL para el esquema.
- **Base de datos:** MySQL / MariaDB.
- **Web3:** interacción con contratos inteligentes en el navegador (billetera del visitante).
- **Configuración:** archivos de configuración por entorno y variables de entorno.

## 5. Capacidades demostradas

- Inyección de configuración servidor→cliente en un único despliegue híbrido.
- API del ecosistema funcional y probada contra base de datos con datos sembrados.
- Utilidades de seguridad con pruebas propias ejecutables: sanitización de entradas, limitación de tasa y seguimiento de transacciones.
- Datos fiduciarios y metodológicos servidos por la API.
- Inicialización completa del sistema en el cliente y gestión del ecosistema desde la SPA.

## 6. Custodia del código

El código fuente de este proyecto permanece en custodia interna del autor, por contener la historia operativa del sistema. Esta especificación es el registro público del trabajo realizado. El código está disponible para revisión técnica en un contexto profesional, bajo acuerdo entre las partes.

## 7. Créditos y licencia

Desarrollado por Edson Manuel Solorzano Belisario · CriptoInversiones
Autor: https://criptoinversiones.net
Donaciones: https://paypal.me/Edson1usd
Billetera de desarrollador verificada (BABT · BNB Chain): 0x1C59F50EF273f4C940Fd184097C19aDE92433F49

El código de este proyecto se licencia bajo GPLv3 o posterior, conforme al estándar de la casa. Esta especificación se publica bajo los mismos términos de atribución: puede citarse, enlazarse y reproducirse reconociendo la autoría de Edson Manuel Solorzano Belisario · CriptoInversiones.

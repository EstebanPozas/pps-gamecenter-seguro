# PPS - GameCenter Seguro

## Descripción del sistema
GameCenter es una aplicación web de reseñas de videojuegos donde los usuarios pueden registrarse, iniciar sesión, publicar reseñas, comentar y valorar videojuegos. También cuenta con roles de usuario y administrador para la gestión del contenido.

## Tipo de aplicación
Aplicación web desarrollada con arquitectura cliente-servidor, utilizando PHP y base de datos relacional.

## Riesgos de seguridad definidos

### 1. Inyección SQL
Un atacante podría manipular consultas a la base de datos si no se validan correctamente los datos de entrada.

### 2. Robo de sesiones
Un atacante podría interceptar o reutilizar cookies de sesión para acceder a cuentas de usuarios.

### 3. Cross-Site Scripting (XSS)
Un usuario malicioso podría insertar scripts en comentarios o reseñas que se ejecuten en el navegador de otros usuarios.

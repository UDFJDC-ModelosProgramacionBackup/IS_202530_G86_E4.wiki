# Informe de Resultados de Pruebas y Correcciones Aplicadas

## Resumen
Después de realizar un conjunto de pruebas de seguridad en la aplicación **Divi Pay**, se identificaron varias vulnerabilidades que comprometían la integridad y seguridad del sistema. A continuación, se describen las incidencias detectadas y las acciones correctivas implementadas.

---

## 1. IDOR en Grupos de Pago
**Descripción:**  
Se detectó una vulnerabilidad del tipo *Insecure Direct Object Reference (IDOR)* en los grupos de pago. Un usuario que no pertenecía a un grupo podía visualizar los gastos del mismo, accediendo directamente a recursos restringidos mediante manipulación del identificador.

**Corrección:**  
Se implementó un control de acceso basado en el contexto del usuario autenticado, validando la pertenencia al grupo antes de permitir la visualización de los gastos. Se añadieron pruebas unitarias y de integración para prevenir futuras regresiones.

---

## 2. Inyección SQL en el Módulo de Login
**Descripción:**  
Durante las pruebas de entrada se identificó una vulnerabilidad de *SQL Injection* en el formulario de inicio de sesión, permitiendo la ejecución de consultas no autorizadas.

**Corrección:**  
Se actualizaron las consultas SQL a consultas preparadas (parametrizadas) y se aplicó una validación estricta de los datos de entrada. Además, se reforzaron las políticas de registro y monitoreo de intentos fallidos.

---

## 3. Error al Registrar Usuarios (Versión de bcrypt)
**Descripción:**  
La versión del módulo *bcrypt* utilizada en el servidor presentaba incompatibilidades que impedían el registro exitoso de nuevos usuarios.

**Corrección:**  
Se actualizó la dependencia a una versión estable y compatible con el entorno actual. Posteriormente, se realizaron pruebas de regresión para confirmar el correcto funcionamiento del proceso de registro.

---

## 4. Validación de Correo en el Registro
**Descripción:**  
El formulario de registro no notificaba al usuario cuando el correo electrónico ingresado no era válido, lo que provocaba confusión y errores en el flujo de creación de cuenta.

**Corrección:**  
Se implementó una validación en el cliente y servidor que informa en tiempo real si el correo no cumple con el formato o dominio válido. También se añadió un mensaje claro de retroalimentación visible en la interfaz.

---

## Conclusión
Los errores fueron atendidos satisfactoriamente, mejorando tanto la seguridad como la experiencia de usuario.
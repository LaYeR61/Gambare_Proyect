# Requerimientos funcionales - Ganbare

Sistema de inventario y ventas para Ganbare (gorras, camisetas y tenis).

Roles: **Administrador** y **Empleado**.

## Autenticación y usuarios

| ID | Requerimiento |
|---|---|
| RF01 | El sistema debe permitir registrar usuarios con nombre, email y contraseña (mínimo 6 caracteres). |
| RF02 | El sistema debe guardar las contraseñas encriptadas con bcrypt. |
| RF03 | El sistema debe impedir registrar dos usuarios con el mismo email. |
| RF04 | El sistema debe permitir iniciar sesión y entregar un token JWT con vencimiento. |
| RF05 | El sistema debe proteger las rutas privadas: sin token válido, no hay acceso. |
| RF06 | El sistema debe manejar dos roles: Administrador y Empleado. |
| RF07 | Solo el Administrador debe poder crear, editar y eliminar usuarios. |

## Inventario

| ID | Requerimiento |
|---|---|
| RF08 | Registrar un producto con nombre, categoría (gorra, camiseta o tenis), talla, color, precio y cantidad. |
| RF09 | Consultar la lista de productos y buscar por nombre o categoría. |
| RF10 | Editar los datos de un producto. |
| RF11 | Eliminar un producto (solo el Administrador). |
| RF12 | Mostrar una alerta cuando un producto tenga poco stock. |

## Compras y proveedores

| ID | Requerimiento |
|---|---|
| RF13 | Registrar, consultar, editar y eliminar proveedores (nombre, teléfono, email, dirección). |
| RF14 | Registrar una compra a un proveedor con los productos, cantidades y costo. |
| RF15 | Aumentar el stock del inventario automáticamente al registrar una compra. |
| RF16 | Consultar el historial de compras por proveedor. |

## Clientes

| ID | Requerimiento |
|---|---|
| RF17 | Registrar un cliente con nombre, documento, teléfono y email. |
| RF18 | Consultar la lista de clientes y buscar por nombre o documento. |
| RF19 | Editar los datos de un cliente. |
| RF20 | Impedir registrar dos clientes con el mismo documento. |

## Contáctenos

| ID | Requerimiento |
|---|---|
| RF21 | Permitir que un visitante (sin iniciar sesión) envíe un mensaje con nombre, email y mensaje. |
| RF22 | Guardar los mensajes recibidos en la base de datos. |
| RF23 | Permitir que el Administrador consulte los mensajes y los marque como leídos. |

## Fuera de alcance por ahora

Producción, Ventas/Pedidos y Home (segunda etapa).

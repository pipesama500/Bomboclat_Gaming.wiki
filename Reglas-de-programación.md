# Reglas esenciales de programación

## Reglas para modelos

- Definir métodos útiles para la lógica de negocio, como calcular_total(), actualizar_stock().

## Reglas para vistas

- Las vistas se dividen claramente para clientes, administradores y autenticación:
  - core/views.py: Vistas de clientes.
  - admin_core/views.py: Vistas de administración.
  - auth/views.py: Registro y login.
- Toda vista debe estar asociada a una URL en el archivo urls.py correspondiente.

## Reglas para urls

- Toda ruta debe estar asociada a una vista.
- Dividir las rutas según el contexto: clientes, administradores y autenticación.

## Reglas para plantillas HTML

- Todas las plantillas deben extender de base.html para mantener consistencia.
- Evitar lógica compleja en las plantillas. Los cálculos deben manejarse en las vistas o modelos.
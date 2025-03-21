# 1. Logotipo

## Logotipo con nombre
![Bomboclat Gaming](https://github.com/user-attachments/assets/9bb2dc61-7ec6-4aca-97d2-1daa8b1b3bdc)  
## Logotipo solo
![Bomboclat Gaming (1)](https://github.com/user-attachments/assets/eb7cc209-9e48-4eb8-ba0b-2819f859669d)


# 2. Modelo Verbal Definitivo

## Descripción General  
Nuestra tienda es un sistema web desarrollado en Django para la venta de accesorios gamer. Este proyecto permite a los usuarios realizar compras de productos de manera sencilla y a los administradores gestionar los pedidos, el inventario de la tienda y el proceso de envíos.  

## Alcance del Proyecto  
El proyecto tendra las siguientes funcionalidades:  
- **Registro y autenticación de usuarios:** Permitiendo diferenciar entre clientes y administradores.  
- **Navegación y visualización de productos:** Se podran ver los productos disponibles y filtrar por medio de herramientas que se proporcionen en la aplicacion.  
- **Carrito de compras:** Los clientes podran agregar y gestionar productos antes de realizar el pedido.  
- **Gestión de pedidos:** Los administradores podran ver y modificar el estado del pedido (**Pendiente**, **Enviado**, **Finalizado**), y los clientes podran consultar el estado de sus pedidos.  
- **Gestión de envíos:** El cliente podran seleccionar el método de envío (**domicilio** o **recogida en tienda**), y los administradores gestionaran la información de entrega.  
- **Administración de productos:** Crear, editar y eliminar productos según las necesidades del inventario.  
- **Visualización de métricas básicas:** Se podran visualizar distintas metricas que ayuden a los administradores con su negocio.  

## Actores Involucrados
- **Clientes potenciales**
  - Usuarios no registrados que pueden navegar por los productos.
- **Clientes:**  
  - Usuarios registrados que pueden navegar, agregar productos al carrito, realizar pedidos y consultar su estado.  
  - Pueden seleccionar el método de envío y gestionar la información necesaria para la entrega.  
- **Administradores:**  
  - Encargados de gestionar el inventario de productos y los pedidos realizados.  
  - Pueden actualizar los estados de los pedidos y gestionar el stock disponible.  
  - Manejan la información de envíos y controlan el proceso de entrega.  

## Beneficios de la Propuesta  
- **Expansión del negocio:** Permite a la tienda llegar a un público más amplio a nivel virtual, eliminando las limitaciones del espacio físico.  
- **Optimización de la gestión:** Los administradores tienen un control eficiente sobre el inventario, los pedidos realizados y el proceso de envíos.  
- **Comodidad para los usuarios:** Los clientes pueden realizar compras desde cualquier lugar y recibir actualizaciones del estado de sus pedidos y envíos.  
- **Mejora en la toma de decisiones:** Gracias al control de estados y las métricas de productos y envíos, se pueden evaluar estrategias de ventas y promociones.  
- **Control integral:** El manejo del sistema de envíos permite asegurar la correcta entrega de los productos y mejorar la experiencia del cliente.  


# 3. Diagrama de clases
![Bomboclat Gmg](https://github.com/user-attachments/assets/01b2bcc0-5c5b-44d7-8464-b27687146c1e)



# 4. Diagrama de arquitectura
![arq](https://github.com/user-attachments/assets/5560f6b7-4047-417e-8239-0d4702cfb2a8)



# Guia estilo de programación
- La estructura del proyecto debe seguir el standar de Django.
- Separar los componentes **cliente**, **admin** y **autenticación** en subcarpetas especificas dentro de templates.
- Evitar archivos innecesarios y mantener orden en el codigo.

## Convenciones de nombres
- **Clases y modelos**: Usar CamelCase, los nombres tienen que ser representativos a su funcion.
- **Varables y funciones**: Usar snake_case, los nombres tienen que ser representativos a su funcion.
- Evitar nombres de variables ambiguos (x, y, info, etc).

## Comentarios y documentación
- Evitar comentarios redundantes o innecesarios.
- Comentar solo cuando sea necesario.

## Estilo de codigo
- Línea en blanco entre funciones y métodos.
- Orden importaciones: Librarías de Python, Librerías Django, Modulos locales.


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


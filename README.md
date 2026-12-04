# Gestion-Productos-y-Pedidos-Tiendas-TUTI

Descripción:

TUTI es una aplicación de escritorio para administrar los productos y los pedidos de las tiendas TUTI. Permite registrar, buscar, editar y eliminar productos, organizarlos por categoría y sucursal, crear pedidos que descuentan el stock y consultar el historial de pedidos.

El proyecto se desarrolló con fines académicos y usa mapeo objeto-relacional (ORM) con JPA e Hibernate, de modo que los datos se manejan como objetos Java en lugar de escribir SQL a mano.

Tecnologías:

Java 17

Maven

Java Swing (interfaz gráfica)

Jakarta Persistence (JPA)

Hibernate ORM 6.6.13.Final

Base de datos H2 2.3.232

SLF4J 2.0.17

NetBeans como entorno de desarrollo

Funcionalidades:

La ventana principal tiene tres pestañas:

Productos: CRUD completo (crear, listar, buscar por nombre, actualizar y eliminar), con validaciones. No se puede eliminar un producto que ya forma parte de un pedido.

Pedidos: se agregan productos con su cantidad, se calcula el subtotal y el total, y se verifica el stock. Al guardar, se crean el pedido y sus detalles y se descuenta el stock, todo en una sola transacción.

Historial de pedidos: muestra los pedidos registrados con sus productos y permite eliminarlos.

Configuración:

Hibernate se configura por código en HibernateUtil.java:

URL de la base de datos: jdbc:h2:./tutidb (se crea un archivo local llamado tutidb). 

hibernate.hbm2ddl.auto = update: crea o actualiza las tablas automáticamente.

hibernate.show_sql = true: muestra en consola el SQL generado.

Las cinco entidades se registran con addAnnotatedClass.

Al iniciar, Main.java registra las categorías y las sucursales iniciales si la base de datos está vacía.

Cómo ejecutarlo:

Clona o descarga este repositorio.

Ábrelo en NetBeans con File > Open Project y espera a que Maven descargue las dependencias.

Haz clic derecho sobre Main.java y elige Run File para abrir la aplicación.

Para probar las consultas JPQL, haz clic derecho sobre PruebaConsultas.java y elige Run File. Los resultados aparecen en la ventana Output.

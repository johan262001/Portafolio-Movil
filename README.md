# Portafolio-Movil
Trabajo inicial en aplicaciones móvil 
---------------------------------------------------------------------
Buenas prácticas en TypeScript
R/
-
Tipado seguro:

Uno de los beneficios más importantes de TypeScript es que es un lenguaje tipado que permite definir los tipos de datos de las variables y funciones. Esto puede ayudar a reducir los errores y mejorar la calidad del código.
Al definir los tipos de datos, se puede detectar y corregir errores de manera más eficiente antes de que el código se ejecute.

Interfaces y Tipos:

Otra buena práctica en TypeScript es utilizar interfaces y tipos para definir las estructuras de datos. Las interfaces permiten definir la forma de un objeto y los tipos permiten definir el tipo de datos de una variable.
Al utilizar interfaces y tipos, se puede mejorar la legibilidad del código y reducir los errores.

Decoradores:

Los decoradores son una característica de TypeScript que permite agregar metadatos a una clase, propiedad, método o parámetro.
Pueden ser utilizados para implementar patrones de diseño, mejorar la legibilidad del código y mejorar la modularidad del código.

Genéricos:

Los genéricos son una característica de TypeScript que permite crear funciones, clases y tipos que funcionen con diferentes tipos de datos. Los genéricos pueden ser utilizados para crear funciones y clases más flexibles y reutilizables.

Async/Await:

El uso de async/await es una buena práctica en TypeScript para manejar tareas asíncronas. La función async permite que una función asincrónica devuelva una promesa y la palabra clave await se utiliza para esperar a que se resuelva la promesa.
El uso de async/await puede hacer que el código sea más fácil de leer y de mantener.



Frameworks desarrollo móvil 
-------------------------------------------------------------------------------
Flutter:

Flutter, desarrollado por Google, sigue siendo uno de los frameworks más populares gracias a su capacidad para crear aplicaciones nativas de alta calidad para iOS y Android desde una única base de código. Su potente motor de renderizado y la facilidad para crear interfaces de usuario atractivas lo convierten en una opción preferida por muchos desarrolladores.

React Native:

React Native, respaldado por Facebook, permite el desarrollo de aplicaciones móviles usando JavaScript y React. Su enfoque en componentes reutilizables y su amplia comunidad de desarrolladores hacen que sea una opción sólida para proyectos tanto grandes como pequeños

Ionic:

Ionic es un framework de código abierto que utiliza tecnologías web como HTML, CSS y JavaScript para construir aplicaciones móviles híbridas. Su capacidad para integrarse con Angular, React y Vue.js lo hace muy versátil y accesible para desarrolladores web que buscan expandirse al desarrollo móvil.

NativeScript:

NativeScript permite a los desarrolladores construir aplicaciones móviles nativas utilizando JavaScript, TypeScript o Angular. Su capacidad para acceder a las APIs nativas directamente desde el código JavaScript lo hace único y potente para crear aplicaciones con rendimiento nativo.

Django

En el lado del backend, Django sigue siendo una opción robusta. Este framework de Python destaca por su seguridad, escalabilidad y un conjunto completo de herramientas integradas.
Para proyectos que necesitan un backend sólido con desarrollo rápido y menos dependencias externas, Django sigue siendo una apuesta segura en 2025.
¿Quiénes deberían considerarlo? Desarrolladores de aplicaciones con requisitos de seguridad estrictos, como sistemas de gestión de contenido o plataformas de comercio electrónico.


Arquitectura móvil
-------------------------------------------------------------------------------
Los patrones arquitectónicos MVC, MVP y MVVM son ampliamente utilizados en el desarrollo de aplicaciones móviles para estructurar el código de manera eficiente, mejorar la mantenibilidad y separar responsabilidades. Aquí tienes una descripción breve de cada uno:
1. MVC (Model-View-Controller)
   
•	Descripción: Divide la aplicación en tres componentes principales:

	Model: Gestiona los datos y la lógica de negocio.
	View: Se encarga de la interfaz de usuario.
	Controller: Actúa como intermediario entre el modelo y la vista.

•	Ventajas:

	Fácil de implementar.
	Separación básica de responsabilidades.
 
•	Desventajas:

	En aplicaciones complejas, el Controller puede volverse demasiado grande (problema conocido como Massive Controller).
 
2. MVP (Model-View-Presenter)
    
•	Descripción: Similar a MVC, pero el Presenter reemplaza al Controller y tiene una relación más directa con la View:

	Model: Maneja los datos y la lógica.
	View: Muestra la interfaz y delega toda la lógica al Presenter.
	Presenter: Contiene la lógica de presentación y se comunica con el modelo y la vista.

•	Ventajas:

	La vista es más "tonta", lo que facilita las pruebas unitarias.
	Mejor separación de responsabilidades.
 
•	Desventajas:

	Puede haber más código "boilerplate" (repetitivo).
 
3. MVVM (Model-View-ViewModel)
   
•	Descripción: Introduce el ViewModel, que actúa como un puente entre el Model y la View:

	Model: Gestiona los datos y la lógica.
	View: Interfaz de usuario que observa los cambios en el ViewModel.
	ViewModel: Contiene la lógica de presentación y expone datos observables para la vista.

•	Ventajas:

	Ideal para aplicaciones con data binding (en Android, por ejemplo, con Jet pack).
	Facilita la reactividad y reduce el acoplamiento entre vista y lógica.
 
•	Desventajas:

	Curva de aprendizaje más pronunciada.
	Puede ser excesivo para aplicaciones simples.
 
¿Cuál elegir?

•	MVC: Útil para proyectos pequeños o cuando se busca simplicidad.

•	MVP: Adecuado para aplicaciones medianas con lógica de presentación más compleja.

•	MVVM: Ideal para aplicaciones modernas que requieren reactividad y data binding.


Componentes Frontend y Backend en Aplicaciones Móviles
------------------------------------------------------------------------------------
Una aplicación móvil moderna se compone de dos grandes partes: el frontend, que es la interfaz con la que interactúa el usuario, y el backend, que se encarga de la lógica, el procesamiento de datos y la conexión con bases de datos o servicios externos. Ambos trabajan en conjunto para ofrecer una experiencia funcional, fluida y segura.

• Frontend: La Cara Visible de la Aplicación

El frontend es la parte de la aplicación que se ejecuta en el dispositivo móvil. Aquí se desarrolla la interfaz de usuario (UI) y toda la lógica de interacción que el usuario experimenta directamente. Sus principales componentes incluyen:

Interfaz de Usuario (UI): 
Pantallas, botones, menús, formularios y cualquier otro elemento visual con el que el usuario puede interactuar.

Lógica de Navegación y Estado: 
Control de la transición entre pantallas, validación de formularios, y gestión del estado de la aplicación (por ejemplo, si un usuario está logueado o no).

Gestión de Datos Locales: 
Almacenamiento de información temporal o persistente en el dispositivo, usando bases de datos locales (como SQLite), almacenamiento compartido o archivos.

Conexión con el Backend: 
El frontend se comunica con el backend a través de APIs, enviando y recibiendo datos en formato JSON mediante protocolos seguros como HTTPS.

Notificaciones Push: 
Recepción y gestión de mensajes enviados desde el backend para alertar al usuario sobre eventos importantes.

Autenticación:
Lógica para iniciar sesión, registrarse, y mantener sesiones activas, utilizando métodos como correo y contraseña, redes sociales, o autenticación biométrica.

•	Backend: El Motor de la Aplicación

El backend es la parte del sistema que se ejecuta en un servidor remoto. Se encarga de procesar los datos, aplicar la lógica del negocio, y garantizar el correcto funcionamiento de la aplicación detrás de escena. Sus componentes principales son:

API (Interfaz de Programación de Aplicaciones): 
Es el canal a través del cual el frontend interactúa con el backend. Puede estar construida usando tecnologías REST o GraphQL.

Lógica de Negocio: 
Todas las reglas que definen cómo funciona la aplicación (por ejemplo, cómo calcular un total, validar un pago, o procesar una reserva).

Base de Datos: 
Aquí se almacena toda la información de la aplicación, como usuarios, productos, pedidos, mensajes, etc. Las bases de datos pueden ser relacionales (MySQL, PostgreSQL) o no relacionales (MongoDB, Firebase).

Autenticación y Seguridad: 
Control de acceso mediante sistemas de login, tokens de sesión (JWT), encriptación de datos y validación de permisos.

Almacenamiento de Archivos: 
Espacio para guardar imágenes, videos, documentos, etc., generalmente en servicios en la nube como AWS S3 o Firebase Storage.

Servicios de Terceros: 
Integraciones con otras plataformas, como sistemas de pago (Stripe, PayPal), servicios de geolocalización, o proveedores de email.

Envío de Notificaciones: 
Generación y envío de notificaciones push o correos electrónicos automatizados, en función de eventos dentro de la aplicación.


Como Emular una Aplicacion en Android Studio
---------------------------------------------------------------------
Android Studio es el entorno oficial para desarrollar aplicaciones Android. Una de sus principales ventajas es la posibilidad de probar tu aplicación sin necesidad de un dispositivo físico, utilizando un emulador. A continuación, se detallan los pasos para emular una aplicación en Android Studio.
1. Abrir el Proyecto en Android Studio
   
Para comenzar, abre Android Studio e inicia un proyecto nuevo o abre uno existente. Asegúrate de que el proyecto esté correctamente configurado y que compile sin errores.

2. Acceder al Device Manager
   
Una vez que el proyecto esté abierto, debes acceder al administrador de dispositivos virtuales, llamado Device Manager. Puedes hacerlo desde el menú superior:

•	Ir a Tools > Device Manager,
o
•	Hacer clic en el ícono de teléfono en la parte superior derecha de Android Studio.

3. Crear un Emulador (AVD)

Si aún no tienes un emulador configurado, deberás crear uno:
1.	Haz clic en el botón "Create Device".
2.	Selecciona un modelo de dispositivo (por ejemplo, Pixel 5).
3.	Elige la versión de Android que deseas emular, descargándola si es necesario (por ejemplo, Android 13 o Android 12).
4.	Configura las opciones adicionales si lo deseas (nombre, orientación, tamaño de pantalla, etc.).
5.	Haz clic en "Finish" para crear el dispositivo virtual.
   
4. Iniciar el Emulador

Después de crear el emulador, aparecerá en la lista de dispositivos disponibles. Haz clic en el botón de "Play" para iniciar el emulador. Esto abrirá una ventana con el sistema Android funcionando como en un teléfono real.

5. Ejecutar la Aplicación
   
Con el emulador en funcionamiento, vuelve a Android Studio y sigue estos pasos:
1.	Haz clic en el botón "Run" (flecha verde) ubicado en la barra superior.
2.	Selecciona el emulador como dispositivo de destino.
3.	Android Studio compilará la aplicación y la instalará automáticamente en el emulador.
Una vez finalizado el proceso, la aplicación se abrirá en el emulador, lista para ser probada.

6. Interactuar con la App
   
Puedes usar el mouse para simular toques, el teclado para introducir texto, y los controles laterales del emulador para simular acciones como rotar la pantalla, ajustar el volumen o simular llamadas.



3 frameworks que quisiera aprender y porque 
---------------------------------------------------------------------------------
El primero es Flutter, un framework desarrollado por Google que permite crear aplicaciones móviles, web y de escritorio desde una sola base de código. Me interesa aprender Flutter porque ofrece un alto rendimiento, una interfaz moderna y una gran ventaja: el desarrollo multiplataforma. Con Flutter, se puede crear una sola app que funcione tanto en Android como en iOS, lo cual ahorra tiempo y recursos. Además, su creciente demanda en el mercado laboral lo convierte en una herramienta muy útil para futuros proyectos profesionales.

El segundo framework que me gustaría aprender es React, junto con su versión móvil, React Native. React es una biblioteca de JavaScript enfocada en el desarrollo de interfaces de usuario dinámicas y reutilizables. React Native, por su parte, permite desarrollar aplicaciones móviles usando los mismos principios. La razón por la que quiero aprender React es porque es uno de los frameworks más utilizados en el desarrollo frontend moderno, tiene una gran comunidad, y su conocimiento abre muchas puertas en el mercado de desarrollo web y móvil. Además, su enfoque basado en componentes facilita la creación de aplicaciones escalables y mantenibles.

Por último, me gustaría aprender Django, un framework backend escrito en Python. Django es conocido por su rapidez, seguridad y estructura clara. Me interesa porque permite desarrollar aplicaciones web completas de forma eficiente, con muchas funcionalidades integradas como autenticación de usuarios, panel de administración y acceso a bases de datos. Al estar basado en Python, un lenguaje que ya domino, Django representa una excelente oportunidad para profundizar en el desarrollo backend y construir sistemas web robustos y profesionales.





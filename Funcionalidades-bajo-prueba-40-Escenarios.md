## Funcionalidades bajo prueba

A continuación, se listan las funcionalidades seleccionadas para este ciclo de pruebas de extremo a extremo (E2E), así como los escenarios de prueba de cada funcionalidad

### 1. **Iniciar sesión en el aplicativo Ghost**

Para la funcionalidad Iniciar sesión en el aplicativo Ghost, se contará con los siguientes escenarios de pruebas:

**- El usuario inicia sesión con nombre de usuario y contraseña incorrectos**

En este escenario, se simula el intento de un usuario de iniciar sesión en Ghost con credenciales incorrectas: el usuario se encuentra en la página de inicio de sesión, ingresa un nombre de usuario y contraseña incorrectos, hace clic en el botón de inicio de sesión y debería recibir un mensaje de error indicando problemas con las credenciales.

**- El usuario inicia sesión solo con usuario**

En este escenario, se representa el intento de iniciar sesión únicamente proporcionando un nombre de usuario correcto, pero sin proporcionar una contraseña: el usuario se encuentra en la página de inicio de sesión, introduce solo el nombre de usuario correcto, hace clic en el botón de inicio de sesión y debería recibir un mensaje de error indicando que debe completar todos los campos.

**- El usuario inicia sesión solo con contraseña**

En este escenario, el usuario intenta iniciar sesión solo proporcionando una contraseña válida, pero sin un nombre de usuario: al estar en la página de inicio de sesión, el usuario introduce solo la contraseña correcta, hace clic en el botón de inicio de sesión y debería recibir un mensaje de error indicando que ebe completar todos los campos.

**- El usuario inicia sesión sin credenciales**

En este escenario, se simula el intento de iniciar sesión sin proporcionar ni un nombre de usuario ni una contraseña: el usuario, en la página de inicio de sesión, no introduce ninguna credencial, hace clic en el botón de inicio de sesión y debería recibir un mensaje de error indicando la necesidad de ingresar credenciales.

**- El usuario inicia sesión con credenciales validas**

En este escenario, el usuario intenta iniciar sesión con credenciales válidas: estando en la página de inicio de sesión, el usuario introduce un nombre de usuario y una contraseña correctos, hace clic en el botón de inicio de sesión y debería ser redirigido al dashboard principal de Ghost, confirmando así un inicio de sesión exitoso. Este escenario representa el caso ideal donde el usuario proporciona las credenciales correctas y tiene acceso al sistema.

### 2. **Crear un nuevo Miembro**

Para la funcionalidad Crear nuevo Miembro, se contará con los siguientes escenarios de pruebas:

**- Crear miembro del sitio con el usuario del administrador (add yourself)**

En este escenario, un usuario inicia sesión en Ghost y se dirige a la sección de miembros del sitio. Al hacer clic en "Add yourself as a member to test", el usuario debería ver una tabla que confirme la adición del usuario administrador.

**- Crear miembro del sitio**

En este escenario, un usuario autenticado en Ghost se dirige a la sección de miembros del sitio. Al hacer clic en "New Member", el usuario proporciona nombre y correo electrónico, guarda la información y vuelve a la sección de miembros, donde debería observar una tabla actualizada con el nuevo miembro agregado.

**- Crear miembro del sitio con un usuario existente**

En este escenario, después de iniciar sesión en Ghost, el usuario se dirige a la sección de miembros y selecciona "New Member". Al proporcionar un nombre y correo electrónico, intenta guardar la información y recibe un error indicando que el usuario ya existe.

**- Crear miembro del sitio con un email inválido**

En este escenario, un usuario autenticado en Ghost accede a la sección de miembros y selecciona "New Member". Al ingresar un nombre y un correo electrónico inválido e intentar guardar la información, se muestra un mensaje de error indicando que el correo electrónico es inválido.

**- Cancelar la creación de un miembro**

En este escenario, un usuario que ha iniciado sesión en Ghost se dirige a la sección de miembros del sitio y selecciona "New Member". Después de ingresar el nombre y el correo electrónico, en lugar de guardar, el usuario hace clic en la sección de miembros, cancelando así la creación del nuevo miembro. Posteriormente, se confirma esta acción haciendo clic en el botón "Leave".

### 3. **Crear un nuevo Post**

Para la funcionalidad Crear un nuevo Post se contará con los siguientes escenarios de pruebas:

**- El usuario crea un post**

En este escenario, un usuario que ya ha iniciado sesión en Ghost y se encuentra en la página principal del administrador de Ghost procede a crear un nuevo post. Después de hacer clic en "Posts" y seleccionar "New Post", el usuario completa los campos de Título y Contenido, publica el post, a click en el botón "Continue, final review" y, finalmente, publica el post haciendo click en ele botón "Publish post, right now". Se espera que, al finalizar estos pasos, el usuario visualice el post como publicado.

**- El usuario crea un post con el ícono de Nuevo Post**

En este escenario, el usuario que ya ha iniciado sesión en Ghost, estando en la página principal del administrador de Ghost, hace clic en el icono de acceso rápido "+" que aparece junto con la opción "Post". Este ícono lo redirigirá al formulario de creación de un post. Luego, el usuario completa los campos de Título y Contenido, da click en la opción "Publish", luego en el botón "Continue, final review" y, finalmente, en el botón "Publish post, right now". Se espera que al finalizar estos pasos, el usuario visualice el post como publicado.

**- El usuario lista los posts en el menú admin de Ghost**

Este escenario representa el caso en el cual un usuario que ya ha iniciado sesión en Ghost, estando en la página principal del administrador de Ghost, accede a la lista de posts. Se espera que el usuario, después de hacer click en la opción "Posts" del menú, visualice a la lista de todos los posts existentes.

**- El usuario se dirige al formulario de Crear Post**

En este escenario, el usuario que ya ha iniciado sesión en Ghost, estando en la página principal del administrador de Ghost, accede a la sección "Posts" y selecciona "New Post". Se espera que el usuario sea redirigido al formulario que le permite crear un nuevo post.

**- El usuario despliega la configuracion de un post**

En este escenario, el usuario, estando en la página principal del administrador de Ghost, accede a la sección "Posts", selecciona "New Post" y posteriormente hace clic en el botón "Settings". Se espera que el usuario visualice correctamente el menú de configuración del post.

**- El usuario ve el preview de un post antes de publicarlo**

En este último escenario, el usuario que ya ha iniciado sesión en Ghost, estando en la página principal del administrador de Ghost, accede a la sección "Posts", selecciona "New Post" y completa los campos de Título y Contenido. Luego, el usuario hace clic en "Preview" para obtener una previsualización del post antes de publicarlo. Se espera que el usuario pueda observar correctamente la previsualización del post.

### 4. **Crear una nueva Página**

Para la funcionalidad Crear una nueva Página se contará con los siguientes escenarios de pruebas:

**- El usuario crea una pagina**

En este escenario, un usuario que ya ha iniciado sesión en Ghost y se encuentra en la página principal del administrador de Ghost y procede a crear una nueva página. Después de hacer clic en la opción "Pages" del menú y seleccionar "New Page", el usuario completa los campos de Título y Contenido, selecciona la opción "Publish", da click en el botón "Continue, final review" y, finalmente, en el botón "Publish page, right now". Se espera que al finalizar estos pasos, el usuario visualice la página como publicada.

**- El usuario visualiza la lista de páginas en el menú admin de Ghost**

Este escenario representa el caso en el cual un usuario que ya ha iniciado sesión en Ghost, estando en la página principal del administrador de Ghost, accede a la lista de las páginas. Se espera que el usuario sea redirigido a la lista de todas las páginas existentes al hacer click en la opción del menú "Pages".

**- El usuario se dirige al formulario de crear página**

En este escenario, el usuario que ya ha iniciado sesión en Ghost, estando en la página principal del administrador de Ghost, accede a la sección "Pages" el menú y selecciona "New Page". Se espera que el usuario sea redirigido al formulario para crear una nueva página.

**- El usuario despliega la configuración de una página**

En este escenario, el usuario que ya ha iniciado sesión en Ghost, estando en la página principal del administrador de Ghost, accede a la sección "Pages", selecciona "New Page" y posteriormente hace clic en "Settings". Se espera que el usuario visualice el menú de configuración de la página que se despliega al hacer click en dicho botón.

**- El usuario ve el preview de una pagina antes de publicarla**

En este último escenario, el usuario que ya ha iniciado sesión en Ghost y, estando en la página principal del administrador de Ghost, accede a la sección "Pages", selecciona "New Page" y completa los campos de Título y Contenido. Luego, el usuario hace clic en "Preview" para obtener una previsualización de la página antes de publicarla. Se espera que el usuario pueda observar correctamente la previsualización de la página.

### 5. **Administración del personal del Sitio**

Para la funcionalidad administración del personal del Sitio se contará con los siguientes escenarios de pruebas:

**- Invitar staff al sitio sin digitar un email**

En este escenario, un usuario inicia sesión en Ghost, accede a la configuración del sitio, selecciona la sección de staff, y procede a invitar a alguien al sitio sin ingresar una dirección de correo electrónico. Después de intentar enviar la invitación, se espera que el sistema muestre un mensaje de error indicando que se debe ingresar una dirección de correo electrónico válida.

**- Invitar staff al sitio con el Role Contributor**

En este escenario, un usuario autenticado en Ghost accede a la configuración del sitio, selecciona la sección de staff, y elige la opción de invitar a alguien. Después de ingresar la dirección de correo electrónico de la persona que va a invitar y de seleccionar el rol de "Contributor", el usuario envía la invitación.

**- Invitar staff al sitio con el Role Editor**

En este escenario, el usuario, después de iniciar sesión en Ghost y acceder a la configuración del sitio, selecciona la sección de staff y elige la opción de invitar a alguien. Después de ingresar la dirección de correo electrónico correspondiente y de seleccionar el rol de "Editor", el usuario envía la invitación.

**- Invitar staff al sitio con el Role Administrator**

En este escenario, un usuario autenticado en Ghost accede a la configuración del sitio, selecciona la sección de staff, y elige la opción de invitar a alguien. Luego, ingresando la dirección de correo electrónico del invitado y seleccionando el rol de "Administrator", el usuario envía la invitación.

**- Invitar staff al sitio con el Role Author**

En este escenario, el usuario inicia sesión en Ghost, accede a la configuración del sitio, selecciona la sección de staff, y elige la opción de invitar a alguien. Después de ingresar la dirección de correo electrónico correspondiente y seleccionar el rol de "Author", el usuario envía la invitación.


#### Nota:
La suite de pruebas que corresponde a las funcionalidades anteriormente mencionadas se implementaron con **Cypress**
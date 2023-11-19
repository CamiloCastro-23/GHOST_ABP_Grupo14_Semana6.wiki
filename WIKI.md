## Funcionalidades bajo prueba usando VRT

A continuación, se listan las funcionalidades seleccionadas para este **ciclo de pruebas de regresión visual (VRT)**, así como los escenarios de prueba de cada funcionalidad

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


## Nota:

Se utilizaron las siguientes herramientas: **Cypress** para pruebas E2E y capturas de pantalla; **ResembleJS** para la comparación de imágenes y el reporte html.

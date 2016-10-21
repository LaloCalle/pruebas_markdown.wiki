<center>#Pantalla Recuperar contraseña</center>
##Nivel de usuario: Administrador
###Descripción Funcional###
<p>La pantalla 03 – Recuperación de contraseña presenta un campo de texto para el correo electrónico del usuario:</p>
<p>•	El campo de E-mail es obligatorio, acepta caracteres alfanuméricos y un máximo de 300 caracteres, debe ser un formato de correo electrónico válido (ej. correo@ejemplo.com).</p>
<p>•	Si el usuario da clic en el botón Enviar Link, el sistema verificará que el correo electrónico se encuentre registrado en la base de datos, si se encuentra registrado enviará un vínculo para poder ingresar una nueva contraseña.</p>
***

***
###Consideraciones:###
<p>•	Esta pantalla tendrá un botón de Enviar Link que hará la validaciones necesarias y si todo fue correcto direccionará a la pantalla 3.2 – Restablecer Contraseña.</p>
<p>•	El formulario estará diseñado con estilos y clases de bootstrap para conseguir que sea responsive.</p>
<p>•	Si el usuario da clic en el botón Enviar Link y no ingresó información en el campo E-mail, se mostrará una notificación indicando que el campo no puede estar vacío.</p>
<p>•	Si el usuario da clic en el botón Enviar Link e ingresó información que supera el máximo de caracteres, se mostrará una notificación indicando que ha superado el máximo de caracteres.</p>
<p>•	Si el usuario da clic en el botón Enviar Link e ingresó información en el campo E-mail sin formato de correo electrónico, se mostrará una notificación indicando que debe ingresar un correo electrónico válido.</p>
<p>•	Si el usuario da clic en el botón Enviar Link e ingresó un correo electrónico que no coincida con alguno previamente registrado, se mostrará una notificación indicando que el correo electrónico ingresado no está registrado.</p>
<p>•	Si el usuario da clic en el botón Enviar Link e ingresó un correo electrónico válido se le enviará un vínculo que tendrá una llave única asignada a ese correo electrónico, el vínculo lo direccionará a la pantalla.</p>


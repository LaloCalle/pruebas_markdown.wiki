#Pantalla Restablecer Contraseña 
##Nivel de usuario: Administrador
###Descripción Funcional###
<p>La pantalla 05 – Restablecer contraseña presenta un campo de texto para el correo electrónico del usuario:</p>
<p>•	El campo de E-mail es obligatorio, acepta caracteres alfanuméricos y un máximo de 300 caracteres, debe ser un formato de correo electrónico válido (ej. correo@ejemplo.com).</p>
<p>•	El campo Nueva contraseña acepta caracteres alfanuméricos y caracteres especiales, debe ser mínimo de 6 caracteres y máximo de 16 caracteres, aparece con asteriscos escondiendo la nueva contraseña introducida.</p>
<p>•	Para restablecer la nueva contraseña, el usuario deberá dar clic en el botón Restablecer contraseña, el sistema validará los campos y si todo es correcto lo direccionará a la pantalla de Inicio de acuerdo a su perfil:</p>
***

***
###Consideraciones:###
<p>•	Esta pantalla tendrá un botón de Enviar Link que hará la validaciones necesarias y si todo fue correcto direccionará a la Pantalla inicial.</p>
<p>•	El formulario estará diseñado con estilos y clases de bootstrap para conseguir que sea responsive.</p>
<p>•	Si el usuario da clic en el botón Restablecer y no ingresó información en el campo E-mail, se mostrará una notificación indicando que el campo no puede estar vacío.</p>
<p>•	Si el usuario da clic en el botón Restablecer e ingresó información que supera el máximo de caracteres, se mostrará una notificación indicando que ha superado el máximo de caracteres.</p>
<p>•	Si el usuario da clic en el botón Restablecer e ingresó información en el campo E-mail sin formato de correo electrónico, se mostrará una notificación indicando que debe ingresar un correo electrónico válido.</p>
<p>•	Si el usuario da clic en el botón Restablecer e ingresó un correo electrónico que no coincida con alguno previamente registrado, se mostrará una notificación indicando que el correo electrónico ingresado no está registrado.</p>
<p>•	Si el usuario da clic en el botón Restablecer e ingresó un correo electrónico válido se le enviará un vínculo que tendrá una llave única asignada a ese correo electrónico, el vínculo lo direccionará a la pantalla.</p>
<p>•	Si el usuario ingresa correctamente los datos, el sistema hará login automáticamente y pasará a la pantalla principal del sistema de acuerdo a su perfil de usuario sin mostrar alguna notificación.</p>
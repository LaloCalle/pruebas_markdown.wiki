#Pantalla de Agregar Usuario ( Perfil de usuario )
##Nivel de usuario: Administrador
###Descripción Funcional###
<p>La pantalla muestra campos de texto, pestañas de categorías y dos botónes, uno Siguiente y otro Anterior.</P>
<p>Los campos de texto pertenecen a Nombre, Apellido, E-mail, Contraseña y Confirmar Contraseña. Las pestañas de categorías pertenecen a Perfil de Usuario, Detalles, Dirección y Permisos. Los botones pertenecen a Anterior y Siguiente.</P>

<p>•	La pestaña de categoría Perfil de Usuario nos mostrara la pantalla 07</P>
<p>•	La pestaña de categoría Detalles nos mostrara la pantalla 08</P>
<p>•	La pestaña de categoría Dirección nos mostrara la pantalla 09</P>
<p>•	La pestaña de categoría Permisos nos mostrara la pantalla 010</P>
<p>•	Es obligatorio que Nombre y E-mail, Contraseña y Confirmar Contraseña contengan información.</P>
<p>•	El campo de Nombre tiene un formato Alfanumérico y acepta máximo 45 caracteres.</P>
<p>•	El campo de Apellido tiene un formato Alfanumérico y acepta máximo 45 caracteres.</P>
<p>•	El campo de Correo electrónico acepta caracteres alfanuméricos y un máximo de 300 caracteres, debe ser un formato de correo electrónico válido(ej. correo@ejemplo.com).</P>
<p>•	El campo Contraseña acepta caracteres alfanuméricos y caracteres especiales, debe ser mínimo de 6 caracteres y máximo de 16 caracteres, aparece con asteriscos escondiendo la contraseña introducida.</P>
<p>•	El campo Confirma tu contraseña acepta caracteres alfanuméricos y caracteres especiales, debe ser mínimo de 6 caracteres y máximo de 16 caracteres, aparece con asteriscos escondiendo la confirmación de nueva contraseña introducida.</P>
<p>•	Para continuar con el registro del usuario, el Administrador deberá dar clic en  el botón Siguiente, el sistema hará las validaciones necesarias;</P>
<p>o	Se mostrara una alerta si no se llenó algún campo solicitado y/o excedió el límite de caracteres permitidos en el campo Nombre y/o Apellido. Deberá ser exactamente igual la información del campo Contraseña y Confirmar Contraseña, de lo contrario mandara alerta que no coinciden los campos.</P>
<p>o	Mostrará alerta si el campo E-mail no cumple con el formato de correo electrónico.</P>
<p>o	Mostrará alerta si los campos Contraseña y/o Confirmar Contraseña no cumplen con el mínimo de caracteres y/o excede el límite permitido.</P>
<p>•	Botón Anterior permanecerá deshabilitado.</P>
***

***
###Consideraciones:###
<p>•	Esta pantalla tendrá un botón de Siguiente que hará la validaciones necesarias y si todo fue correcto direccionará a la pantalla 08 - Detalles.</P>
<p>•	El formulario estará diseñado con estilos y clases de bootstrap para conseguir que sea responsive.</P>
<p>•	Si el administrador da clic en el botón Siguiente e ingresó información que supera el máximo de caracteres en el campo Nombre, se mostrará una notificación indicando en que campo ha superado el máximo de caracteres.</P>
<p>•	Si el administrador da clic en el botón Siguiente e ingresó información que supera el máximo de caracteres en el campo Apellido, se mostrará una notificación indicando en que campo ha superado el máximo de caracteres.</P>
<p>•	Si el administrador da clic en el botón Siguiente e ingresó información que supera el máximo de caracteres en el campo E-mail, se mostrará una notificación indicando en que campo ha superado el máximo de caracteres.</P>
<p>•	Si el administrador da clic en el botón Siguiente e ingresó información que supera el máximo de caracteres en el campo Contraseña, se mostrará una notificación indicando en que campo ha superado el máximo de caracteres.</P>
<p>•	Si el administrador da clic en el botón Siguiente y no ingreso el mínimo de caracteres solicitados en el campo Contraseña, se mostrara una notificación que indica que no ha ingresado correctamente la contraseña.</P>
<p>•	Si el administrador da clic en el botón Siguiente y los caracteres no coinciden en los campos Contraseña y Confirmar Contraseña, se mostrara una notificación que la contraseña no coinciden.</P>


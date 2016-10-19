#Pantalla de Agregar Usuario ( Detalles )
##Nivel de usuario: Administrador
###Descripción Funcional###
<p>La pantalla muestra campos de texto, campo de selección, botones de categorías y dos botónes.</p>
<p>Los campos de texto pertenecen a Fecha de Nacimiento y Teléfono. El campo de selección pertenece a Género. Los botones de categorías pertenecen a Perfil de Usuario, Detalles, Dirección y Permisos.</p>

<p>•	La pestaña de categoría Perfil de Usuario nos mostrara la pantalla 07</p>
<p>•	La pestaña de categoría Detalles nos mostrara la pantalla 08</p>
<p>•	La pestaña de categoría Dirección nos mostrara la pantalla 09</p>
<p>•	La pestaña de categoría Permisos nos mostrara la pantalla 010</p>
<p>•	Es obligatorio que el campo Teléfono  contengan información.</p>
<p>•	El campo de Género tiene un formato de lista previamente cargado.</p>
<p>•	El campo de Fecha de Nacimiento tiene un formato alfanumérico y tiene un  máximo 20 caracteres.</p>
<p>•	El campo de Teléfono tiene un formato numerico y tiene un limite máximo de 15 caracteres</p>
<p>•	Para continuar con el registro del cliente, el administrador deberá dar clic en  el botón Siguiente, el sistema hará las validaciones necesarias;</p>
<p>o	Se mostrara una alerta si no se llenó algún campo solicitado </p>
<p>o	Mostrará alerta si los campos Fecha de Nacimiento y Teléfono si excede el límite permitido de caracteres.</p>
<p>•	Para retroceder en el registro del cliente, el administrador deberá dar clic en el botón Anterior. Mostrará Pantalla Perfil de Usuario 07</p>
***
![Pantalla 08 Agregar Usuario (Detalles)](pictures/avatar.png "Pantalla 08 Agregar Usuario (Detalles)")
***
###Consideraciones:###
<p>•	Esta pantalla tendrá un botón de Siguiente que hará la validaciones necesarias y si todo fue correcto direccionará a la pantalla 09 - Dirección.</p>
<p>•	El formulario estará diseñado con estilos y clases de bootstrap para conseguir que sea responsive.</p>
<p>•	Si el administrador da clic en el botón Siguiente y no se selecciono alguna opción en el campo Género, se mostrara una notificación de que seleccione una opción.</p>
<p>•	Si el administrador da clic en el botón Siguiente e ingresó información que supera el máximo de caracteres en el campo Fecha Nacimiento, se mostrará una notificación indicando en que campo ha superado el máximo de caracteres.</p>
<p>•	Si el administrador da clic en el botón Siguiente e ingresó información que supera el máximo de caracteres en el campo Teléfono, se mostrará una notificación indicando en que campo ha superado el máximo de caracteres.</p>
<p>•	Si el administrador da clic en el botón Siguiente y no lleno los campos obligatorios, se mandara una notificación indicando que los campos obligatorios no se llenaron.</p>
<p>•	Si el administrador da clic en el botón Anterior no se guardara la información capturada en esta pantalla.</p>

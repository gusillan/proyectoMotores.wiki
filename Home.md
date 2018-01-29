# TallerAgil


## Creación de ventana emergentes con datos.
Se crea al principio del fichero js específico de cada página, y se instancia como un objeto.

`var miVentanaEmergente = new VentanaEmergente(config);`

Las opciones de configuracion son:
<table>
	<tr>
		<th>Propiedad</th>
		<th>Tipo de variable</th>
		<th>Obligatorio</th>
		<th>Descripción</th>
	</tr>
	<tr>
		<td>modal</td>
		<td>String</td>
		<td>Si</td>
		<td>Nombre de la ventana modal. Solo tiene relevancia para la programación interna del html.</td>
	</tr>
	<tr>
		<td>titulo</td>
		<td>String</td>
		<td>Si</td>
		<td>Título que se mostrará en la cabecera de la ventana modal</td>
	</tr>
	<tr>
		<td>campos</td>
		<td>Array de Strings</td>
		<td>Si</td>
		<td>Nombres de las propiedades del objeto que se desean mostrar en el modal</td>
	</tr>
	<tr>
		<td>campoID</td>
		<td>String</td>
		<td>Si</td>
		<td>Nombre de la propiedad del objeto que tiene un valor único irrepetible</td>
	</tr>
	<tr>
		<td>callback</td>
		<td>function</td>
		<td>No</td>
		<td>Es el nombre de la función que se llama cuando se ha seleccionado un item de la lista del modal. Si el campo se deja en blanco, se llamá a la función `rellenaFormulario`</td>
	</tr>
</table>


Ejemplo:

<pre>
ventanaModelo = new VentanaEmergente({
    modal: 'modeloModal',
    titulo: 'Búsqueda por modelo',
    campos: ['codigo', 'descripcion'],
    campoID: 'idModelo',
    callback: rellenaModelo
});
</pre>
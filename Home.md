# TallerAgil


## Creación de ventana emergentes con datos.
Se crea al principio del fichero js específico de cada página, y se instancia como un objeto.

`var miVentanaEmergente = new VentanaEmergente(config);`




Ejemplo:

ventanaRecambios = new VentanaEmergente({
modal: 'motoresModal',
titulo: 'Seleccionar recambio',
campos: ['referencia', 'fabricante.nombre', 'descripcion'],
campoID: 'idRecambio'
});
Son un tipo de subrutina que ejecuta un conjunto de acciones sin devolver valor alguno como resultado de dichas operaciones. Estos se identifican por su declaración Laboratorio AP*CP*.

Ejemplo:

En su sinónimo en C++

Void bitacora(String Error);

Void bitacora(String Error){ 

 printf("Mensaje de error ("+Error+")");

}

try {

   // Fragmento de código fuente

}
catch(exception ex) {

   // Llamada de un procedimiento para registrar un error en bitácora.

   bitacora(ex.message);

}

En 

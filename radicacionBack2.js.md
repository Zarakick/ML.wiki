$(document).ready(function () {
    try {
        Estilo.RadicacionBack.tablas();
        Evento.radicadorBack();
        PeticionesAjax.Operacion.consultaOperaciones();
        Funcion.Operacion.pintarOperaciones(Funcion.arrayOperaciones, 'tablaOperaciones');
    }catch (e) {
        alert("Radicacion BACK\n\nError no esperado en JS: " + e.message);
    }
});
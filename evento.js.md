Evento = {
    radicadorBack : function () {
        try {
            $('#crearOperacionSolicitud').live('click', function () {
                $('#crearOperacionSolicitud').attr('disabled', true);
                Funcion.Operacion.nuevaOperacion('tablaOperaciones');
                $("#buscarTipoOperacionBack").autocomplete({
                        source: listaOperacion,
                        select : function (event, ui) {
                            $("#tipoOperacionBack").val(ui.item.codigo);
                            $('#valor').priceFormat({ centsSeparator : ',', thousandsSeparator : '.' });
                            $('#cantidadCheques').addClass('ClaseNumero');
                            $('#cantidadFormularios').addClass('ClaseNumero');
                            Gui.aplicarPoliticaOperacion($('#tipoOperacionBack').val(), "");
                        }
                });                
            });           
        }catch (e) {
            alert("Radicacion BACK Eventos\n\nError no esperado en JS: " + e.message);
        }
    }
}
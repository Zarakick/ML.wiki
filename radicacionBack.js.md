var accionOperacionSolicitud;
var indConsultaOperacionesSimilares;
var expresionesRegulares;
var solicitudUsuario;
var idSolicitud;
var unidadNegocio;
var control;
var verObservacion = true;
var idDivOnBaseBack = "div_DocumentosOnbase";
var idSelectOperaciones=0;
var ind=0;
var dataDatos = new Array();
var controlCreacion = "noInsertar";
var accionGuardar=0;
var listaHTML = "";
var listaOperacion = new Array();
var nuevoRegistro=0;

$(document).ready(function() 
{
    $("#hdnSolicitudId").val($('#solicitudPadreId').val());
    $("#hdnSolicitudUsuarioId").val($('#solicitudUsuarioId').val());
    $('#hdnMafTareaId').val(queryObj["tareaId"]);
    $('#hdnUsuario').val(queryObj["usuario"]);
    $('#hdnMafTareaId').val(queryObj["tareaId"]);
    $('#hdnUsuario').val(queryObj["usuario"]);
    $('#hdnDominio').val(queryObj["dominio"]);
    
    App.init();
    $("#hdnAdminVariableDocumentosOnbase").val('0');

    constructorOnbase();
    repintarDocumentosOnbase(idDivOnBaseBack);
    
    $('#fechaCartaSolicitud').datepicker(
    {
        dateFormat : 'dd-mm-yy', 
        onSelect : function (dateText)
        {
            $('#continuar').button("option", "disabled", false);
            consultarSimilares();
        }
    });
    
    $("#fechaCartaSolicitud").prop('readonly', true);
    
    $.datepicker.regional['es'] = 
    {
        closeText : 'Cerrar', 
        prevText : '&#x3c;Ant', 
        nextText : 'Sig&#x3e;', 
        currentText : 'Hoy', 
        monthNames : ['Enero', 'Febrero', 'Marzo', 'Abril', 'Mayo', 'Junio', 'Julio', 'Agosto', 'Septiembre', 'Octubre', 'Noviembre', 'Diciembre'], 
        monthNamesShort : ['Ene', 'Feb', 'Mar', 'Abr', 'May', 'Jun', 'Jul', 'Ago', 'Sep', 'Oct', 'Nov', 'Dic'], 
        dayNames : ['Domingo', 'Lunes', 'Martes', 'Mi&eacute;rcoles', 'Jueves', 'Viernes', 'S&aacute;bado'], 
        dayNamesShort : ['Dom', 'Lun', 'Mar', 'Mi&eacute;', 'Juv', 'Vie', 'S&aacute;b'], 
        dayNamesMin : ['Do', 'Lu', 'Ma', 'Mi', 'Ju', 'Vi', 'S&aacute;'], 
        weekHeader : 'Sm', 
        dateFormat : 'dd/mm/yy', 
        firstDay : 1, 
        isRTL : false, 
        showMonthAfterYear : false, 
        yearSuffix : ''
    };
    $.datepicker.setDefaults($.datepicker.regional['es']);
    
    $("#dialogConfirmar").dialog(
    {
        autoOpen : false, resizable : false, height : 180, modal : true, buttons : 
        {
            "Aceptar" : function ()
            {
                $(this).dialog("close");
            },
            "Cancelar" : function ()
            {
                $(this).dialog("close");
            }
        },
        open : function ()
        {
            $('.ui-dialog-buttonpane').find('button:contains("Aceptar")').button(
            {
                icons : 
                {
                    primary : 'ui-icon-check'
                }
            });
            $('.ui-dialog-buttonpane').find('button:contains("Cancelar")').button(
            {
                icons : 
                {
                    primary : 'ui-icon-close'
                }
            });
        }
    });
    
    $("#dialogVerCaso").dialog(
    {
        autoOpen : false, 
        bgiframe : true, 
        resizable : false, 
        modal : true, 
        width : '70%',
        buttons : 
        {
            "Aceptar" : function() { $(this).dialog("close"); }
        },
        open : function ()
        {
            $('.ui-dialog-buttonpane').find('button:contains("Aceptar")').button({ icons : { primary : 'ui-icon-check' } });
        }
    });

    $("#dialog").dialog(
    {
        autoOpen : false, 
        bgiframe : true, 
        resizable : false, 
        modal : true, 
        width : "70%", 
        position : 'center',
        buttons : 
        {
            "Aceptar" : function(){ $(this).dialog("close"); }
        },
        open : function ()
        {
            $('.ui-dialog-buttonpane').find('button:contains("Aceptar")').button({ icons : { primary : 'ui-icon-check' } });
        }
    });

    $("#dialogDucc").dialog(
    {
        autoOpen : false, 
        bgiframe : true, 
        resizable : false, 
        modal : true, 
        width : 480, 
        position : 'center', 
        buttons : 
        {
            "Aceptar" : function ()
            {
                $(this).dialog("close");
                irBandejaGeneral(0);
            }
        },
        open : function ()
        {
            $('.ui-dialog-buttonpane').find('button:contains("Aceptar")').button({ icons : { primary : 'ui-icon-check' } });
        }
    });

    $('#guardar').click(function ()
    {
        var gritterId = Notificador.mostrarMensaje('Solicitud', 'Guardando datos de la solicitud, un momento por favor ...');
        $.ajax(
        {
            type : "POST", 
            dataType : "json", 
            url : "radicacionBackServlet", 
            data : { accion : 17, consecutivoCarta : $('#consecutivoCarta').val(), 
                     fechaCarta : $('#fechaCartaSolicitud').val(), nuevaUnidadNegocio : $("#nuevaUnidadNegocio").val(), observacionBack : $("#observacionesRadicacionBack").val(), 
                     "usuario" : $('#hdnUsuario').val(), "solicitudPadreId":$("#solicitudPadreId").val(), "tareaId":$("#tareaId").val() },
            cache : false, 
            contentType : "application/x-www-form-urlencoded; charset=UTF-8", 
            success : function (data)
            {
                if (data.codigo == 0)
                {
                    irBandejaGeneral(1);
                }
                else 
                {
                    dialog('Radicar Back Office',data.descripcion);
                }
                var unidadNegocioNueva = $("#nuevaUnidadNegocio").val();
                if (unidadNegocioNueva != null && !unidadNegocioNueva.equals("undefined") && !unidadNegocioNueva.equals(''))
                {
                    $("#unidadNegocio").val($("#nuevaUnidadNegocio").val());
                    $("#unidadNegocio").show();
                    $("#nuevaUnidadNegocio").hide();
                    modificarUnidadNegocio = false;
                }
                Notificador.ocultarMensaje(gritterId);
            },
            error : function ()
            {
                Notificador.ocultarMensaje(gritterId);
            }
        });
        return false;
    });

    $('#bandeja').click(function ()
    {
        $('#fechaCartaSolicitud').removeClass('required');
        irBandejaGeneral(1);
        return false;
    });

    $('#adjutarDocumentos').click(function ()
    {
        $("#dialogDocumentos").load("dominio/Plantilla/uploadFile.jsp", function(){ }).dialog(
        {
            modal : true, 
            width : 515, 
            height : 275, 
            position : 'center', 
            resizable : false, 
            buttons : 
            {
                "Importar documento" : function (){ $("#iDocumentos").contents().find('form').submit(); },
                "Limpiar" : function (){ $('#formaOperacionSolicitud').clearForm(); },
                "Regresar" : function (){ $(this).dialog("close"); }
            },
            open : function ()
            {
                $('.ui-dialog-buttonpane').find('button:contains("Regresar")').button({ icons : { primary : 'ui-icon-arrowthick-1-w' } });
                $('.ui-dialog-buttonpane').find('button:contains("Limpiar")').button({ icons : { primary : 'ui-icon-refresh' } });
                $('.ui-dialog-buttonpane').find('button:contains("Importar documento")').button({ icons : { primary : 'ui-icon-tag' } });
            }
        });
        return false;
    });
    
    $('.linkGuardar').bind('click', function ()
    {
        if (accionGuardar == 1)
        {
            $('#valor' + nuevoRegistro).priceFormat(
            {
                centsSeparator : ',', thousandsSeparator : '.'
            });
            if (Validador.validar(expresionesRegulares, "fieldOperacionesSolicitud"))
            {
                /*26 Debido a 6 caracteres adicionales de separadores de mil y decimal*/
                if ($('#valor' + nuevoRegistro).val().length > 26)
                {
                    mostrarDialogo('Radicaci&oacute;n Back', 'El campo Valor debe tener m&aacute;ximo 20 digitos.');
                }
            }
        }
    });

    $('#continuar').click(function ()
    {
        var operacionXSolicitud = '0';
        $('#continuar').button({ disabled : true });
        var gritterId = Notificador.mostrarMensaje('Procesando', 'Un momento por favor ...');
        if (Validador.validar(expresionesRegulares))
        {
            var numeroFilas = $('#tablaOperaciones tbody tr td').length;
            var textoDocs = $('#tablaDocumentalOnbase tbody tr td').text();
            if ($('#tipoSolicitud').val() == 0 && numeroFilas > 1)
            {
                mostrarDialogo('Radicaci&oacute;n Back', 'Si selecciona una Solicitud Similar, no deben existir Operaciones en la grilla de Operaciones.');
                Notificador.ocultarMensaje(gritterId);
                $('#continuar').button({ disabled : false });
                
                
            }
            if(($('#buscarTipoOperacionBack').is(':enabled'))){
                 if(numeroFilas >1){
                operacionXSolicitud = '1';
               }
             }
             if($('#valor').is(':enabled')){
               operacionXSolicitud = '1';
             } 
             if(operacionXSolicitud == '1'){
                mostrarDialogo('Radicaci&oacute;n Back', 'No se puede continuar si no se ha capturado al menos una operaci&oacute;n en la tabla de Captura Operaciones Solicitud. O una operaci&oacute;n en la tabla de Captura Operaciones Solicitud esta pendiente por Guardarse');
                Notificador.ocultarMensaje(gritterId);
                $('#continuar').button({ disabled : false });
               
            }
            else if ($('#tipoSolicitud').val() != 1)
            {
                mostrarDialogo('Radicaci&oacute;n Back', 'No se puede continuar si no es una solicitud nueva. Revise por favor el campo: "Es una Solicitud Nueva?"');
                Notificador.ocultarMensaje(gritterId);
                $('#continuar').button({ disabled : false });
            }
            else if (textoDocs == "No existen datos validos en la tabla")
            {
                mostrarDialogo('Radicaci&oacute;n Back', 'No se puede continuar si no se ha adjuntado al menos un documento a la solicitud.');
                Notificador.ocultarMensaje(gritterId);
                $('#continuar').button({ disabled : false });
            }
            else if ($('#txtNuevaUnidadNegocio').val() == "" && $("#nuevaUnidadNegocio").val() == "")
            {
                mostrarDialogo('Radicaci&oacute;n Back', 'Para continuar, porfavor seleccione una unidad de negocio.');
                Notificador.ocultarMensaje(gritterId);
                $('#continuar').button({ disabled : false });
            }          
            else 
            {
                /*Valida si el combo de solicitud nueva esta en NO*/
                var solicitudSimilarId = "0";
                if ($('input:radio[name="rbnSolicitudSimilar"]:checked').length != 0)
                {
                    solicitudSimilarId = $('input:radio[name="rbnSolicitudSimilar"]:checked').val();
                }
                var duplicado;
                if ($('#rbnSolicitudRepetida_1').prop('checked'))
                {
                    duplicado = 1;
                }
                else if ($('#rbnSolicitudRepetida_2').prop('checked'))
                {
                    duplicado = 2;
                }
                else 
                {
                    duplicado = 0;
                }

                $.ajax(
                {
                    type : "POST", 
                    dataType : "json", 
                    url : "radicacionBackServlet", 
                    data : { accion : 16, solicitudUsuarioId : queryObj["solicitudUsuarioId"], consecutivoCarta : $('#consecutivoCarta').val(), 
                             fechaCarta : $('#fechaCartaSolicitud').val(), solicitudSimilarId : solicitudSimilarId, duplicado : duplicado, 
                             nuevaUnidadNegocio : $("#nuevaUnidadNegocio").val(), observacionBack : $("#observacionesRadicacionBack").val(), 
                             "usuario" : $('#hdnUsuario').val(), "dato2":$("#dato2").val(),"dato3":$("#dato3").val(), "dato4":$("#dato4").val(), "solicitudPadreId":$("#solicitudPadreId").val(), "tareaId":$("#tareaId").val() },
                    cache : false, 
                    contentType : "application/x-www-form-urlencoded; charset=UTF-8", 
                    success : function (data) 
                    {
                        if (data.codigo == 0)
                        {
                            /*Envia notificación si original recibido esta marcado*/
                            if ($('#rbnOriginalRecibido').is(':checked'))
                            {
                                var numeroRadicacion;
                                var fechaRadicacion;
                                var fechaCartaSolicitud;
                                var tareaID = queryObj["tareaId"];
                                var tipoDocumento = $('#TTipoId').val();
                                var numeroIdentificacion = $('#TNumId').val();
                                var nombreCliente = $('#TNombreCliente').val();
                                /*Si hay seleccionada una solicitud similar y Solicitud Nueva es NO*/
                                if ($('input:radio[name"rbnSolicitudSimilar"]:checked').length != 0 && $('#tipoSolicitud').val() == 0)
                                {
                                    var soliSimId = $('input:radio[name="rbnSolicitudSimilar"]:checked').val();
                                    idSolicitud = soliSimId;
                                    $.ajax(
                                    {
                                        type : "POST", 
                                        dataType : "json", 
                                        url : "radicacionBackServlet", 
                                        async : false, 
                                        data : { accion : 18, solicitudSimilarId : soliSimId },
                                        cache : false, 
                                        contentType : "application/x-www-form-urlencoded; charset=UTF-8", 
                                        success : function (datos)
                                        {
                                            unidadNegocio = datos.similarUnidadN;
                                            numeroRadicacion = datos.similarCodigo;
                                            fechaRadicacion = datos.similarFRadica;
                                            fechaCartaSolicitud = datos.similarFCarta;
                                        },
                                        error : function() { }
                                    });
                                }
                                else 
                                {
                                    numeroRadicacion = $('#TNumRadicacion').val();
                                    fechaRadicacion = $('#fechaRadicacion').val();
                                    fechaCartaSolicitud = $('#fechaCartaSolicitud').val();
                                }
                                originalRecibido(idSolicitud, tareaID, unidadNegocio, numeroRadicacion, tipoDocumento, numeroIdentificacion, nombreCliente, fechaRadicacion, fechaCartaSolicitud);
                            }
                            Notificador.ocultarMensaje(gritterId);
                            if (data.mensajesDucc != "") {
                                mostrarDialogoDucc('Radicaci&oacute;n Back', data.mensajesDucc);
                            }
                            else {
                                irBandejaGeneral(0);
                            }
                        }
                        else {
                            Notificador.ocultarMensaje(gritterId);
                            $('#continuar').button({ disabled : false });
                            dialog('Radicar Back Office', data.descripcion);
                        }
                        if ($("#nuevaUnidadNegocio").val() != '') {
                            $("#unidadNegocio").val($("#nuevaUnidadNegocio").val());
                            $("#unidadNegocio").show();
                            $("#nuevaUnidadNegocio").hide();
                            modificarUnidadNegocio = false;
                        }
                    },
                    error : function ()
                    {
                        Notificador.ocultarMensaje(gritterId);
                        $('#continuar').button({ disabled : false });
                        dialog('Radicar Back Office','Se ha presentado un problema procesando la solicitud');
                    }
                });
            }
        }
        else 
        {
            Notificador.ocultarMensaje(gritterId);
            $('#continuar').button({ disabled : false });
        }
        return false;
    });
    
    $('#verDocumentosActuales').click(function () {
        mostrarDocumentosSolicitud(0, $("#solicitudPadreId").val());
        return false;
    }); 
    
    var modificarUnidadNegocio = false;
    
    $('#editarUnidadNegocio').click(function () {
        if (modificarUnidadNegocio) {
            $("#txtNuevaUnidadNegocio").val("N/A");
            $("#nuevaUnidadNegocio").val('');
            $("#nuevaUnidadNegocio").hide();
            $("#unidadNegocio").show();
            modificarUnidadNegocio = false;
        }
        else {
            $("#nuevaUnidadNegocio").removeClass("cajaTextoNoEditable");
            $("#txtNuevaUnidadNegocio").val("");
            $("#nuevaUnidadNegocio").val('');
            $("#unidadNegocio").hide();
            $("#nuevaUnidadNegocio").show();
            modificarUnidadNegocio = true;
        }
    });
    
    $.post("radicacionBackServlet", { "accion" : 19 },
    function(data)
    {
        $("#nuevaUnidadNegocio").append(data); 
    })
    .error(function (response){ dialog('Radicar Back Office','No es posible ejecutar el proceso (listaOficinas) ' + response.responseText); });
    
    $(".verObservaciones").live("click", function () {
        if (verObservacion) {
            var numRadicado = $('#TNumRadicacion').val();
            verObservacionesBack(numRadicado);
            $('#historialObservacionesBack').show();
            verObservacion = false;
        }
        else {
            $('#historialObservacionesBack').hide();
            verObservacion = true;
        }
        return false;
    });
});

var App = {
    init : function (controlCre) {
        Notificador.init();
        expresionesRegulares = obtenerExpresionesRegulares("CscMl002");
        aplicarEstilosBotonesBack();
        aplicarEstilosTareaBack();
        Gui.cargarOperaciones();
        Onbase.obtenerDocumentos();
    }
}

function aplicarEstilosBotonesBack() 
{
    $(".regresar").button({ icons : { primary : "ui-icon-arrowthick-1-w" }});
    $(".guardar").button({ icons : { primary : "ui-icon-disk" } });
    $(".bandeja").button({ icons : { primary : "ui-icon-home" } });
    $(".continuar").button({ icons : { primary : "ui-icon-arrowthick-1-e" } });
    $(".limpiar").button({ icons : { primary : "ui-icon-refresh" } });
    $(".consultar").button({ icons : {  primary : "ui-icon-search" } });
    $(".botonCrear").button({ icons : { primary : "ui-icon-circle-plus" } });
    $(".adjutarDocumentos").button({ icons : { primary : "ui-icon-circle-plus" } });
    $('#continuar').button("option", "disabled", true);
}

function aplicarEstilosTareaBack() {
    $("#editarUnidadNegocio").show();
    $("#nuevaUnidadNegocio").val('');
    $("#adjutarDocumentos").hide();
    $('#verDocumentosActuales').hide();
}

function mostrarDialogo(titulo, mensaje) {
    $('#dialog').html(mensaje);
    $('#dialog').dialog('option', 'title', titulo);
    $("#dialog").dialog("open");
}

function mostrarDialogoDucc(titulo, mensaje) {
    $('#dialogDucc').html(mensaje);
    $('#dialogDucc').dialog('option', 'title', titulo);
    $("#dialogDucc").dialog("open");
}

function mostrarDialogoCaso(solicitudId)
{
    $.ajax(
    {
        type : "POST", 
        url : "radicacionBackServlet", 
        async : true, 
        data : { "accion" : 10, "solicitudId" : solicitudId },
        cache : false, 
        dataType : 'json', 
        success : function (data)
        {
            var verObservacionesCaso = true;
            if (data.codigo == 0)
            {
                var html = "";
                html += "<table id='tablaCasos' class='display' style='width:600px;'>";
                html += "<thead>";
                html += "<th>Area tramitadora<\/th>";
                html += "<th>Tipo de operaci&oacute;n<\/th>";
                html += "<th>Valor<\/th>";
                html += "<th>Cantidad de formularios<\/th>";
                html += "<th>Cantidad de cheques<\/th>";
                html += "<\/thead>";
                html += "<tbody>";
                $.each(data.datos, function (key, value) 
                {
                    html += "<tr>";
                    html += "<td>" + value.areaTramitadora + "<\/td>";
                    html += "<td>" + value.operacion + "<\/td>";
                    html += "<td>" + value.valor + "<\/td>";
                    html += "<td><center>" + value.cantidadFormularios + "<\/center><\/td>";
                    html += "<td><center>" + value.cantidadCheques + "<\/center><\/td>";
                    html += "<\/tr>";
                });
                html += "<\/tbody>";
                html += "<\/table>";
                html += "<br /><table class='tablaFormLink'><tr><td>Ver Historial de Observaciones<\/td>";
                html += "<td><a href='#' title='Ver Historial Observaciones' class='verObservacionesCaso cursorImage'>";
                html += "<span class='ui-icon ui-icon-circle-zoomout'><\/span><\/a><\/td><\/tr><\/table>";
                html += "<div id='historialObservaciones'>";
                $("#dialogVerCaso").attr("style","overflow-x: hidden");
                $('#dialogVerCaso').html(html);               
                $('#dialogVerCaso').dialog('option', 'title', 'Caso ' + data.numeroCaso);
                $("#dialogVerCaso").dialog("open");
                $('#historialObservaciones').hide();
                
                $('#tablaCasos').dataTable( 
                {
                    'bJQueryUI' : false,
                    'bSortClasses': false,
                    'aaSortingFixed': [[1,'asc'], [2,'asc']],
                    'bFilter' : false,
                    'bRetrieve' : true, 
                    'bLengthChange' : false, 
                    'bPaginate' : false, 
                    'bInfo' : false,
                    'aoColumnDefs': [ {"bSortable": false, "aTargets": [0, 1, 2, 3, 4]} ],
                    'bAutoWidth': false
                });
                
                $(".verObservacionesCaso").live("click", function ()
                {
                    if (verObservacionesCaso)
                    {
                        verObservaciones(data.numeroCaso);
                        $('#historialObservaciones').show();
                        verObservacionesCaso = false;
                    }
                    else 
                    {
                        $('#historialObservaciones').hide();
                        verObservacionesCaso = true;
                    }
                    return false;
                });
            }
            else 
            {
                dialog('Radicar Back Office',data.descripcion);
            }
        },
        error : function ()
        {
            dialog('Radicar Back Office','No es posible ejecutar el proceso (mostrarDialogoCaso). '+response.responseText);
        }
    });
}

function consultarSolicitud()
{
    $.ajax(
    {
        type : "POST", url : "radicacionBackServlet", async : true, data : 
        {
            "accion" : 2, "solicitudUsuarioId" : solicitudUsuario, "operacionId" : tipoOperacionId, "monedaId" : monedaId, "valor" : valor, "observaciones" : observaciones, "consecutivo" : consecutivo, "operacionMixtaId" : operacionMixtaId
        },
        cache : false, dataType : 'html', success : function (data)
        {
        },
        error : function (response)
        {
            dialog('Radicar Back Office', 'No es posible ejecutar el proceso. (consultarSolicitud)' + response.responseText);
        }
    });
}

function validarFormulario()
{
    mostrarDialogo('Advertencia', "No se puede continuar sino se han anexado documentos a la solicitud");
    var numeroFilas = $('#tablaOperaciones tr').length;
    if (numeroFilas == 1)
    {
        mostrarDialogo('Advertencia', "No se puede continuar sino se han capturado al menos una operaciónen la grilla de operaciones.");
    }
    if (indConsultaOperacionesSimilares == 0)
    {
        mostrarDialogo('Advertencia', 'No se puede continuar si no se ha realizado la consulta de operaciones similares');
    }
    mostrarDialogo('Advertencia', 'Si se selecciona una Operación en la grilla de Solicitudes con Operaciones Similares y el Medio de Recepcion es Asistente CEO y no es una solicitud nueva debe adjuntar documento a la solicitud.');
    return false;
}
function borrarNuevo()
{
    $('#trPrueba').html("");
}

function aplicarPoliticaEditar() {
    Gui.cargarOperaciones();
    $.each(dataDatos, function (index) {
        $("#" + this.id).autocomplete( {
            source : listaOperacion, select : function (event, ui) {
                $("#tipoOperacionBack" + this.id).val(ui.item.codigo);
                $('#cantidadCheques' + this.id).val(0);
                $('#cantidadFormularios' + this.id).val(0);
                $('#valor' + this.id).val("");
                $('#areaT' + this.id).html("");
                Gui.aplicarPoliticaOperacion($('#tipoOperacionBack' + this.id).val(), this.id);
            }
        });
        Gui.aplicarPoliticaOperacion(dataDatos[index].idOperacion, index);
        $('#valor' + this.id).priceFormat({centsSeparator : ',', thousandsSeparator : '.'});
    });
}

function enviari(i) {
    idSelectOperaciones = i;
}

var Gui = {
    mostrarOperacionSolicitud : function (accion, data, i) {
        $('#cantidadCheques' + idSelectOperaciones).addClass('ClaseNumero');
        $('#cantidadFormularios' + idSelectOperaciones).addClass('ClaseNumero');
        $('#valor' + idSelectOperaciones).val('');
        $('#cantidadCheques' + idSelectOperaciones).val('');
        $('#cantidadFormularios' + idSelectOperaciones).val('');
        $('#valor' + idSelectOperaciones).attr('disabled', true);
        $('#cantidadCheques' + idSelectOperaciones).attr('disabled', true);
        $('#cantidadFormularios' + idSelectOperaciones).attr('disabled', true);
        
        if ($('#tipoOperacionBack' + idSelectOperaciones + ' option').size() < 2) {
            propiedadMultiSelect("tipoOperacionBack" + idSelectOperaciones);
        }
        
        if (accion == 2) {
            $('#tipoOperacion').attr('disabled', true);
            $('#valor' + idSelectOperaciones).priceFormat({ centsSeparator : ',', thousandsSeparator : '.' });
            $('#valor' + idSelectOperaciones).val(data.valor);
            $('#cantidadCheques' + idSelectOperaciones).val(data.cantidadCheques);
            $('#cantidadFormularios' + idSelectOperaciones).val(data.cantidadFormularios);
            if (data.observaciones != '') {
                $('#observacionesOperacionSolicitud').addClass('required');
            }
            $('#observacionesOperacionSolicitud').val(data.observaciones);
            $('#tipoOperacionBack' + idSelectOperaciones).val(data.operacion);
            propiedadMultiSelect('tipoOperacionBack' + idSelectOperaciones);
            Gui.aplicarPoliticaOperacion(data.operacion, idSelectOperaciones);
        }
        $('#tipoOperacion').hide();
        $('#fondosOperacion').hide();
    },
    cargarOperaciones : function ()
    {
        $.ajax(
        {
            type : "POST", 
            url : "radicacionBackServlet", 
            async : false, 
            data : { "accion" : 5, solicitudUsuarioId : $("#hdnSolicitudUsuarioId").val(), mafTarea : $('#hdnMafTareaId').val(), usuario : $('#hdnUsuario').val(), "solicitudPadreId":$("#solicitudPadreId").val(), "tareaId":$("#tareaId").val() },
            cache : false, 
            dataType : 'json', 
            success : function (data)
            {
                var i = 0;
                listaOperacion = new Array();
                $.each(data.datos, function () {
                    listaOperacion[i++] = {'label': this.nombre, 'codigo': this.id};
                });
            },
            error : function (response)
            {
                dialog('Radicar Back Office','Se ha presentando un error consultando los tipos de operación. ' +response.responseText);
            }
        });
    },
    cargarOrigenDestinoFondo : function ()
    {
        $.ajax(
        {
            type : "POST", 
            url : "radicacionBackServlet", 
            async : false, 
            data : { "accion" : 6 },
            cache : false, 
            dataType : 'json', 
            success : function (data)
            {
                for (o in data.datos)
                {
                    $('#fondosOperacion').append($("<option><\/option>").attr("value", data.datos[o].id).text(data.datos[o].nombre));
                }
            },
            error : function (response)
            {
                dialog('Radicar Back Office','No es posible ejecutar el proceso. (cargarOrigenDestinoFondo)' +response.responseText);
            }
        });
    },
    aplicarPoliticaOperacion : function (operacionId, i)
    {
        var politicaCampos = [];
        politicaCampos = Politica.obtenerPoliticaCamposOperacionRadicacionBack(operacionId);
        if (politicaCampos[0] == 1)
        {
            $('#valor' + i).attr('disabled', false);
            $('#cantidadCheques' + i).attr('disabled', false);
        }
        else 
        {
            $('#valor' + i).attr('disabled', true);
            $('#valor' + i).val('');
            $('#cantidadCheques' + i).attr('disabled', true);
            $('#cantidadCheques' + i).val('');
        }
        if (politicaCampos[1] == 1) {
            $('#cantidadFormularios' + i).attr('disabled', false);
        }
        else {
            $('#cantidadFormularios' + i).attr('disabled', true);
            $('#cantidadFormularios' + i).val('');
        }
    }
}

var Onbase = {
    obtenerDocumentos : function () {
        var arrayParametros = new Array();
        arrayParametros.push({ name : "accion", value : "4" });
    }
}

function mostrarDocumentosOnbase() {
    constructorOnbase();
    repintarDocumentosOnbase(idDivOnBaseBack);
}

function agruparColumnas(idColumna)
{
    var $rows = $('#tablaResultados tbody tr');
    var items = [], itemtext = [], currGroupStartIdx = 0, itemsId = [];
    $rows.each(function (i)
    {
        var $this = $(this);
        var itemCell = $(this).find('td:eq(' + idColumna + ')')
        var item;
        var itemId;
        if (idColumna == 0)
        {
            item = itemCell.find('.solicitudSimilar').val();
        }
        else if (idColumna == 1 || idColumna == 9)
        {
            item = itemCell.find('a[href$="#"]').attr('id');
            if (idColumna == 9)
            {
                itemId = itemCell.find('a[href$="#"]').attr('name');
            }
        }
        else 
        {
            item = itemCell.text();
            if (idColumna == 6)
            {
                item = itemCell.attr('id');
                if ($.inArray(itemCell.attr("id"), itemsId) ===  - 1)
                {
                    itemsId.push(itemCell.attr("id"));
                }
            }
        }
        if ($.inArray(item, itemtext) ===  - 1 && idColumna != 9)
        {
            itemCell.remove();
            itemtext.push(item);
            if (idColumna == 6)
            {
                items.push([i, itemCell.text()]);
            }
            else 
            {
                items.push([i, item]);
            }
            groupRowSpan = 1;
            currGroupStartIdx = i;
            $this.data('rowspan', 1)
        }
        else if ($.inArray(itemId, itemtext) ===  - 1 && idColumna == 9)
        {
            itemCell.remove();
            items.push([i, item]);
            itemtext.push(itemId);
            groupRowSpan = 1;
            currGroupStartIdx = i;
            $this.data('rowspan', 1)
        }
        else 
        {
            itemCell.hide();
            var rowspan = $rows.eq(currGroupStartIdx).data('rowspan') + 1;
            $rows.eq(currGroupStartIdx).data('rowspan', rowspan);
        }
    });
    $.each(items, function (i)
    {
        var $row = $rows.eq(this[0]);
        var rowspan = $row.data('rowspan');
        if (idColumna == 0)
        {
            $('#tablaResultados tbody').find('tr:eq(' + this[0] + ')').find('td:eq(' + idColumna + ')').before('<td rowspan="' + rowspan + '"><input type=\'radio\' name=\'rbnSolicitudSimilar\' value="' + this[1] + '" class=\'solicitudSimilar\' /><\/td>');
        }
        else if (idColumna == 1)
        {
            $('#tablaResultados tbody').find('tr:eq(' + this[0] + ')').find('td:eq(' + idColumna + ')').before('<td rowspan="' + rowspan + '"><center><a href=\'#\' id="' + this[1] + '"><span class=\"ui-icon ui-icon-note verCaso\"><\/span><\/a><\/center><\/td>');
        }  
        else if (idColumna == 2)
        {
            $('#tablaResultados tbody').find('tr:eq(' + this[0] + ')').find('td:eq(' + idColumna + ')').before('<td rowspan="' + rowspan + '"><center>' + this[1] + '<\/center><\/td>');
        }
        else if (idColumna == 6)
        {
             $('#tablaResultados tbody').find('tr:eq(' + this [0] + ')').find('td:eq(' + idColumna + ')').before('<td id="'+itemsId[i]+'" rowspan="' + rowspan + '"><center> ' + this[1]+ '<\/center><\/td>');
        }
        else if (idColumna == 9)
        {
            $row.append('<td rowspan="' + rowspan + '"><center><a href=\'#\' id="' + this[1] + '"><span class=\"ui-icon ui-icon-search verDocumentos\"><\/span><\/a><\/center><\/td>');
        }
        else 
        {
            $('#tablaResultados tbody').find('tr:eq(' + this[0] + ')').find('td:eq(' + idColumna + ')').before('<td rowspan="' + rowspan + '">' + this[1] + '<\/td>');
        }
    });
}

function maximaLongitud(texto, maxlong)
{
    var in_value, out_value;
    if (texto.value.length > maxlong)
    {
        /*con estas 3 sentencias se consigue que el texto se reduzca
        al tamaño maximo permitido, sustituyendo lo que se haya
        introducido, por los primeros caracteres hasta dicho limite*/
        in_value = texto.value;
        out_value = in_value.substring(0, maxlong);
        texto.value = out_value;
        return false;
    }
    return true;
}

function mostrarDocumentosSolicitud(esSimilar, solicitudPadreId) {
    if (esSimilar == 0) {
        $("#hdnSolicitudId").val(solicitudPadreId);
        $("#hdnSolicitudUsuarioId").val("");
        $("#hdnAdminVariableDocumentosOnbase").val('0');
        repintarDocumentosOnbase(idDivOnBaseBack);
        $('#verDocumentosActuales').hide();
    }
    else {
        $('#verDocumentosActuales').show();
        $("#hdnSolicitudUsuarioId").val(solicitudPadreId);
        $("#hdnAdminVariableDocumentosOnbase").val('1');
        repintarDocumentosOnbase(idDivOnBaseBack);
    }
}

function propiedadMultiSelect(nombreSelect)
{
    $("#" + nombreSelect).multiselect({ multiple : false, header : "Seleccione una Operaci&oacute;n...", selectedList : 1}).multiselectfilter();
    $("#" + nombreSelect).multiselect('refresh');
    $('.ui-multiselect').attr('style', 'width:100%');
    $('.ui-multiselect-menu').attr('style', 'width:400px');
    $('.ui-multiselect-filter').show();
}

function dialog(titulo, contenido)
{
    $dialog = $('<div><\/div>').html("<center>" + contenido + "<\/center>").dialog(
    {
        autoOpen : true, title : titulo, modal : true, resizable : false, width : "70%", draggable : true, buttons : 
        {
            "Aceptar" : function ()
            {
                $(this).dialog("close");
            }
        },
        open : function ()
        {
            $('.ui-dialog-buttonpane').find('button:contains("Aceptar")').button(
            {
                icons : 
                {
                    primary : 'ui-icon-check'
                }
            });
        }
    });
}

function consultarSimilares()
{
    mostrarDocumentosSolicitud(0, $("#solicitudPadreId").val());
    var gritterId = Notificador.mostrarMensaje('Consultando Similares', 'Un momento por favor ...');
    var html = "";
    indConsultaOperacionesSimilares = 1;
    $.ajax( {
        type : "POST", 
        url : "consultasml", 
        async : true, 
        data : { "accion" : 1, "solicitudPadreId":$("#solicitudPadreId").val(), "codigoSolicitud":$("#TNumRadicacion").val(), 
                 "numeroDocumento" : $('#TNumId').val(), "fechaCartaSolicitud" : $('#fechaCartaSolicitud').val() },
        cache : false, 
        dataType : 'json', 
        success : function (data) 
        {
            if (data.datos.length > 0)
            {
                html += "<fieldset><legend style='color:#666699;'>Solicitudes Con Operaciones Similares<\/legend><br\/>";
                html += "<table cellpadding='0' cellspacing='0' border='0' class='display' id='tablaResultados'>";
                html += "<thead>";
                html += "<tr>";
                html += "<th>Selecci&oacute;n solicitud<\/th>";
                html += "<th>Ver Caso<\/th>";
                html += "<th>N&uacute;mero Radicado<\/th>";
                html += "<th>Fecha Carta / Solicitud<\/th>";
                html += "<th>Tipo de Operaci&oacute;n<\/th>";
                html += "<th>Valor<\/th>";
                html += "<th>Forma de radicaci&oacute;n<\/th>";
                html += "<th>Consecutivo Carta<\/th>";
                html += "<th>Moneda<\/th>";
                html += "<th>Ver Documentos<\/th>";
                html += "<\/tr>";
                html += "<\/thead>";
                html += "<tbody>";
                
                $.each(data.datos, function (key, value) 
                {
                    html += "<tr>";
                    html += "<td><input type='radio' name='rbnSolicitudSimilar' value='" + value.id + "' class='solicitudSimilar' /><\/td>";
                    html += "<td><center><a href='#' id='" + value.id + "'><span class=\"ui-icon ui-icon-note verCaso\"><\/span><\/a><\/center><\/td>";
                    html += "<td><center>" + value.numeroRadicado + "<\/center><\/td>";
                    html += "<td><center>" + value.fechaCarta + "<\/center><\/td>";
                    html += "<td>" + value.operacion + "<\/td>";
                    html += "<td>" + value.valor + "<\/td>";
                    html += "<td id="+value.id+"><center>" + value.formaRadicacion + "<\/center><\/td>";
                    html += "<td><center>" + value.consecutivoCarta + "<\/center><\/td>";
                    html += "<td><center>" + value.moneda + "<\/center><\/td>";
                    html += "<td><center><a href='#' id='" + value.idSolicitudUsuario + "' name='"+value.id+"'><span class=\"ui-icon ui-icon-search verDocumentos\"><\/span><\/a><\/center><\/td>";
                    html += "<\/tr>";
                });
                html += "<\/tbody>";
                html += "<\/table><br/><\/fieldset>";
                html += "<br/>";
            }                 

            html += "<table>";
            html += "<tr>";
            html += "<td>Es una Solicitud Nueva?<\/td>";
            html += "<td>";
            html += "<select id='tipoSolicitud' class='cajaTexto' disabled>";
            html += "<option value='1' selected>Si<\/option>";
            html += "<option value='0'>No<\/option>";
            html += "<\/select>";
            html += "<\/td>";
            html += "<td><input type='checkbox' name='rbnSolicitudRepetida' id='rbnSolicitudRepetida_1' value='1' class='solicitudRepetida' disabled='disabled'/><\/td><td>Solicitud repetida<\/td>";
            html += "<\/tr>";
            html += "<tr><td colspan='2'><\/td><td><input type='checkbox' name='rbnSolicitudRepetida' id='rbnSolicitudRepetida_2' value='2' class='solicitudRepetida' disabled='disabled'/>\<\/td><td>Posible solicitud repetida<\/td><\/tr>";
            html += "<tr><td colspan='2'><\/td><td><input type='checkbox' name='rbnOriginalRecibido' id='rbnOriginalRecibido' disabled='disabled'/><\/td><td>Original recibido<\/td><\/tr>";
            html += "<\/table>";
            html += "<br/>";
            $('#dvConsultaSimilares').html(html);

            $('#tablaResultados').dataTable( 
            {
                'bJQueryUI' : false,
                'bSortClasses': false,
                'aaSortingFixed': [[2,'desc'], [3,'asc'], [4,'asc'], [5,'asc'], [6,'asc'], [7,'asc'], [8,'asc']],
                'bFilter' : false,
                'bRetrieve' : true, 
                'bLengthChange' : false, 
                'bPaginate' : false, 
                'bInfo' : false,
                'aoColumnDefs': [{ "bSortable": false, "aTargets": [0, 1, 2, 3, 4, 5, 6, 7, 8, 9] }]
            });
            agruparColumnas(0);
            agruparColumnas(1);
            agruparColumnas(2);
            agruparColumnas(6);
            agruparColumnas(9);
            
            if ($('#hdnSolicitudOriginal').val() == 1)
            {
                /*Indica que la solicitud actual es original*/
                $('#rbnOriginalRecibido').prop('checked', true);
            }
            else 
            {
                /*Indica que la solicitud actual es Otra*/
                $('#rbnOriginalRecibido').prop('checked', false);
            }
            $('.solicitudRepetida').unbind('click');
            $('.solicitudRepetida').bind('click', function ()
            {
                /*Las opciones de rbnSolicitudRepetida son excluyentes.*/
                if ($(this).attr('checked'))
                {
                    if ($('#rbnSolicitudRepetida_' + $(this).val()).val() == 1)
                    {
                        $('#rbnSolicitudRepetida_2').attr('checked', false);
                    }
                    else 
                    {
                        $('#rbnSolicitudRepetida_1').attr('checked', false);
                    }
                }
            });
            $('.solicitudSimilar').unbind('click');
            $('.solicitudSimilar').bind('click', function ()
            {
                /*Por Defecto NO cuando se selecciona una solicitud de la lista*/
                $('#tipoSolicitud').val(0);
                $('#tipoSolicitud').attr('disabled', false);
                /*Es solicitud nueva*/
                if ($('#tipoSolicitud').val() == 1)
                {
                    $('#rbnSolicitudRepetida_1').prop('checked', false);
                    $('#rbnSolicitudRepetida_2').prop('checked', true);
                }
                else 
                {
                    $('#rbnSolicitudRepetida_1').prop('checked', true);
                    $('#rbnSolicitudRepetida_2').prop('checked', false);
                }
                $('#tipoSolicitud').unbind('change');
                $('#tipoSolicitud').bind('change', function ()
                {
                    solicitudSimilarId = $('input:radio[name="rbnSolicitudSimilar"]:checked').val();
                    /*Es solicitud nueva*/
                    if ($('#tipoSolicitud').val() == 1)
                    {
                        $('#rbnSolicitudRepetida_1').prop('checked', false);
                        $('#rbnSolicitudRepetida_2').prop('checked', true);
                    }
                    else 
                    {
                        $('#rbnSolicitudRepetida_1').prop('checked', true);
                        $('#rbnSolicitudRepetida_2').prop('checked', false);
                    }
                });
            });
            $('.verCaso').bind('click', function ()
            {
                mostrarDialogoCaso($(this).parent().attr('id'));
                return false;
            });
            $('.verDocumentos').bind('click', function ()
            {
                mostrarDocumentosSolicitud(1, $(this).parent().attr('id'));
                return false;
            });
            Notificador.ocultarMensaje(gritterId);
        },
        error : function ()
        {
            Notificador.ocultarMensaje(gritterId);
            dialog('Radicar Back Office', 'No es posible ejecutar el proceso (consultarSimilares)');
        }
    });
    $("#ConsultarSimilares").blur();
    return false;
}
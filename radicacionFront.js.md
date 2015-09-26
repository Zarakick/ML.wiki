/* 
  - Autor(es): Maria Paula Cabra Silva
  - Fecha: 21/10/2011
  - Descripcion: Radicacion Front de Flujo CSC
*/
var i=0;
var gritterId;
var expresionesRegulares;
var count = 0;
var digitoVerificacionXIdentificacion = "";
var digitoVerificacionXProducto = "";
var control;
var solicitudUsuario;
var ClienteConsultadoPrimerNombre = "";
var ClienteConsultadoSegundoNombre = ""; 
var ClienteConsultadoPrimerApellido = "";
var ClienteConsultadoSegundoApellido = "";
var ClienteConsultadoTipoId = "";
var ClienteConsultadoNumeroId = "";
var ClienteConsultadoSegmento = "";
var ClienteConsultadoNombreSegmento = "";
var ClienteConsultadoCorreoElectronico = "";
var ClienteConsultadoUnidadNegocio = "";
var ClienteConsultadoTelefono = "";
var listaRadicados = { };
var queryObj = {};
var cscAsociado = "";
var numID = "";
var tipoID = "";
var numProducto = "";
var tipoProducto = "";
var arrayUnidadesNegocio = new Array();

$(document).ready( function() 
{   
    expresionesRegulares = obtenerExpresionesRegulares('CscMl001');
    construirDialogMensaje();
    poblarSelectRadicacionFront();
    poblarSelectFormaRadicacion();
    poblarSelectFormaRadicacionXUsuario();
    poblarSelectOficinaRadicacionFront();
    estilos();
    constructorOnbase();
    habilitaBotonGeneraNumeroRadicado();
    $('#numIdentificacion').focusout(function (event){ validacionesRF(); return false; });
    $('#numProducto').focusout(function (event)
    {
        tipoProducto = $('#tipoProducto').val();
        numProducto = $('#numProducto').val();
        if ((tipoProducto != "") && (numProducto != ""))
        {
            validacionesRF();
        }
        return false;
    });
    
    $('#consultarCRM').live('click', function ()
    {
        tipoID = $('#tipoIdentificacion').val();
        numID = $('#numIdentificacion').val();
        tipoProducto = $('#tipoProducto').val();
        numProducto = $('#numProducto').val();
        if ((tipoID != "") && (numID != ""))
        {
            consultaCRM();
        }
        else if ((tipoProducto != "") && (numProducto != ""))
        {
            consultaCRM();
        }
        return false;
    });
});

function estilos()
{
    $("#tipoProducto").focus();
    
    $('#limpiarRegistro').button({icons:{primary:"ui-icon-refresh"}});
    $('#consultarCRM').button({icons:{primary:"ui-icon-search"}});
    $('#generaNumeroRadicado').button({icons:{primary:"ui-icon-circle-plus"}});
    $('#bandeja').button({icons:{primary:"ui-icon-home"}});
    $('#continuar').button({icons:{primary:"ui-icon-arrowthick-1-e"}});
    $('#consultarCRM').button({ disabled: true });
    $('#generaNumeroRadicado').button({ disabled: true });
    $('#continuar').button({ disabled: true });
    
    $('#InfoClienteConsultadoRazonSocial').addClass('cajaTextoNoEditable');
    $('#InfoClienteConsultadoTipoId').addClass('cajaTextoNoEditable');
    $('#InfoClienteConsultadoNumeroId').addClass('cajaTextoNoEditable');
    $('#InfoClienteConsultadoSegmento').addClass('cajaTextoNoEditable');
    $('#InfoClienteConsultadoCorreoElectronico').addClass('cajaTextoNoEditable');
    $('#InfoClienteConsultadoFechaRadicacion').addClass('cajaTextoNoEditable');
    $('#InfoClienteConsultadoHoraRadicacion').addClass('cajaTextoNoEditable');
    $('#InfoClienteCSCAsociado').addClass('cajaTextoNoEditable');
    $('#InfoClienteConsultadoUnidadNegocioInput').addClass('cajaTextoNoEditable');
   // $('#InfoClienteConsultadoFormaRadicacionInput').addClass('cajaTextoNoEditable');
    $('#tablaNumeroRadicacion').addClass('display');
    $('#tituloRadicacionFront').addClass('subTituloPagina');
  
    $('#numIdentificacion').addClass('required SoloNumero');
    $('#numProducto').addClass('required SoloNumero');
    $('#numSolicitudes').addClass('required SoloNumero');
    
    $("#divTablaNumeroRadicacion").hide();
    $('#infoUnidadNegocio').hide();

    $('#tipoIdentificacion').change(function(){ busquedaTipoID(); return false; });
    $('#tipoProducto').change(function(){ busquedaTipoProducto(); return false; });
    $('#InfoClienteConsultadoUnidadNegocio').live('change', function (){ $('#infoUnidadNegocio').show(); return false; });
    $('#InfoClienteConsultadoFormaRadicacion').live('change',function (){$('#infoUnidadNegocio').hide();
       // $('#InfoClienteConsultadoFormaRadicacionInput').val($('#InfoClienteConsultadoFormaRadicacion').val());
        habilitaBotonGeneraNumeroRadicado();
        return false;
    });
 
    $('#numSolicitudes').keydown(function(e){ if(e.keyCode == 9){ $("#consultarCRM").focus(); return false; } });
    $('#numSolicitudes').keydown(function(e){ if(e.keyCode == 13){ validacionesRF(); return false; } });
    //$('#numProducto').keydown(function(e){ if(e.keyCode == 13){ $("#consultarCRM").focus();  return false; } });
    //$('#numIdentificacion').keydown(function(e){ if(e.keyCode == 13){ $("#consultarCRM").focus(); return false; } });
    
    $('#generaNumeroRadicado').live('click', function() 
    {
        $('#InfoClienteConsultadoUnidadNegocioInput').val($('#InfoClienteConsultadoUnidadNegocio').val());
        //$('#InfoClienteConsultadoFormaRadicacionInput').val($('#InfoClienteConsultadoFormaRadicacion').val());
        $('#InfoClienteConsultadoFormaRadicacion').addClass('cajaTextoNoEditable');
        if($("#InfoClienteCSCAsociado").val() != "")
        {
            $('#infoUnidadNegocio').hide();
            $("#tdUnidadNegSelect").hide();
            $("#tdFormaRadSelect").hide();
            $("#tdUnidadNegInput").show();
            //$("#tdFormaRadInput").show();//Eliminar si no genera conflicto MCABRA 27/05/2015
            generaRadicacion();
            count++;
            $('#generaNumeroRadicado').button( "option", "disabled", true );
        }
        else
        {
          $("#textoRespuestaCscAsociado").text("ATENCION: No es posible generar un numero de radicado si no hay un CSC Asociado relacionado.");
        }
        return false;
    });
    
    $('#limpiarRegistro').click(function(){ window.location.reload(); return false; });
    $('#continuar').click(function(){ consumirAsigna(); $('#continuar').button({ disabled: true }); return false; });
    
    $("#InfoClienteConsultadoUnidadNegocio").live("change", function ()
    {
        var gritterUnidadNegocio = Notificador.mostrarMensaje('Consultando CSC Asociado', 'Un momento por favor...');
        $.post("radicacionfrontservletml", { "accion" : 4, "InfoClienteConsultadoUnidadNegocio" : $("#InfoClienteConsultadoUnidadNegocio").val() },
        function (dataUN)
        {
            if (dataUN.e == '0')
            {
                if (dataUN.mostrarMsjInformativo == "S")
                {
                    $("#textoRespuestaCscAsociado").text(dataUN.textoRespuestaCscAsociado);
                }
                else 
                {
                    $("#textoRespuestaCscAsociado").text("");
                }
                $("#InfoClienteCSCAsociado").val(dataUN.InfoClienteCSCAsociado);
                cscAsociado = dataUN.cscAsociado;
                habilitaBotonGeneraNumeroRadicado();
            }
            else if (dataUN.e == '1')
            {
                mensajeDialog('Radicar Nueva Solicitud', dataUN.expUnidadNegocio);
            }
            Notificador.ocultarMensaje(gritterUnidadNegocio);
        })
        /*.error(function (response)
        {
            Notificador.ocultarMensaje(gritterUnidadNegocio);
            mensajeDialog('Radicar Nueva Solicitud', 'No fue posible hacer la consulta del CSC Asociado, intentar nuevamente y si el error persiste consulte con el administrador. ' + response.responseText);
        });*/
        //Modificado a estado .fail-- Kevin Marzola 10/06/2015
        .fail(function (response)
        {
            Notificador.ocultarMensaje(gritterUnidadNegocio);
            mensajeDialog('Radicar Nueva Solicitud', 'No fue posible hacer la consulta del CSC Asociado, intentar nuevamente y si el error persiste consulte con el administrador. ' + response.responseText);
        });
        return false;
    });
    
    $('#tituloBienvenidoModuloRadicacion').attr('align', 'center');
    $('#tdBusquedaIdentificacion').attr('style', 'font-weight:bold');
    $('#tdTipoId').attr('style', 'width:150px');
    $('#tdTipoProd').attr('style', 'width:150px');    
    $('#tdTipoIdentificacion').attr('style', 'width:225px');
    $('#tdTipoProducto').attr('style', 'width:225px');
    $('#tipoIdentificacion').attr('style', 'width:220px');
    $('#tipoProducto').attr('style', 'width:220px');
    $('#tdNumIdentificacion').attr('style', 'width:160px');
    $('#tdNumProducto').attr('style', 'width:160px');    
    $('#numIdentificacion').attr('size', '20');
    $('#numIdentificacion').attr('maxlength', '11');
    $('#numProducto').attr('size', '20');
    $('#numProducto').attr('maxlength', '16');
    $('#numSolicitudes').attr('size', '20');
    $('#numSolicitudes').attr('maxlength', '2');
    $('#numSolicitudes').attr('value', '1');
    
    $('#tablaInfoClienteConsultado').addClass('tablaForm');    
}

function borrarCampos()
{
    $('#numProducto').val('');
    $('#numIdentificacion').val('');
    $('#InfoClienteConsultadoRazonSocial').val('');
    $('#InfoClienteConsultadoTipoId').val('');
    $('#InfoClienteConsultadoNumeroId').val('');
    $('#InfoClienteConsultadoSegmento').val('');
    $('#InfoClienteConsultadoCorreoElectronico').val('');
    $('#InfoClienteConsultadoUnidadNegocio').val('');
    $('#InfoClienteConsultadoFechaRadicacion').val('');
    $('#InfoClienteConsultadoHoraRadicacion').val('');
    $('#InfoClienteConsultadoUnidadNegocioInput').val('');
   // $('#InfoClienteConsultadoFormaRadicacionInput').val('');
    $('#infoUnidadNegocio').hide();
    $("#tdUnidadNegInput").hide();
    //$("#tdFormaRadInput").hide();//Eliminar si no genera conflicto MCABRA 27/05/2015
    $("#tdUnidadNegSelect").show();
    $("#tdFormaRadSelect").show();
}

function busquedaTipoID()
{
    borrarCampos();
    var criterioBusquedaIdentificacion = $('#tipoIdentificacion').val();
    if(criterioBusquedaIdentificacion != 0)
    {
        $('#tipoProducto').attr('disabled', true);
        $('#tipoProducto').addClass('cajaTextoNoEditable');
        $('#numProducto').attr('disabled', true);
        $('#numProducto').addClass('cajaTextoNoEditable');
        $('#consultarCRM').button( "option", "disabled", false );
        $('#numIdentificacion').focus();
        $('#infoCriterioBusqueda').hide();
    }
    if(criterioBusquedaIdentificacion == "0")
    {
        $('#tipoProducto').removeAttr('disabled');
        $('#tipoProducto').removeClass('cajaTextoNoEditable');
        $('#numProducto').removeAttr('disabled');
        $('#numProducto').removeClass('cajaTextoNoEditable');
        $('#consultarCRM').button( "option", "disabled", false );
        $('#infoCriterioBusqueda').show();
    }
}

function busquedaTipoProducto()
{
    borrarCampos();
    var criterioBusquedaProducto = $('#tipoProducto').val();
    if(criterioBusquedaProducto != 0)
    {
        $('#tipoIdentificacion').attr('disabled', true);
        $('#tipoIdentificacion').addClass('cajaTextoNoEditable');
        $('#numIdentificacion').attr('disabled', true);
        $('#numIdentificacion').addClass('cajaTextoNoEditable');
        $('#consultarCRM').button( "option", "disabled", false );
        $('#numProducto').focus();
        $('#infoCriterioBusqueda').hide();
    }
    if(criterioBusquedaProducto == "0")
    {
        $('#tipoIdentificacion').removeAttr('disabled');
        $('#tipoIdentificacion').removeClass('cajaTextoNoEditable');
        $('#numIdentificacion').removeAttr('disabled');
        $('#numIdentificacion').removeClass('cajaTextoNoEditable');
        $('#consultarCRM').button( "option", "disabled", false );
        $('#infoCriterioBusqueda').show();
    }
}

function poblarSelectRadicacionFront()
{
    var gritterPoblarSelect = Notificador.mostrarMensaje('Consultando', 'Un momento por favor...');
    $.post("consultasml", { "accion":2 },
    function (data)
    {
        Notificador.ocultarMensaje(gritterPoblarSelect);
        $("#tipoIdentificacion").append(data.tagTipoID);
        $("#tipoProducto").append(data.tagTipoProducto);
    })
    /*.error(function (response)
    {
        Notificador.ocultarMensaje(gritterPoblarSelect);
        mensajeDialog('Radicar Nueva Solicitud', 'No fue posible hacer la consulta de los datos de Radicar Nueva Solicitud, intentar nuevamente y si el error persiste consulte con el administrador. ' + response.responseText);
    });*/
     //Modificado a estado .fail-- Kevin Marzola 10/06/2015
     .fail(function (response)
    {
        Notificador.ocultarMensaje(gritterPoblarSelect);
        mensajeDialog('Radicar Nueva Solicitud', 'No fue posible hacer la consulta de los datos de Radicar Nueva Solicitud, intentar nuevamente y si el error persiste consulte con el administrador. ' + response.responseText);
    });
     
}
function poblarSelectFormaRadicacion()
{
    var array;
    $.post("radicacionfrontservletml", { "accion" : 5, "dato1" : $("#dato1").val(), "dato4" : $("#dato4").val(), "tareaId" : $("#tareaId").val() },
    function (data)
    {
        $("#InfoClienteConsultadoFormaRadicacion").autocomplete(
        {
            source : function (request, response)
            {
                array = ($.map(data, function (item)
                {
                    var formaRadicar = item.tagFormaRadicacion.split("-");
                    return {label:formaRadicar[1]}
                }));
                response($.ui.autocomplete.filter(array, request.term));
            }
        });
    })/*.error(function (response)
    {
        Notificador.ocultarMensaje(gritterformRad);
        mensajeDialog('Radicar Nueva Solicitud', 'No fue posible hacer la consulta de formas de radicar, intentar nuevamente y si el error persiste consulte con el administrador. ' + response.responseText);
    });*/
         //Modificado a estado .fail-- Kevin Marzola 10/06/2015
         .fail(function (response)
    {
        Notificador.ocultarMensaje(gritterformRad);
        mensajeDialog('Radicar Nueva Solicitud', 'No fue posible hacer la consulta de formas de radicar, intentar nuevamente y si el error persiste consulte con el administrador. ' + response.responseText);
    });

}

function poblarSelectFormaRadicacionXUsuario()
{
    var gritterformRad = Notificador.mostrarMensaje('Consultando', 'Un momento por favor...');
    $.post("radicacionfrontservletml", { "accion":6, "dato1":$("#dato1").val() },
    function (data)
    {
        Notificador.ocultarMensaje(gritterformRad);
        $("#InfoClienteConsultadoFormaRadicacion").val(data.idFormaRadicacion);
    })
    /*.error(function (response)
    {
        Notificador.ocultarMensaje(gritterformRad);
        mensajeDialog('Radicar Nueva Solicitud', 'No fue posible hacer la consulta a la forma de radicación del usuario, intentar nuevamente y si el error persiste consulte con el administrador. ' + response.responseText);
    });*/
    //Modificado a estado .fail-- Kevin Marzola 10/06/2015
    .fail(function (response)
    {
        Notificador.ocultarMensaje(gritterformRad);
        mensajeDialog('Radicar Nueva Solicitud', 'No fue posible hacer la consulta a la forma de radicación del usuario, intentar nuevamente y si el error persiste consulte con el administrador. ' + response.responseText);
    });

}

function poblarSelectOficinaRadicacionFront() 
{
  var arrayObject = "";
  $.post("consultasml", { "accion" : 4, "dato1" : $("#dato1").val() },
    function (data)
    {
        arrayObject = ($.map(data, function (item)
        {
            var arg = item.tagListadoOficinas.split(" -");
            arrayUnidadesNegocio[arg[0]] = arg[1];
        }));
        $("#InfoClienteConsultadoUnidadNegocio").autocomplete(
        {
            source : function (request, response)
            {
                arrayObject = ($.map(data, function (item)
                {
                    var oficina = item.tagListadoOficinas;
                    arrayUnidadesNegocio[item.item] = item.tagListadoOficinas;
                    return {label:oficina}
                }));
                response($.ui.autocomplete.filter(arrayObject, request.term));
            }
        })
    })/*.error(function (response)
    {
        mensajeDialog('Radicar Nueva Solicitud', 'No fue posible hacer la consulta a la forma de radicación de unidades de negocio, intentar nuevamente y si el error persiste consulte con el administrador. ');
    });*/
        //Modificado a estado .fail-- Kevin Marzola 10/06/2015
        .fail(function (response)
    {
        mensajeDialog('Radicar Nueva Solicitud', 'No fue posible hacer la consulta a la forma de radicación de unidades de negocio, intentar nuevamente y si el error persiste consulte con el administrador. ');
    });
        

}

function consultaCRM()
{    
    if (numID != "")
    {
        if (tipoID == "N" || tipoID == "I")
        {
            if (numID.substring(9, 10) != digitoVerificacionXIdentificacion)
            {
                mensajeDialog('Radicar Nueva Solicitud', 'Error en el d&iacute;gito de chequeo ingresado para el Nit.');
            }
            else 
            {
                metodoConsultaCRM();
            }
        }
        else 
        {
            metodoConsultaCRM();
        }
    }
    if (numProducto != "")
    {
        if (tipoProducto == "CCT" || tipoProducto == "CAH" || tipoProducto == "CDT")
        {
            if (numProducto.substring(9, 10) != digitoVerificacionXProducto)
            {
                mensajeDialog('Radicar Nueva Solicitud', 'Error en el d&iacutegito de chequeo ingresado para el producto.');
            }
            else 
            {
                metodoConsultaCRM();
            }
        }
        else 
        {
            metodoConsultaCRM();
        }
    }
}

function metodoConsultaCRM()
{ 
   
        var gritterCRM = Notificador.mostrarMensaje('Consultando CRM', 'Un momento por favor...');
        $.post("consultasml", { "accion" : 3, "tipoIdentificacion" : $('#tipoIdentificacion').val(), "numIdentificacion" : $('#numIdentificacion').val(), 
                                           "tipoProducto" : $('#tipoProducto').val(), "numProducto" : $('#numProducto').val(), "userLdap" : $("#userLdap").val(),
                                           "dato1":$("#dato1").val(), "dato2":$("#dato2").val(),"dato3":$("#dato3").val(), "dato4":$("#dato4").val(),
                                           "tareaId":$("#tareaId").val()},
        function (resultTipoID)
        {
            if (resultTipoID.e == '0')
            {
                if (resultTipoID.clienteArray != undefined)
                {
                    $.each(resultTipoID.clienteArray, function ()
                    {
                        ClienteConsultadoPrimerNombre = this.ClienteConsultadoPrimerNombre;
                        ClienteConsultadoTipoId = this.ClienteConsultadoTipoId == null ? this.ClienteConsultadoTipoDocumento: this.ClienteConsultadoTipoId;
                        ClienteConsultadoNumeroId = this.ClienteConsultadoNumeroId == null ? this.ClienteConsultadoNumeroDocumento: this.ClienteConsultadoNumeroId;
                        ClienteConsultadoSegmento = this.ClienteConsultadoSegmento;
                        ClienteConsultadoNombreSegmento = this.ClienteConsultadoNombreSegmento;
                        ClienteConsultadoCorreoElectronico = this.ClienteConsultadoCorreoElectronico;
                        ClienteConsultadoUnidadNegocio = this.ClienteConsultadoUnidadNegocio;
                        ClienteConsultadoTelefono = this.ClienteConsultadoTelefono;
                    });
                }
                $("#InfoClienteConsultadoRazonSocial").val(ClienteConsultadoPrimerNombre + " " + ClienteConsultadoSegundoNombre + " " + ClienteConsultadoPrimerApellido + " " + ClienteConsultadoSegundoApellido);
                $("#InfoClienteConsultadoTipoId").val(ClienteConsultadoTipoId);
                $("#InfoClienteConsultadoNumeroId").val(ClienteConsultadoNumeroId);
                $("#InfoClienteConsultadoSegmento").val(ClienteConsultadoSegmento + " - " + ClienteConsultadoNombreSegmento);
                $("#InfoClienteConsultadoCorreoElectronico").val(ClienteConsultadoCorreoElectronico);
                if (ClienteConsultadoUnidadNegocio == ""){
                    $("#InfoClienteConsultadoUnidadNegocio").val("");}
                else{ 
                    $("#InfoClienteConsultadoUnidadNegocio").val(ClienteConsultadoUnidadNegocio + " -"+arrayUnidadesNegocio[ClienteConsultadoUnidadNegocio]);}
                if (resultTipoID.mostrarMsjInformativo == "S")
                {
                    $("#textoRespuestaCscAsociado").text(resultTipoID.textoRespuestaCscAsociado);
                }
                else 
                {
                    $("#textoRespuestaCscAsociado").text("");
                }
                $("#InfoClienteCSCAsociado").val(resultTipoID.InfoClienteCSCAsociado);
                $("#InfoClienteConsultadoUnidadNegocio").focus();
                cscAsociado = resultTipoID.cscAsociado;
            }
            else if (resultTipoID.e == '1')
            { 
                $("#InfoClienteConsultadoRazonSocial").val("");
                $("#InfoClienteConsultadoTipoId").val("");
                $("#InfoClienteConsultadoNumeroId").val("");
                $("#InfoClienteConsultadoSegmento").val("");
                $("#InfoClienteConsultadoCorreoElectronico").val("");
                $("#InfoClienteConsultadoUnidadNegocio").val("");
                mensajeDialog('Radicar Nueva Solicitud', resultTipoID.expConsultaCRM);
            }
            habilitaBotonGeneraNumeroRadicado();
            Notificador.ocultarMensaje(gritterCRM);
        })/*.error(function (response)
        {
            Notificador.ocultarMensaje(gritterCRM);
            mensajeDialog('Radicar Nueva Solicitud', 'No fue posible hacer la consulta al servicio de CRM, intentar nuevamente y si el error persiste consulte con el administrador. ' + response.responseText);
        });*/
         //Modificado a estado .fail-- Kevin Marzola 10/06/2015
         .fail(function (response)
        {
            Notificador.ocultarMensaje(gritterCRM);
            mensajeDialog('Radicar Nueva Solicitud', 'No fue posible hacer la consulta al servicio de CRM, intentar nuevamente y si el error persiste consulte con el administrador. ' + response.responseText);
        });

    
}

function validacionesRF()
{
    tipoID = $('#tipoIdentificacion').val();
    numID = $('#numIdentificacion').val();
    if (tipoID == "C" && numID != "")
    {
        $('#numIdentificacion').addClass('CedCiudadaniaRegCivil');
        if ((numID.length <= 7) || (numID.length == 9) || (numID.length > 10)){
        
           messageAlert("numIdentificacion", "La longitud debe ser de hasta 8 posiciones o de 10 posiciones.");
          

        }else if (numID.length == 10){
            if (numID < 1000000000 || numID > 9999999999){
                messageAlert("numIdentificacion", "El rango debe estar entre 1.000.000.000 y 9.999.999.999.");
            }
        }
        else if (numID.length == 8){
            if (numID < 1 || numID > 99999999)
            {
                 messageAlert("numIdentificacion", "El rango de 1 a 8 posiciones debe estar entre 1 y 99.999.999.");
            }
        }
    } else if (tipoID == "E"  && numID != ""){
        $('#numIdentificacion').addClass('CedulaExtranjeria');
        if (numID.length < 1 || numID.length > 6)
        {
             messageAlert("numIdentificacion", "La longitud debe estar entre 1 a 6 posiciones.");
        }
       
    }
    else  if (tipoID == "T"  && numID != ""){
        $('#numIdentificacion').addClass('TarjetaIdentidad');
        if (numID.length < 10 || numID.length > 11){
            messageAlert("numIdentificacion", "La longitud debe ser de 10 o 11 posiciones.");
        }
        if (numID.length == 10){
            if (numID < 1000000000)
            {
                messageAlert("numIdentificacion", "El rango de 10 posiciones debe ser mayor a 1.000.000.000.");
            }
        }
    }
    else  if (tipoID == "R"  && numID != ""){
        $('#numIdentificacion').addClass('CedCiudadaniaRegCivil');
        if (numID.length < 1 || numID.length == 9 || numID.length > 10)
        {
            messageAlert("numIdentificacion", "La longitud debe ser de hasta 8 posiciones o de 10 posiciones.");  
        }
        if (numID.length == 10){
            if (numID < 1000000000){
                messageAlert("numIdentificacion", "El rango de 10 posiciones debe ser mayor a 1.000.000.000.");
            }
        }
    }
    else  if (tipoID == "N"  && numID != ""){
        $('#numIdentificacion').addClass('NitEmpresa');
        digitoVerificacionXIdentificacion = calcularDigitoVerificacionNIT("numIdentificacion");
        if (numID.length < 10 || numID.length > 10){
             messageAlert("numIdentificacion", "La longitud debe ser de 10 posiciones.");  
        }
        if (numID.length == 10){
            if (numID < 8000000000 || numID > 9999999999){
                messageAlert("numIdentificacion", "El rango debe estar entre 800.000.000-X y 999.999.999-X.");
            }
        }
    }
    else  if (tipoID == "I"  && numID != ""){
        $('#numIdentificacion').addClass('NitExtranjeria')
        digitoVerificacionXIdentificacion = calcularDigitoVerificacionNIT("numIdentificacion");
        if (numID.length < 10 || numID.length > 10){
            messageAlert("numIdentificacion", "La longitud debe ser de 10 posiciones.");    
        }
        if (numID.length == 10){
            if (numID < 6000000000 || numID > 7999999999)
            {
                messageAlert("numIdentificacion", "El rango debe estar entre 600.000.000-X  y 799.999.999-X.");
            }
        }
    }
    tipoProducto = $('#tipoProducto').val();
    numProducto = $('#numProducto').val();
    var numProductoCalculaDV = numProducto.substring(1, numProducto.length-1);
    if (tipoProducto == "CCT" || tipoProducto == "CAH")
    {
        $('#numProducto').addClass('CuentaCorrienteAhorrosCDT');
        var countCuenta = 10 - numProducto.length;
        for (var i = 0;i < countCuenta;i++)
        {
            numProducto = "0" + numProducto;
        }
        $('#numProducto').val(numProducto);
        numProductoCalculaDV = numProducto.substring(1, numProducto.length - 1);
        if (numProducto.length < 10 || numProducto.length > 10 || numProducto.substring(0, 1) != 0)
        {
            $('#numProducto').attr('rel', 'La longitud debe ser de 10 posiciones incluyendo d&iacutegito de verificaci&oacuten y anteponiendo un cero a la izquierda.');
        }
        if (numProducto.length == 10)
        {
            digitoVerificacionXProducto = digitoDeVerificacion(numProductoCalculaDV);
        }
    }
    if (tipoProducto == "CDT")
    {
        $('#numProducto').addClass('CuentaCorrienteAhorrosCDT');
        if (numProducto.length < 10 || numProducto.length > 10 || numProducto.substring(0, 1) != 0)
        {
            $('#numProducto').attr('rel', 'La longitud debe ser de 10 posiciones.');
        }
        if (numProducto.length == 10)
        {
            digitoVerificacionXProducto = digitoDeVerificacion(numProductoCalculaDV);
        }
    }
    if (tipoProducto == "TCR")
    {
        $('#numProducto').addClass('TarjetaCredito');
        if (numProducto.length != 16)
        {
            $('#numProducto').attr('rel', 'La longitud debe ser de 16 posiciones.');
        }
    }
}


function habilitaBotonGeneraNumeroRadicado()
{
    if ($('#InfoClienteConsultadoFormaRadicacion').val() != 0 && $('#InfoClienteConsultadoRazonSocial').val() != "" && $("#InfoClienteConsultadoUnidadNegocio").val() != "")
    {
        $('#generaNumeroRadicado').button("option", "disabled", false);
        $("#generaNumeroRadicado").focus();
    }
    if ($('#InfoClienteConsultadoFormaRadicacion').val() == 0 || $("#InfoClienteConsultadoUnidadNegocio").val() == "")
    {
        $('#generaNumeroRadicado').button("option", "disabled", true);
    }
    return false;
}

function generaRadicacion()
{
    $('#continuar').button( "option", "disabled", false );

    var d = new Date();
    var dat = ((d.getDate() < 10) ? "0" : "") + d.getDate();
    var mon = (((d.getMonth() + 1) < 10) ? "0" : "") + (d.getMonth() + 1);
    var year = (d.getFullYear() < 1000) ? d.getFullYear() + 1900 : d.getFullYear();
    var todayDate = dat + "/" + mon + "/" + year;
    
    var hour = d.getHours();
    var min = ((d.getMinutes() < 10) ? "0" : "") + d.getMinutes();
    var sec = ((d.getSeconds() < 10) ? "0" : "") + d.getSeconds();
    var todayTime = hour + ":" + min + ":" + sec;
    
    queryObj["tareaId"] = $("#tareaId").val();//Se le da el valor al queryObj para que en el cargue de archivos sea exitoso
    queryObj["usuario"] = $("#dato1").val();
    var gritterGeneraRadicacion = Notificador.mostrarMensaje('Generando la radicaci&oacute;n', 'Un momento por favor...');
    $.post("radicacionfrontservletml", {"accion":2, "numSolicitudes":$('#numSolicitudes').val(),
                                      "ClienteConsultadoPrimerNombre":ClienteConsultadoPrimerNombre,
                                      "ClienteConsultadoSegundoNombre":ClienteConsultadoSegundoNombre,
                                      "ClienteConsultadoPrimerApellido":ClienteConsultadoPrimerApellido,
                                      "ClienteConsultadoSegundoApellido":ClienteConsultadoSegundoApellido,
                                      "ClienteConsultadoSegmento":ClienteConsultadoSegmento,
                                      "ClienteConsultadoCorreoElectronico":ClienteConsultadoCorreoElectronico,
                                      "InfoClienteConsultadoUnidadNegocio":$('#InfoClienteConsultadoUnidadNegocio').val(),
                                      "ClienteConsultadoTelefono":ClienteConsultadoTelefono,
                                      "InfoClienteConsultadoFormaRadicacion":$('#InfoClienteConsultadoFormaRadicacion').val(),
                                      "InfoClienteConsultadoTipoId":$('#InfoClienteConsultadoTipoId').val(), "InfoClienteConsultadoNumeroId":$('#InfoClienteConsultadoNumeroId').val(),
                                      "tipoIdentificacion":$('#tipoIdentificacion').val(), "numIdentificacion":$('#numIdentificacion').val(),
                                      "tipoProducto" : $('#tipoProducto').val(), "numProducto" : $('#numProducto').val(),
                                      "dato1":$("#dato1").val(), "dato4":$("#dato4").val(), "cscAsociado":cscAsociado},
    function(resultadoGenerarNumeroRadicado)
    {
        if(resultadoGenerarNumeroRadicado.e == '0')
        {
            $("#InfoClienteConsultadoFechaRadicacion").val(todayDate);
            $("#InfoClienteConsultadoHoraRadicacion").val(todayTime);
            $('#solicitudPadreId').val(resultadoGenerarNumeroRadicado.appSolicitudId);
            
            $("#divTablaNumeroRadicacion").show();
            oTable = $("#tablaNumeroRadicacion").append("<tbody>");
            var i = 1;
            $.each(resultadoGenerarNumeroRadicado.esquemas, function() 
            {
                var b = "";      
                b = "<tr class=''>" +
                        "<td align ='center' id='id"+i+"'>"+ i +"<\/td>" +
                        "<td align ='center' id='codigo"+i+"'>"+ this.codigoRadicacion +"<\/td>" +
                        "<td align ='center'><span id='clicCargar"+i+"' class='ui-icon ui-icon-transferthick-e-w cursorImage' onclick='cargarListadoDocumentos(\"" + this.appSolicitudId +"\");'/><\/td>" +                    
                    "<\/tr>";
                $("#tablaNumeroRadicacion").append(b);
                listaRadicados["codigoRadicacion"+i] = this.codigoRadicacion;
                listaRadicados["appSolicitudId"+i] = this.appSolicitudId;
                i++;
            });
            oTable = $("#tablaNumeroRadicacion").append("<\/tbody>");
            var oTable = $('#tablaNumeroRadicacion').dataTable(
            {
              'bInfo': false,
              'bRetrieve':true,
              'bSort': false,
              'bFilter': false,
              'bLengthChange': false,
              'bPaginate': false
            }); 
            $('#continuar').focus();
        }
        else if(resultadoGenerarNumeroRadicado.e == '1')
        {
          mensajeDialog('Radicar Nueva Solicitud', resultadoGenerarNumeroRadicado.expGenerarNumeroRadicado );
          $('#generaNumeroRadicado').button( "option", "disabled", false );
        }
        Notificador.ocultarMensaje(gritterGeneraRadicacion);
    })
    /*.error(function(response) 
    {
        Notificador.ocultarMensaje(gritterGeneraRadicacion);
        mensajeDialog('Radicar Nueva Solicitud', 'No fue posible generar el(los) n&uacute;mero(s) de radicado, intentar nuevamente y si el error persiste consulte con el administrador. ' + response.responseText); 
        $('#generaNumeroRadicado').button( "option", "disabled", false );
    });*/
    //Modificado a estado .fail-- Kevin Marzola 10/06/2015
    .fail(function(response) 
    {
        Notificador.ocultarMensaje(gritterGeneraRadicacion);
        mensajeDialog('Radicar Nueva Solicitud', 'No fue posible generar el(los) n&uacute;mero(s) de radicado, intentar nuevamente y si el error persiste consulte con el administrador. ' + response.responseText); 
        $('#generaNumeroRadicado').button( "option", "disabled", false );
    });
    

}

function cargarListadoDocumentos(appSolicitudID)
{
    $('#hdnSolicitudId').val(appSolicitudID);
    $("#hdnSolicitudUsuarioId").val("");
    $("#hdnAdminVariableDocumentosOnbase").val('0');
    $("#adjutarDocumentos").hide();
    repintarDocumentosOnbase("div_DocumentosOnbase");
}

function irABandeja()
{          
    $.post("cscMlServlet", { "accion":5, "tiempoEfectivo":0 },
    function (dataIrBandeja)
    {
        if (dataIrBandeja.codigo == 0)
        {
            $(location).attr('href', dataIrBandeja.resultado + "?ppe=" + $('#ppe').val() + "&sid=" + $('#sid').val() + "&idrol=" + $('#idrol').val() + "&idapp=" + $('#idapp').val() + "&credenciales=" + format_url('credenciales'));
        }
        else 
        {
            mensajeDialog('Radicar Nueva Solicitud', dataIrBandeja.descripcion);
        }
        return false;
    })/*.error(function (response)
    {
        mensajeDialog('Radicar Nueva Solicitud', 'No fue posible ir a la bandeja, intentar nuevamente y si el error persiste consulte con el administrador. ' + response.responseText); 
    });*/
        //Modificado a estado .fail-- Kevin Marzola 10/06/2015
        .fail(function (response)
    {
        mensajeDialog('Radicar Nueva Solicitud', 'No fue posible ir a la bandeja, intentar nuevamente y si el error persiste consulte con el administrador. ' + response.responseText); 
    });

}

function consumirAsigna()
{
    var gritterAsigna = Notificador.mostrarMensaje('Procesando', 'Un momento por favor...'); 
    $.post("radicacionfrontservletml", {"accion":3,"textAreaObservacionesFront":$('#textAreaObservacionesFront').val(),"listaRadicados":JSON.stringify(listaRadicados), 
                                        "numSolicitudes":$('#numSolicitudes').val(),"dato1":$("#dato1").val(),"dato4":$("#dato4").val(),"tareaId":$("#tareaId").val()},
    function(resultadoAsigna)
    {
          if(resultadoAsigna.e == '0')
          {
              irABandeja();
          }
          else if(resultadoAsigna.e == '1')
          {
              mensajeDialog('Radicar Nueva Solicitud', resultadoAsigna.expAsigna);
              $('#continuar').button({ disabled: false });
          }
          Notificador.ocultarMensaje(gritterAsigna);
    })
    /*.error(function (response)
    {
        Notificador.ocultarMensaje(gritterAsigna);
        mensajeDialog('Radicar Nueva Solicitud', 'No fue posible asignar la(s) solicitudes, intentar nuevamente y si el error persiste consulte con el administrador. ' + response.responseText);
        $('#continuar').button({ disabled : false });
    });*/
    //Modificado a estado .fail-- Kevin Marzola 10/06/2015
    .fail(function (response)
    {
        Notificador.ocultarMensaje(gritterAsigna);
        mensajeDialog('Radicar Nueva Solicitud', 'No fue posible asignar la(s) solicitudes, intentar nuevamente y si el error persiste consulte con el administrador. ' + response.responseText);
        $('#continuar').button({ disabled : false });
    });
    

}

function validarSoloNumeros(evt) {
var charCode = (evt.which) ? evt.which : evt.keyCode;
if (charCode != 46 && charCode > 31 
  && (charCode < 48 || charCode > 57))
   return false;

return true;
}

function messageAlert(elemento, mensaje) {
   var position = $("#" + elemento).position();
   var tamano = $("#" + elemento).css("width");
   var totalMargenIzq = position.left + parseInt(tamano) - 30;
   $("#" + elemento).parent().append("<div id='alertaForm' class='reqformError parentFormformID formError' style='position:absolute; top: " + position.top + "px; left: " + totalMargenIzq + "px; margin-top: -33px; filter: alpha(opacity=60); opacity: .6'>" + 
   "<div id='single_form_element" + i + "' class='formErrorContent'>" + mensaje + "<\/div>" + 
   "<div id='error" + i + "' class='formErrorArrow' style='float:left;'>" + 
   "<div class='line10'><!-- --><\/div>" + "<div class='line9'><!-- --><\/div>" + 
   "<div class='line8'><!-- --><\/div>" + "<div class='line7'><!-- --><\/div>" + 
   "<div class='line6'><!-- --><\/div>" + "<div class='line5'><!-- --><\/div>" + 
   "<div class='line4'><!-- --><\/div>" + "<div class='line3'><!-- --><\/div>" + 
   "<div class='line2'><!-- --><\/div>" + "<div class='line1'><!-- --><\/div>" + 
   "<\/div>" + 
   "<\/div>");
   var alto = $("#single_form_element" + i).height();
   $("#alertaForm").css("top", position.top - (alto - 10) + "px").fadeOut(6000);
   $("#" + elemento).attr("valid", "errorForm");
}
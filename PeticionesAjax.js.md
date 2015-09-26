PeticionesAjax = {
    Operacion :  {
        consultaOperaciones : function () {
            var gritterId;
            $.ajax( {
                type : "POST", cache : false, dataType : 'json', async : false, url : "radicacionbackservletml", data :  {
                    "accion" : 2, "solicitudPadreId" : queryObj["solicitudPadreId"], "tareaId" : queryObj["tareaId"], "usuario" : queryObj["usuario"]
                },
                beforeSend : function () {
                    gritterId = Notificador.mostrarMensaje('Operaciones de la solicitud', 'Consultando operaciones, un momento por favor ...');
                },
                success : function (data) {
                    if (data.codigo == 0) {
                        Funcion.arrayOperaciones = data;
                    }
                    else {
                        dialog('Radicar Back Office', data.descripcion);
                    }
                },
                complete : function () {
                    Notificador.ocultarMensaje(gritterId);
                }
            });
        },
        crear : function (operacionId, valor, cantidadCheques, cantidadFormularios) {
            var gritterId;
            $.ajax( {
                type : "POST", cache : false, dataType : 'json', async : false, url : "radicacionBackServlet", data :  {
                    "accion" : 7, "solicitudUsuarioId" : solicitudUsuario, "operacionId" : operacionId, "monedaId" : "COP", "valor" : valor, "cantidadFormularios" : cantidadFormularios, 'cantidadCheques' : cantidadCheques, "operacionMixtaId" : $('#fondosOperacion').val(), "usuario" : $('#hdnUsuario').val(), "solicitudPadreId" : $("#solicitudPadreId").val(), "tareaId" : $("#tareaId").val(), "dato2" : $("#dato2").val(), "dato3" : $("#dato3").val(), "dato4" : $("#dato4").val()
                },
                beforeSend : function () {
                    gritterId = Notificador.mostrarMensaje('Operaci&oacute;n solicitud', 'Creando la operaci&oacute;n para la solicitud, un momento por favor ...');
                },
                success : function (data) {
                    if (data.codigo != 0) {
                        dialog('Radicar Back Office', data.descripcion);
                    }
                },
                complete : function () {
                    Notificador.ocultarMensaje(gritterId);
                },
                error : function () {
                    Notificador.ocultarMensaje(gritterId);
                    dialog('Radicar Back Office', 'Se ha presentado un problema creando la operaci&oacute;n para la solicitud');
                }
            });
        },
        eliminar : function (id) {
            var gritterId;
            $.ajax( {
                type : "POST", cache : false, dataType : 'html', async : false, url : "radicacionBackServlet", data :  {
                    "accion" : 8, "operacionSolicitudId" : id, "tareaId" : $("#tareaId").val(), "usuario" : queryObj["usuario"], "solicitudPadreId" : queryObj["solicitudPadreId"]
                },
                beforeSend : function () {
                    gritterId = Notificador.mostrarMensaje('Eliminando operaci&oacute;n', 'Un momento por favor ...');
                },
                success : function (data) {
                    /*
                     * 
                     */
                },
                complete : function () {
                    Notificador.ocultarMensaje(gritterId);
                },
                error : function () {
                    Notificador.ocultarMensaje(gritterId);
                    dialog('Radicar Back Office', 'Se ha presentado un problema eliminando la operación de la solicitud. ' + response.responseText);
                }
            });
        },
        actualizar : function (id,operacionId,valor,cantidadCheques,cantidadFormularios) {
            var gritterId;
            $.ajax( {
                type : "POST",
                cache : false,
                dataType : 'json',
                async : false,
                url : "radicacionBackServlet",
                data :  {
                    "accion" : 12,
                    "id" : id,
                    "solicitudUsuarioId" : solicitudUsuario,
                    "operacionId" : operacionId,
                    "monedaId" : "COP",
                    "valor" : valor,
                    "cantidadFormularios" : cantidadFormularios,
                    'cantidadCheques' : cantidadCheques,
                    "operacionMixtaId" : $('#fondosOperacion').val(),
                    "usuario" : $('#hdnUsuario').val(),
                    "solicitudPadreId" : $("#solicitudPadreId").val(),
                    "tareaId" : $("#tareaId").val()
                },
                beforeSend : function () {
                    gritterId = Notificador.mostrarMensaje('Operaci&oacute;n solicitud', 'Creando la operaci&oacute;n para la solicitud, un momento por favor ...');
                },
                success : function (data) {
                    if (data.codigo != 0) {
                        dialog('Radicar Back Office', data.descripcion);
                    }
                },
                complete : function () {
                    Notificador.ocultarMensaje(gritterId);
                },
                error : function () {
                    Notificador.ocultarMensaje(gritterId);
                    dialog('Radicar Back Office', 'Se ha presentado un problema actualizando la operación para la solicitud. ' + response.responseText);
                }
            });
        }
    }
}
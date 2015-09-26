Funcion = {
    arrayOperaciones : new Array(), 
    Operacion : {
        pintarOperaciones : function ( arrayTemp, idTable ) {
            if ( arrayTemp != null ) {
                idSolicitud = arrayTemp.idSolicitud;
                unidadNegocio = arrayTemp.unidadNegocio;
                padreId = arrayTemp.padreId;

                $( '#crearOperacionSolicitud' ).attr( 'disabled', false );
                Tablas.DataTable.limpiarTabla( idTable );

                $.each( arrayTemp.datos, function () {
                    ArrayHtml = new Array( '<div>' + this.areaTramitadora + '<\/div>',
                                          '<div align="center">' +
                                          '<input type="hidden" id="tipoOperacionBack'+this.id+'" style="display:none" value="'+this.idOperacion+'"><\/input>' +                            
                                          '<input type="text" id="'+this.id+'" style="width:95%; font-weight:bold" value="'+this.operacion+'" disabled><\/input>' +
                                          '<\/div>',
                                          '<div align="center"><input type="text" style="width:95%; font-weight:bold" id="valor'+this.id +'" value="'+this.valor+'" disabled><\/input><\/div>',
                                          '<div align="center"><input type="text" style="width:50px; font-weight:bold" id="cantidadFormularios'+this.id+'" value="'+this.cantidadFormularios+'" class="required inputText" maxlength="3" disabled><\/div>',
                                          '<div align="center"><input type="text" style="width:50px; font-weight:bold" id="cantidadCheques'+this.id+'" value="'+this.cantidadCheques+'" class="required inputText" maxlength="3" disabled/><\/div>',
                                          '<div align="center"><span onclick="Funcion.Operacion.eliminar(\''+this.id+'\');" class="ui-icon ui-icon-trash cursorImage"><\/span><\/div>',
                                          '<div align="center"><span onclick="Funcion.Operacion.actualizar(\''+this.id+'\');" class="ui-icon ui-icon-disk cursorImage"><\/span><\/div>' );
                    Tablas.DataTable.agregarFila( idTable, ArrayHtml );
                    dataDatos.push({ id: this.id, idOperacion: this.idOperacion });
                    //Gui.aplicarPoliticaOperacion($('#tipoOperacionBack' + this.id).val(), this.id);
                });

                aplicarPoliticaEditar();

                if ( arrayTemp.observacionBackXSolicitud != null && arrayTemp.observacionBackXSolicitud != '' ) {
                    $( "#observacionesRadicacionBack").val(arrayTemp.observacionBackXSolicitud );
                }
                if ( arrayTemp.fechaCarta != null && arrayTemp.fechaCarta != '' ) {
                    $( '#fechaCartaSolicitud' ).val( arrayTemp.fechaCarta );
                }
            }
        },
        nuevaOperacion: function ( idTable ) {
            ArrayHtml = new Array( '<div><\/div>',
                                  //'<div align="center"><select id="tipoOperacionBack" class="required selectComboBox" onchange="Funcion.Operacion.seleccionOperacion(\'\');"></select><\/div>',
                                  '<div align="center">' +
                                  '<input type="hidden" id="tipoOperacionBack" style="display:none"><\/input>' +                            
                                  '<input type="text" id="buscarTipoOperacionBack" style="width:95%"><\/input>' +
                                  '<\/div>',
                                  '<div align="center"><input type="text" id="valor" value="" disabled/><\/div>',
                                  '<div align="center"><input type="text" style="width:50px" id="cantidadFormularios" value="" class="required inputText" maxlength="3" disabled><\/div>',
                                  '<div align="center"><input type="text" style="width:50px" id="cantidadCheques" value=""  maxlength="3" disabled/><\/div>',
                                  '<div align="center"><span onclick="Funcion.Operacion.pintarOperaciones(Funcion.arrayOperaciones,\'tablaOperaciones\');" class="ui-icon ui-icon-trash cursorImage"><\/span><\/div>',
                                  '<div align="center"><span onclick="Funcion.Operacion.crear();" class="ui-icon ui-icon-disk cursorImage"><\/span><\/div>' );
            Tablas.DataTable.agregarFila( idTable, ArrayHtml );
        },
        seleccionOperacion: function( val ) {
            $( '#cantidadCheques' + val ).val( 0 );
            $( '#cantidadFormularios' + val ).val( 0 );
            $( '#valor' + val ).val( "" );
            $( '#areaT' + val ).html( "" );        
            Gui.aplicarPoliticaOperacion( $( '#tipoOperacionBack' + val ).val(), val );
        },
        crear: function() {
            var operacionId = $( '#tipoOperacionBack' ).val();
            var valor = $( '#valor' ).val();
            var cantidadCheques = $( '#cantidadCheques' ).val();
            var cantidadFormularios = $( '#cantidadFormularios' ).val();   
            PeticionesAjax.Operacion.crear( operacionId,valor,cantidadCheques,cantidadFormularios );
            PeticionesAjax.Operacion.consultaOperaciones();
            Funcion.Operacion.pintarOperaciones( Funcion.arrayOperaciones, 'tablaOperaciones' );
        },
        eliminar: function( id ) {
            PeticionesAjax.Operacion.eliminar( id );
            PeticionesAjax.Operacion.consultaOperaciones();
            Funcion.Operacion.pintarOperaciones( Funcion.arrayOperaciones, 'tablaOperaciones' );
        },
        actualizar: function( id ){
            var operacionId = $( '#tipoOperacionBack'+id ).val();
            var valor = $( '#valor'+id ).val();
            var cantidadCheques = $( '#cantidadCheques'+id ).val();
            var cantidadFormularios = $( '#cantidadFormularios'+id ).val();   
            PeticionesAjax.Operacion.actualizar( id,operacionId,valor,cantidadCheques,cantidadFormularios );
            PeticionesAjax.Operacion.consultaOperaciones();
            Funcion.Operacion.pintarOperaciones( Funcion.arrayOperaciones, 'tablaOperaciones' );
        }
    }
}
CODIGO

tmp_tiempos_anual:
LOAD
	Distinct
    Mes_Año
FROM [lib://Transformado/Tablero_Tesoreria\Nivel_2\fc_Facturado_Mensual_N2.qvd](qvd);


Let vReg = NoOfRows('tmp_tiempos_anual');
    
    for i=0 to $(vReg)-1
    
    let vTiempo_actual = Num(Peek('Mes_Año',i,'tmp_tiempos_anual')); 
    let vTiempo_anterior = Num(AddMonths($(vTiempo_actual),-11));

    tmp_Facturacion_Anual:
    LOAD
        key_Unidad_Negocio_Empresa,
        Codigo_Cliente,
        MonthName($(vTiempo_actual)) as Mes_Año,
        Sum(Facturado_Mensual) as Facturado_Anual
    FROM [lib://Transformado/Tablero_Tesoreria\Nivel_2\fc_Facturado_Mensual_N2.qvd](qvd)
    Where Mes_Año >= $(vTiempo_anterior)
      and [Mes_Año] <= $(vTiempo_actual)
    Group By key_Unidad_Negocio_Empresa,
        	 Codigo_Cliente;
    
Next

Drop Table tmp_tiempos_anual;

	NoConcatenate
	Facturado_Anual:
	LOAD
        AutoNumberHash256(key_Unidad_Negocio_Empresa,Codigo_Cliente,Mes_Año) as key_Empresa_Cliente_Tiempo,
        key_Unidad_Negocio_Empresa,
        Codigo_Cliente,
       	Mes_Año,
        Facturado_Anual
	Resident tmp_Facturacion_Anual;

Drop Table tmp_Facturacion_Anual;


Store Facturado_Anual into [lib://Transformado/Tablero_Tesoreria\Nivel_2\fc_Facturado_Anual_N2.qvd](qvd);
Drop Table Facturado_Anual;

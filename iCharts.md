# php - iGoogle/iCharts
Esta clase puede incrustar gráficos en una página web con Google Charts API. Puede generar 
HTML y JavaScript para realizar llamadas a la API de Google Charts para mostrar varios tipos de 
gráficos estadísticos. Actualmente soporta la incrustación de gráficos de tipo pastel, columna, 
área, línea, barras, burbujas, marcadores geográficos y caída libre entre otros.

Los ejemplos de utilización estan contenidos en el directorio iGoogle/demostraciones/icharts

***
**Ejemplo #1**: Este ejemplo genera una demostración simple de la utilizacion del iCharts, creando 3 tipos de graficos a partir de un arreglo sencillo de datos.
```php
<?php
require_once("../../iCharts.class.php");
$datos= array(
    array('Navegador' => 'IE','%' => '8.0',),
    array('Navegador' => 'Chrome','%' => '62.5',),
    array('Navegador' => 'Firefox','%' => '22.9',),
    array('Navegador' => 'Opera','%' => '3.9',),
    array('Navegador' => 'Other','%' => '1.5',
    ),
);

$title="Browser Statistics, February 2015";
$parametros=array('title'=>$title,'height'=>600,'width'=>800);
$ic=new iCharts();
echo($ic->pie($datos,$parametros));
echo($ic->bar($datos,$parametros));
echo($ic->gauge($datos,array('title' =>$title,'height'=>200,'width'=>1000)));
?>
```

***
**Ejemplo #2**: Columnas múltiples, el primer elemento de la matriz determina los periodos o agrupaciones. Este ejemplo tambien ilustra la utilizacion directa de la clase sin ningun instanciamiento mediante variables.
```php
<?php
require_once("../../iCharts.class.php");
$diciembre = array(
    'fecha' => 'Diciembre 2014', 
    'IE'=> '8.0',
    'Chrome'=> '61.6',
    'Firefox'=> '23.6', 
    'Opera'=> '1.6', 
    'Safari'=> '3.7'
 );

$enero = array(
    'fecha' => 'Enero 2015', 
    'IE'=> '8.0',
    'Chrome'=> '61.9',
    'Firefox'=> '23.4', 
    'Opera'=> '3.9', 
    'Safari'=> '1.5'
 );
$febrero = array(
    'fecha' => 'Febrero 2015', 
    'IE'=> '7.8',
    'Chrome'=>'62.5',
    'Firefox'=> '22.9', 
    'Opera'=> '3.9', 
    'Other'=> '1.5'
 );
$titulo="Comparativa Meses";
$periodos = array($diciembre,$enero, $febrero);
$parametros = array('title' =>$titulo, 'height' => 600, 'width' => 900);
echo(iCharts::line($periodos, $parametros));
echo(iCharts::column($periodos, $parametros));
echo(iCharts::bar($periodos, $parametros));
echo(iCharts::area($periodos, $parametros));
echo(iCharts::bubble($periodos, $parametros));
?>
```
***
**Ejemplo #3**: Línea de la columna + tabla combinada, perfecto para comparar 2 datos diferentes en la misma escala.
```php
<?php
require_once("../../iCharts.class.php");
$os_example = array(
    array(
        'date' => '2011-10',
        'WinXP' => '37.91',
        'IE9' => '9.58',
    ),
    array(
        'date' => '2011-11',
        'WinXP' => '36.44',
        'IE9' => '10.13',
    ),
    array(
        'date' => '2011-12',
        'WinXP' => '34.78',
        'IE9' => '10.74',
    ),
    array(
        'date' => '2012-01',
        'WinXP' => '34.04',
        'IE9' => '11.44',
    ),
    array(
        'date' => '2012-02',
        'WinXP' => '34.04',
        'IE9' => '12.08',
    ),
    array(
        'date' => '2012-03',
        'WinXP' => '33.49',
        'IE9' => '14.53',
    ),
);
$titulo='WinXP VS IE9';
$series='{0:{targetAxisIndex:1,type:"line",visibleInLegend:true}}';
$parametros=array('title'=>$titulo,'height'=>600,'width'=>600,'series'=>$series)
echo(iCharts::area($os_example,$parametros));
?>
```

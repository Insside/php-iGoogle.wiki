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





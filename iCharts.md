# php - iGoogle/iCharts
Esta clase puede incrustar gráficos en una página web con Google Charts API. Puede generar 
HTML y JavaScript para realizar llamadas a la API de Google Charts para mostrar varios tipos de 
gráficos estadísticos. Actualmente soporta la incrustación de gráficos de tipo pastel, columna, 
área, línea, barras, burbujas, marcadores geográficos y caída libre entre otros.

```php
$navegadores = array(
    array('Navegador' => 'IE','%' => '34.81',),
    array('Navegador' => 'Chrome','%' => '30.81',),
    array('Navegador' => 'Firefox','%' => '24.98',),
    array('Navegador' => 'Opera','%' => '1.78',),
    array('Navegador' => 'Other','%' => '6.72',
    ),
);

$ic=new iCharts();
echo($ic->pie($navegadores, array('title' => 'Navegadores', 'height' => 600, 'width' => 800)));
echo($ic->bar($navegadores, array('title' => 'Navegadores', 'height' => 600, 'width' => 800)));
echo($ic->gauge($navegadores, array('title' => 'Navegadores', 'height' => 200, 'width' => 1000)));

# Datos Claros: inteligencia de datos para negocios pequeños

Hackathon AWS · Equipo R882 · Vertical: Inteligencia de Datos

## Problema
Los negocios pequeños pierden ventas porque no saben qué productos se venden más, qué se les está acabando ni qué temporada viene fuerte. Llevan todo en libretas o archivos sueltos, y cuando quieren revisar, ya es tarde.

## Solución
Datos Claros reúne los datos de ventas, productos e inventario en un solo lugar, los limpia y los convierte en tableros claros con indicadores de ventas por día, productos más vendidos, productos por acabarse y temporadas fuertes, para surtir a tiempo y decidir con datos, sin conocimientos técnicos.

## Arquitectura propuesta en AWS
- Amazon S3: almacenamiento de archivos de ventas e inventario.
- Base de datos administrada: registros de productos, ventas y tiendas, separados por tienda.
- AWS Lambda: procesamiento y limpieza de datos, cálculo de indicadores.
- API: consulta de indicadores desde una página web sencilla.
- Tableros: ventas por día, productos más vendidos, faltantes y temporadas.

## Indicadores
- Ventas por día y por temporada.
- Productos más vendidos.
- Productos por acabarse.
- Recomendación de surtido antes de temporadas fuertes.

## Equipo
Equipo R882. Entrega registrada por Carlos René Paredes Luna.

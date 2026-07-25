1. ¿Qué hace exactamente el bloque let...in en lenguaje M? ¿Por qué cada paso puede referenciar al anterior?
Qué hace: El bloque let...in define una serie de variables secuenciales donde se procesan y transforman los datos paso a paso. Todo lo declarado dentro de let construye el flujo de trabajo y la instrucción ubicada después de in determina qué resultado final se devuelve (el nombre de la última variable del proceso).

Por qué cada paso puede referenciar al anterior: Power Query evalúa el script creando un grafo acíclico dirigido de dependencias. Cada variable creada almacena una tabla o un valor derivado del paso nombrado inmediatamente antes (o cualquier paso previo), permitiendo construir un flujo de transformaciones encadenadas sin necesidad de reescribir la fuente constantemente.

2. ¿Por qué M es Case Sensitive y qué consecuencia práctica tiene? Dá un ejemplo de un error que esto puede causar.
Por qué es Case Sensitive: El lenguaje M distingue estrictamente entre mayúsculas y minúsculas por diseño sintáctico, lo que significa que reconoce como entidades completamente diferentes a palabras que varíen solo en el uso de mayúsculas (por ejemplo, Text.Trim es válido pero text.trim no existe).

Consecuencia práctica: Si escribís mal una sola letra o usas minúsculas donde corresponde mayúscula, Power Query arrojará un error de sintaxis indicando que no reconoce el identificador o la función.

Ejemplo de error: Escribir table.transformcolumns(...) en lugar de Table.TransformColumns(...). Power Query devolverá un error indicando que la función table.transformcolumns no está definida o no se reconoce.

3. ¿Cuál es la diferencia entre usar Text.Trim y Text.Clean en M?
Text.Trim: Está diseñado específicamente para eliminar espacios en blanco (tanto al inicio como al final de una cadena de texto).

Text.Clean: Está diseñado para remover caracteres no imprimibles de una cadena de texto (como saltos de línea #(lf), tabulaciones o retornos de carro #(cr) que suelen venir de sistemas legacy o archivos de texto mal exportados).

4. ¿Por qué filtraste los registros "PRUEBA" después de estandarizar la categoría y no antes?
Porque en los datos originales el texto de las categorías venía con inconsistencias de mayúsculas y minúsculas (por ejemplo, "PRUEBA" en mayúsculas, pero también podría haber venido como "Prueba" o "prueba").

Al estandarizar primero la categoría a Title Case (usando Text.Proper), garantizamos que todas las variantes tipográficas de la palabra se conviertan a un formato uniforme ("Prueba"). Si hubiéramos intentado filtrar antes de estandarizar, un registro escrito en minúsculas ("prueba") o con otras variaciones habría pasado desapercibido por el filtro exacto que buscaba "Prueba".

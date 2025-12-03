# 10 Preguntas de Nosql

# 1. ¿Qué es una base de datos NoSQL y en qué se diferencia de SQL? (2 diferencias clave)

Una base de datos NoSQL es un tipo de sistema que no sigue el modelo relacional ni requiere esquemas rígidos.
Se usa para datos flexibles, grandes volúmenes y alta velocidad.

Diferencias clave:

   -Esquema: SQL usa tablas con columnas fijas; NoSQL permite documentos flexibles sin estructura estricta.

   -Escalabilidad: SQL escala principalmente vertical; NoSQL escala horizontalmente (ideal para grandes cargas distribuidas).


# 2. Rol de MongoDB dentro del ecosistema NoSQL

MongoDB es una base de datos NoSQL orientada a documentos.
Guarda la información como documentos BSON, muy similares a JSON.

Es ideal porque:

-Permite estructuras anidadas sin esfuerzo.

-Maneja datos semiestructurados de forma natural.

-Su modelo se adapta fácilmente a cambios.

# 3. ¿Qué es una base de datos, colección y documento en MongoDB? (con ejemplo)

Base de datos: contenedor general (similar a una carpeta).

Colección: conjunto de documentos (como una tabla, pero sin esquema fijo).

Documento: unidad mínima de datos, en formato JSON/BSON.
ejemplo:
{
  "nombre": "Felipe",
  "edad": 21,
  "materias": ["BD", "Algoritmos"],
  "contacto": { "email": "felipe@example.com" }
}

# 4. Ventajas del esquema flexible de MongoDB (y un riesgo)

Ventajas:

-Permite adaptar la estructura sin migraciones complicadas.

-Facilita agregar nuevos campos sin romper el sistema.

Riesgo:

-Si no se controla, puede haber inconsistencias entre documentos (cada uno con estructura distinta).

# 5. ¿Qué es Redis y por qué es un “data structure server”?

Redis es una base en memoria que permite trabajar no solo con claves-valor, sino con estructuras de datos avanzadas.

Soporta:

-Strings

-Hashes

-Lists

-Sets

-Sorted sets

Por eso no es solo un “almacén”, sino un servidor especializado en estructuras rápidas.

# 6. Elegir dos tipos de datos y describir cómo se usan (comandos) + caso de uso
a) Lists

Las Listas en Redis son secuencias ordenadas donde puedes insertar y sacar elementos por la izquierda o derecha.

Comandos:

-LPUSH lista "valor" → inserta por la izquierda

-RPUSH lista "valor" → inserta por la derecha

-LPOP lista → saca el primero

-LRANGE lista 0 -1 → ver toda la lista

Caso de uso:
Cola de turnos o cola de tareas donde el primero en entrar es el primero en salir.

b) Sorted Sets

Son conjuntos ordenados por un puntaje. Perfectos para rankings.

Comandos:

-ZADD ranking 100 "Juan" → agrega un usuario con score

-ZINCRBY ranking 10 "Juan" → aumenta su score

-ZRANGE ranking 0 -1 WITHSCORES → lista ordenada de menor a mayor

-ZREVRANGE ranking 0 -1 WITHSCORES → lista de mayor a menor (ranking global)

Caso de uso:
Ranking de jugadores, puntuaciones, popularidad, leaderboard en juegos.

# 7. Laboratorio de turnos – ¿qué va en MongoDB y qué en Redis?

En MongoDB se guarda:

-Los datos “fijos”: turnos creados, nombre del cliente, fecha, estado.

En Redis se maneja/acelera:

-La cola de atención (orden de llegada).

-Contadores rápidos.

Lógica:
Mongo guarda lo permanente; Redis maneja lo rápido y temporal.

# 8. Laboratorio de tamagochi – qué va en Mongo y qué en Redis

En MongoDB:

-Información estable: nombre, nivel, historial, atributos principales.

En Redis:

-Estados que cambian a cada rato: hambre, energía, timers, contadores.

Razón:
Redis maneja estados dinámicos que requieren velocidad.

# 9. Diseño propio – criterio para decidir qué va en cada motor

Criterio:

-Lo persistente, estructurado y necesario a largo plazo → MongoDB.

-Lo rápido, temporal, contadores, caché o rankings → Redis.

Ejemplos:

MongoDB: productos, usuarios, órdenes.

Redis: carrito temporal de compra, sesiones, ranking de productos.

#  10. Reflexión final – ¿Cuándo usar MongoDB y cuándo Redis?

MongoDB para:

-Información estable, estructurada y que debe persistir.
Ej: documentos del tamagochi, turnos, usuarios, productos.

Redis como apoyo para:

-Caché, sesiones, colas, rankings, contadores, TTL.
Ej: cola de turnos, estado rápido del tamagochi, carrito de compras.

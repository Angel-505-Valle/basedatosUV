ALTER TABLE ciudad
ADD poblacion_estimada INT NULL
CHECK (poblacion_estimada >= 0);
![alt text](image.png)

**-PREGUNTA 1**
SELECT nombre
FROM pais
WHERE nombre LIKE 'C%'

UNION

SELECT nombre
FROM departamento
WHERE nombre LIKE 'C%';
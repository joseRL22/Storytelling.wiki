Visualización y storytelling

Jose Eduardo Rivera Laiton

Dashboard 2: visualización y documentación para narrar a un equipo de trabajo


Presentar un dashboard básico:

[TABLERO](https://datastudio.google.com/reporting/ece6790f-6c5f-43b1-9f15-b08854e8a946)

Documentar el modelo:

Variables en base de datos original:

![png](https://github.com/joseRL22/Storytelling/blob/main/1.JPG)

Variables luego de modeladas:

![png](https://github.com/joseRL22/Storytelling/blob/main/2.JPG)

Actualización de datos:

Para la actualización del tablero se debe inicialmente tener en cuenta que depende no solo de la base de datos de salarios, sino que se necesitan de las siguientes 3 tablas:

paises:

![png](https://github.com/joseRL22/Storytelling/blob/main/3.JPG)

ciudades:

![png](https://github.com/joseRL22/Storytelling/blob/main/4.JPG)

andes_TRM:

![png](https://github.com/joseRL22/Storytelling/blob/main/5.JPG)


Con este sistema lo que se busco fue darle orden y facilidad de entendimiento al proceso de cambios y ajustes que se puedan presentar a futuro con el ingreso de nuevos datos, sacrificando velocidad en la actualización.

Después de tener completas todas las tables se procede con la ayuda de MySQL a organizar los datos para posteriormente cargarlos en la herramienta de visualización:

ETL correspondiente:

DROP TABLE IF EXISTS salariosV0;

CREATE TABLE salariosV0
SELECT
*
FROM
salary
WHERE moneda<>"Other";

DROP TABLE IF EXISTS salariosVF;

CREATE TABLE salariosVF
SELECT
salariosV0.fechaDatos,
salariosV0.rangoEdad,
salariosV0.Industria,
salariosV0.tituloTrabajo,
salariosV0.contextoAdicionaltrabajo,
(salariosV0.salarioAnual*andes_TRM.TRM) AS salario_anual,
(salariosV0.otraCompensacion*andes_TRM.TRM) AS compensaciones,
salariosV0.moneda,
salariosV0.otraMoneda,
andes_TRM.TRM,
salariosV0.contextoAdicional,
paises.pais,
ciudades.ciudad,
salariosV0.rangoExperienciaProfesional,
salariosV0.rangoExperienciaCargo,
salariosV0.nivelEstudio,
salariosV0.genero,
salariosV0.raza
FROM
salariosV0
LEFT JOIN paises ON salariosV0.pais=paises.paisSucio
LEFT JOIN ciudades ON salariosV0.ciudad=ciudades.ciudadSucia
LEFT JOIN andes_TRM ON salariosV0.moneda=andes_TRM.moneda;

DELETE FROM salariosVF
WHERE salariosVF.pais="Error";


Finalmente se procede a sincronizar los datos con Google Data Studio y listo nuestro tablero queda actualizado.

Nota: En Google Data Studio se creo el campo que suma el salario con las compensaciones.




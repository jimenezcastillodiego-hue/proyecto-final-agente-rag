# Guía del equipo comercial: prospección de empresas por puesto

## 1. Para qué sirve la herramienta
La herramienta de prospección busca empresas que tienen actualmente a alguien trabajando en un puesto concreto (por ejemplo, jefe de obra) dentro de una provincia. Los datos salen de una base de datos de perfiles profesionales (Lemlist) y se guardan en la hoja de Google Sheets "Empresas prospección". El objetivo es que el equipo comercial tenga una lista de empresas a las que llamar.

La herramienta no da teléfonos ni correos. Solo da el nombre de la empresa, su web, el puesto encontrado, la ubicación, el tipo y tamaño de empresa y cuánto tiempo lleva la persona en el puesto.

## 2. Qué significa cada columna de la hoja
- clave_empresa: identificador único de la empresa. Normalmente es su dominio web (por ejemplo, cyros.es).
- empresa: nombre de la empresa tal como aparece en la base de datos.
- dominio: web de la empresa. Sirve para buscar la centralita en Google.
- puesto y puesto_normalizado: el puesto tal como lo escribió la persona y su versión estandarizada.
- ubicacion: dónde trabaja la persona encontrada. No tiene por qué coincidir con la sede de la empresa.
- tipo_empresa y tamano_empresa: tipo (por ejemplo, Privately Held o Self-Owned) y tramo de empleados (por ejemplo, 11-50).
- en_el_puesto_desde y antiguedad_en_puesto: fecha de inicio en el puesto y tramo de antigüedad (menos de 6 meses, 6 meses a 1 año, 1 a 3 años, 3 a 5 años, más de 5 años).
- clasificacion: sociedad, autonomo, sector_publico o dudosa.
- estado: nueva, actualizada o revisar.
- motivo, fecha_alta, fecha_actualizacion y fuente: explicación de la decisión, fechas de registro y origen del dato.

## 3. Qué hacer según el estado
- nueva: la empresa se ha añadido por primera vez. Se puede llamar.
- actualizada: la empresa ya estaba en la hoja y se han refrescado sus datos. Comprueba si ya la llamó otro compañero antes de llamar.
- revisar: los datos no bastaban para clasificarla. No la llames hasta que el responsable de prospección la revise y cambie el estado.
- Las empresas clasificadas como autónomo o sector público no se guardan en la hoja. No se prospectan.

## 3 bis. Criterios para clasificar una empresa
- sociedad: empresa privada con forma de sociedad en el nombre (S.L., S.A., SLU, S.Coop. y similares) o con más de 10 empleados. Incluye los tipos Privately Held, Public Company y Partnership, y también Self-Owned cuando el tramo es de 11 o más empleados.
- autonomo: tipos Self Employed o Sole Proprietorship, o Self-Owned de 1-10 empleados sin forma de sociedad en el nombre.
- sector_publico: tipos Government Agency, Educational Institution o Nonprofit, y organismos como ayuntamientos, universidades o consejerías.
- dudosa: cuando faltan datos (por ejemplo, sin tipo ni tamaño) o los datos se contradicen.
- Solo se prospectan las sociedades. Las dudosas se guardan con estado revisar. Autónomos y sector público se descartan y no se guardan.
- Si la empresa ya está en la hoja, se actualiza y se conserva su fecha de alta original.

## 4. Cómo contactar con una empresa
1. Busca la web de la empresa (columna dominio) y localiza el teléfono de la centralita. Si no aparece, búscalo en Google con el nombre de la empresa y la ciudad.
2. Llama en horario laboral, de lunes a viernes, preferiblemente de 9:00 a 13:30.
3. Pregunta por el departamento técnico o de obra, o por la persona responsable del área. No pidas por el nombre de una persona concreta obtenida de la base de datos.
4. Si la empresa muestra interés, pide un correo de contacto por teléfono. Ese correo es el que se usará para enviar información.
5. Si la empresa dice que no quiere recibir llamadas, anótalo y no vuelvas a llamar.

## 5. Normas de uso de los datos
- No envíes correos comerciales a empresas que no los hayan pedido. El primer contacto es siempre por teléfono.
- No guardes ni compartas datos personales de los empleados (nombres, perfiles, correos personales). La hoja solo contiene datos de empresa.
- No descargues la hoja ni la envíes fuera del equipo comercial.
- Cualquier duda sobre protección de datos se consulta con el responsable de protección de datos antes de actuar.

## 6. Límites de los datos
- La base de datos puede no tener a todas las empresas. Que una empresa no aparezca no significa que no tenga a nadie en ese puesto.
- La antigüedad es en el puesto actual, no en la empresa.
- Los datos pueden tener meses de antigüedad. Si al llamar la información no coincide, avisa al responsable de prospección.
- El plan de prueba solo devuelve un resultado por búsqueda.

## 7. Cómo pedir una nueva búsqueda
Las búsquedas nuevas (otro puesto u otra provincia) las lanza el responsable de prospección desde n8n. Para pedir una, envíale el puesto o puestos, la provincia y para qué campaña es. Las búsquedas se lanzan como máximo una vez por semana por puesto y provincia.

## 8. Puestos y sinónimos habituales
- Jefe de obra: Jefe de Obra, Director de obra, Site Manager, Construction Manager, Construction Site Manager.
- Encargado de obra: Encargado, Capataz, Foreman.
- Jefe de producción: Production Manager, Responsable de producción.

## 9. Contacto del responsable de prospección
Para casos que el asistente no pueda resolver, reclamaciones de una empresa, cambios de estado o peticiones de búsqueda, escribe al responsable de prospección por el canal interno del equipo comercial.

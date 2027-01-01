# Cambios de plan: Desarrollo Web en Entorno Servidor (0613)

Aquí se anota cada reordenación o decisión que cambia el plan, con su motivo. El plan vigente está en `planificacion.md` y el estado de cada sesión, en `seguimiento.csv`. Las entradas van de la más reciente a la más antigua.

## 2027-01-01

### Plan del resto del curso, del 11 de enero al 11 de marzo
- **Qué cambia:** 33 sesiones (66 h): UD04 (16 h desde enero), UD05 (26 h, en dos partes), UD06 (10 h), UD07 (2 h), UD08 (4 h) y 8 h de repaso. Mucho API REST con Postman y Swagger; PostgreSQL en Supabase, en clase y en las pruebas; MongoDB en dos sesiones. Tres prácticas evaluables (22 ene, 19 feb y 4 mar), Prueba 1 el 8 feb y Prueba 2 en la semana de exámenes.
- **Motivo:** quedan unas 199 h de programación para 66 h de clase. Se prioriza API REST y se cubren los nueve RA de Alexia, que prevalecen sobre la programación. Supabase no está bloqueado en el aula (comprobado con un alumno antes de Navidad).

### Talleres en lugar de guía cuando no hay concepto nuevo
- **Qué cambia:** el 4 feb y el 8 mar los alumnos trabajan solos sobre un enunciado, con puntos de control en Postman; no puntúan.
- **Motivo:** sin concepto nuevo, la guía quita tiempo de práctica.

### La sesión del 11 de enero cierra la UD04 parte 1
- **Qué cambia:** es la S07 de `UD04_Spring_Boot_Parte1`; la parte 2 va de S08 a S14.
- **Motivo:** retoma lo pendiente de antes de Navidad (Thymeleaf y formulario con `@PostMapping`), y la parte 2 empieza con REST. La parte 2 ya no incluye el cliente web de las bicicletas ni una prueba propia de la unidad.

### Pendiente de corregir en la programación didáctica
- **Qué cambia:** `@Service`, `@Repository` y `@Autowired` figuran en UD03 y se vieron en UD04; se quitan UD09 (Express) y UD10 (Express con MongoDB); UD07 y UD08 (MongoDB) se reducen; la base de datos relacional es PostgreSQL en Supabase; las «Actividades individuales» pasan a ser Prácticas evaluables 1, 2 y 3, con otros contenidos; no hay recuperación tras cada evaluación, sino en la ordinaria.
- **Motivo:** que la programación refleje lo que se imparte. Los pesos por RA siguen pendientes de revisar.

## 2026-12-21

### UD04: S05 y S06 reajustadas; el formulario pasa a enero
- **Qué cambia:** S05 (vie 18 dic) fue `@Controller` con Thymeleaf, explicada por el profesor y sin actividad. La actividad, con las salas de ensayo, se hizo en S06 (lun 21 dic). El formulario con `@PostMapping` y los controladores REST quedan para enero.
- **Motivo:** poca asistencia el 18 de diciembre.

## 2026-12-04

### UD04: S03 y S04 se dedican a repasar; el controlador pasa a enero
- **Qué cambia:** S03 (jue 3 dic) se usó para volver a explicar `@Autowired`. S04 (vie 4 dic) es un repaso de servicio y repositorio con una tienda de bicis, sin concepto nuevo. `@Controller` con Thymeleaf y el formulario con `@PostMapping` pasan a enero, al principio de la parte 2, antes de REST.
- **Motivo:** en S02 no quedaron claros `@Autowired` ni la separación entre servicio (decide las reglas) y repositorio (guarda y busca). Se prefiere asentar antes que acelerar (criterio 2 de `planificacion.md`), y la semana del 7 de diciembre tiene festivos y repaso de UD03, y la del 14 el examen.
- **Material de S02 (en Drive):** guía de 5 puntos de control (starters, puerto, repositorio y servicio con repositorio), actividad de las salas de ensayo, solución con 6 proyectos (el último, con reto) y guion del profesor.
- **Material de S04 (en Drive):** guía de repaso de 6 pasos con zip de 2 puntos de control y guion del profesor (solo para él), con el reparto de las 2 h.
- **Herramientas:** `render.py` y `zip.py` cortan a los 20 s los programas con servidor web; `zip.py` admite la clave `starters` y reconoce `@Repository`; el `LEEME` avisa de repetir `render.py` antes de `zip.py` si cambian las fuentes.

## 2026-11-29

### UD04: 8 horas antes de Navidad con pádel y Thymeleaf; REST en enero
- **Qué cambia:** UD04 (27 h en la programación) se parte en dos partes. La parte 1 (30 nov a 4 dic, 8 h) usa un club de pádel como hilo: Spring Boot y `application.properties`, `@Service`, Maven, starters, `@Repository` y `@Autowired`, `@Controller` con Thymeleaf y reservar con `@PostMapping`. La parte 2 (19 h, después de Navidad) trae los controladores REST, el JSON, el cliente de S10 y la prueba final. En cada sesión los alumnos repiten lo mostrado con las salas de ensayo. En Drive habrá dos carpetas, `UD04_Spring_Boot_Parte1` y `UD04_Spring_Boot_Parte2`.
- **Motivo:** solo caben 8 horas antes de Navidad (la semana del 7 se repasa UD03 y la del 14 es el examen). Con `@Controller` y Thymeleaf se cierra una aplicación completa que consulta y reserva, sin JavaScript, y REST llega después como evolución sobre el mismo servicio. Se descartó seguir con las bicicletas para variar de contexto.
- **Eje de S01:** explicar bien por qué Spring Boot ayuda, sin dar nada por sabido y sin rehacer código: se compara con lo ya escrito en UD03 (`new` a mano, contenedor, `pom.xml` con versiones, `@PropertySource`, servidor a mano) y se dice qué hace Boot por nosotros.
- **Tres miniejemplos en S01:** se crea el mismo proyecto mínimo con el generador de IntelliJ, con start.spring.io (abierto después en IntelliJ) y con VS Code. El proyecto del pádel sigue en IntelliJ.
- **Material de S01 (en Drive):** guía de 7 pasos con zip de 4 puntos de control, actividad de las salas de ensayo (con reto), solución con zip y guion del profesor (solo para él, con reparto de las 2 h, recortes y tabla de fallos). Spring Boot es la 4.2.0, la que ofrece el generador de IntelliJ. `@Autowired` pasa a S02, cuando el servicio necesita al repositorio; en S01 el servicio tiene un único constructor y no hace falta.
- **Herramientas:** `zip.py` admite la clave `boot` (proyecto con el padre de Spring Boot y el starter) y no falla si un proyecto no tiene recursos.
- **Nota:** Thymeleaf no figura en la programación, que habla de controladores REST; se cubre en la parte 2.

### S11 es un día de repaso individual y resolución de dudas, no el simulacro
- **Qué cambia:** S11 (vie 27 nov) se dedica a que cada alumno repase por su cuenta y a que el profesor resuelva dudas. No hay contenido nuevo ni simulacro de examen.
- **Motivo:** tras S09 y S10 conviene dar tiempo a asentar lo visto antes del examen de UD03 (semana del 14 de diciembre).

## 2026-11-25

### S09 no se terminó en clase; S10 pasa a ser terminar S09 y el cliente en el navegador
- **Qué cambia:** S09 se imparte, pero los alumnos no terminan la actividad de las bicicletas (unos casi acaban y otros van cerca). S10 se reparte así: 40 minutos para terminarla, 10 de puesta en común y 50 en los que el profesor construye el cliente web (HTML, CSS y JavaScript) sobre el proyecto de las bicicletas. S11 sigue siendo el simulacro de examen.
- **Motivo:** la actividad integradora lleva más de lo previsto y es mejor que la terminen antes de seguir.
- **Material:** `UD03_S10_01` (guía de 6 pasos y zip con 5 puntos de control) y `UD03_S10_02` (guion del profesor, solo para él), en Drive. El guion reparte los 50 minutos e incluye qué recortar y una tabla de fallos con los mensajes reales. El servidor es el `HttpServer` que trae Java, como bean de Spring; no hay persistencia.
- **Herramientas:** `zip.py` coloca los `.html`, `.css` y `.js` de una web en `static/` dentro del proyecto.
- **Dónde va el material:** los materiales de cada sesión se guardan en Drive, no en el repositorio.

## 2026-11-24

### S08 impartida resultó larga; S09 se pule con puntos de control
- **Qué cambia:** la guía de S08 se regenera siguiendo las reglas de redacción (cada elemento de Java o Spring se explica al aparecer, «De momento, así queda…», clase completa y «En este paso cambian:» en cada paso). El enunciado de S09 fija cómo se elige la bicicleta, aclara quién recibe el `Alquiler` y marca tres puntos de control con su salida. La solución de S09 se reordena en esos tres puntos de control, que se ejecutan.
- **Motivo:** la clase de S08 fue demasiado larga y el profesor se perdió; faltaban explicaciones de Java (`Collections.shuffle`, bucles, interfaz) y la salida de S09 dependía de cómo se eligiera la bicicleta.
- **Herramientas:** `render.py` comprueba la estructura de los pasos de una guía (opción `--sin-comprobar` para saltarla).

## 2026-11-22

### Contextos de S08 y S09: el torneo y las bicicletas
- **Qué cambia:** la guía de S08 usa **el torneo** y la actividad integradora de S09 usa **las bicicletas**, en lugar de la tienda y de las matrículas propuestas antes. La semilla del generador vale 42 para pruebas y se deja en blanco para uso real. S09 no lleva actividad de reserva.
- **Motivo:** la tienda repetía el contexto de sesiones anteriores. En S09 el alumno tarda unos 75 a 100 minutos en las bicicletas, y los proyectos con error del zip sirven para «encuentra el fallo» en pantalla si sobra tiempo.
- **Material:** `UD03_S08_01` (guía y zip) y `UD03_S09_01` y `UD03_S09_02` (enunciado, solución y zip), en Drive.

### S08 y S09 pasan a ser repaso integrador; `@Autowired`, `@Service` y `@Repository` se ven en UD04
- **Qué cambia:** S08 es una guía que explica el profesor, sin concepto nuevo, y repasa de forma explícita S01 a S07 con una tienda completa. S09 es la actividad integradora, con «encuentra el fallo» de reserva. `@Autowired`, `@Service` y `@Repository` se dejan para la primera sesión de UD04. UD03 se alarga dos sesiones: S10 (jue 26 nov) es el cliente en el navegador y S11 (vie 27 nov) un simulacro de examen. UD04 empieza el lunes 30 nov, con cuatro sesiones antes del 4 dic.
- **Motivo:** en la práctica esas anotaciones se usan dentro de una aplicación Spring Boot, y allí se entienden con controlador, servicio y repositorio delante. UD03 queda como contenedor y beans, y el examen solo evalúa lo practicado.
- **Pendiente:** la programación didáctica lista esas tres anotaciones en los contenidos de UD03; hay que corregirla.

## 2026-11-15

### La actividad de S04 pasa a ser el duelo, con los bots de reserva
- **Qué cambia:** la actividad prevista para después de S03 (la playlist con dos formatos de duración) se sustituye por **el duelo** (guerrero y mago). Se prepara también **los bots** (recepcionista y streamer), por si la clase termina antes.
- **Motivo:** la playlist se veía poco motivadora. El duelo practica lo mismo (`@Primary` y `@Qualifier`) con un ejemplo que engancha más, y los bots añaden métodos que reciben un dato y devuelven un texto.
- **Material:** `UD03_S04_01` a `UD03_S04_04`, en Drive. Los cierres de la guía de S03 y de la solución de la playlist se actualizaron para que no anuncien la playlist.

### S04 es una sesión ligera, de repaso
- **Qué cambia:** S04 no lleva concepto nuevo. Repasa `@Primary` y `@Qualifier` con la guía de S03 y dedica el resto a la actividad.
- **Motivo:** la guía de S03 ocupa la clase de dos horas y no quedó tiempo para practicar. Se prefiere asentar antes que acelerar (criterio 2 de `planificacion.md`).

### La actividad de S03 pasa a S04
- **Qué cambia:** S03 se queda solo con su guía; su actividad se hace en S04.
- **Motivo:** la guía de pagos deja la clase densa para dos horas.

### Nuevo horario: lunes, miércoles, jueves y viernes, 2 horas cada día
- **Qué cambia:** hasta el viernes 13 de noviembre el horario era miércoles 1 h, jueves 3 h y viernes 2 h. A partir del lunes 16 de noviembre son 8 horas a la semana repartidas en cuatro días de 2 h.
- **Motivo:** cambio en el reparto de las horas semanales. S01 a S03 se dieron con el horario anterior.
- **Consecuencia:** la UD03 (18 h) queda en nueve sesiones: S01 a S03 (6 h) y S04 a S09 (12 h), con S09 como colchón.

### Organización del material
- **Qué cambia:** el material se guarda en Drive por unidad y por sesión (`UD03_Spring_Core/S04_Repaso_y_duelo_20261116/`), y los ficheros se numeran según el orden de uso en clase. Los documentos de trabajo (esta guía, `planificacion.md`, `estilo.md`, `seguimiento.csv` y este fichero) pasan al repositorio.
- **Motivo:** seguir el mismo criterio que el material de otros módulos y que cada sesión se prepare en su propio chat de un proyecto de Claude.

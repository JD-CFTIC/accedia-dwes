# Planificación: Desarrollo Web en Entorno Servidor (0613)

Este documento recoge el plan de las sesiones y los criterios con los que se reparte el tiempo. El estado de cada sesión (qué material hay, si se ha impartido) está en `seguimiento.csv`, y cada cambio de plan, con su motivo, en `cambios.md`.

## Horario

| Día | Horas |
|---|---|
| Lunes | 2 |
| Miércoles | 2 |
| Jueves | 2 |
| Viernes | 2 |

8 horas a la semana. Hasta el viernes 13 de noviembre el horario era otro (miércoles 1 h, jueves 3 h, viernes 2 h), y las sesiones 1 a 3 se dieron con él.

## UD03. Spring Core

**Horas:** 18 en la programación; 22 en el plan (S01 a S11). **Idea que lo une todo:** quién crea los objetos y quién los conecta. Spring Framework (sin Spring Boot) antes de Spring Boot.

| Sesión | Fecha | Horas | Problema | Concepto nuevo | Mini aplicación | Actividad | Estado del plan |
|---|---|---|---|---|---|---|---|
| S01 | mié 11 nov | 1 | Una clase necesita a otra | Dependencia e inyección por constructor | Cafetería | Gimnasio (sin Spring) | Impartida |
| S02 | jue 12 nov | 3 | Montar a mano falla al compartir una pieza | Contenedor, bean, `@Component` | Entregas | Playlist | Impartida |
| S03 | vie 13 nov | 2 | Hay dos piezas posibles para lo mismo | `@Primary`, `@Qualifier` | Pagos | Pasa a S04 | Impartida |
| S04 | lun 16 nov | 2 | Repaso de `@Primary` y `@Qualifier` con la guía de S03, y práctica con una actividad relacionada | Ninguno: repaso | Duelo (Guerrero y Mago) | Duelo; de reserva, Bots (Recepcionista y Streamer) | Impartida |
| S05 | mié 18 nov | 2 | ¿Cuántos objetos crea Spring y cuánto viven? | `@Scope`: singleton y prototype; `@PostConstruct`, `@PreDestroy` | Dispensador de turnos con carga inicial | Baraja; de reserva, Carrito de la compra | Impartida |
| S06 | jue 19 nov | 2 | Usar una clase que no es nuestra como bean | `@Configuration`, `@Bean` | Generador de códigos de pedido | Dados; de reserva, Reloj de fichaje | Impartida |
| S07 | vie 20 nov | 2 | Cambiar un dato sin recompilar | `@Value` y propiedades | Tienda con IVA configurable | Biblioteca; de reserva, Parking | Impartida |
| S08 | lun 23 nov | 2 | Juntar todo en una aplicación | Ninguno: repaso integrador de S01 a S07, explicado por el profesor | El torneo (equipos, sorteo con semilla, dos formas de emparejar) | Ninguna: la actividad pasa a S09 | Impartida; resultó demasiado larga |
| S09 | mié 25 nov | 2 | Aplicar todo lo visto sin que nadie diga qué anotación usar | Ninguno: actividad integradora con la tabla «requisito → concepto» | Las bicicletas (estación con avisos por app y SMS, alquileres independientes) | Integradora; sin reserva: sobran los proyectos con error del zip | Impartida; no dio tiempo a terminarla, sigue en S10 |
| S10 | jue 26 nov | 2 | Terminar S09 y verla funcionando | Ninguno: 40 min para terminar la actividad de S09, 10 min de puesta en común y 50 min en que el profesor construye el cliente en el navegador | Las bicicletas de S09 | Ninguna | Impartida por completo |
| S11 | vie 27 nov | 2 | Repaso individual y resolución de dudas | Ninguno: sin contenido nuevo | Ninguno | Ninguna | Impartida |
| S12 | mié 9 y jue 10 dic | 4 | Repasar la UD03 antes del examen | Ninguno: repaso | Ejercicios de repaso | Test de repaso y ejercicios de repaso | Impartida |
| EX | lun 14 dic | 2 | Examen de la UD03 | Ninguno | Test y tres ejercicios | Ninguna | Impartida; corregido |

Las horas suman 22 (6 de S01 a S03 y 16 de S04 a S11): son 4 más que las 18 de la programación, que se compensan con una UD04 más corta antes de Navidad. Las sesiones S04 a S11 son una **propuesta pendiente de confirmar**.

## Calendario hasta Navidad

| Fechas | Qué se hace | Horas |
|---|---|---|
| 11 a 27 nov | UD03, sesiones S01 a S11 | 22 |
| 30 nov a 4 dic | UD04 (cuatro sesiones: lun 30, mié 2, jue 3, vie 4) | 8 |
| 7 y 8 dic | Festivos (lunes y martes) | 0 |
| 9 a 11 dic | Repaso de la UD03 (miércoles, jueves y viernes) | 6 |
| Semana del 14 dic | Examen de la UD03, solo hay 2 horas esa semana | 2 |
| 18 y 21 dic | UD04: S05 (vie 18) y S06 (lun 21) | 4 |

La nota de la UD03 es un 80 % de examen (parte escrita y práctica) y un 20 % de test en la plataforma. La UD05 no empieza antes de Navidad.

## Criterios del plan

1. **Cada sesión termina en una mini aplicación que funciona**, hecha dentro de las horas de clase.
2. **Pocos conceptos nuevos por sesión.** Si una clase queda densa, se mueve la actividad a la sesión siguiente antes que acelerar. Por eso S04 es ligera: repasa S03 y hace su actividad, sin concepto nuevo.
3. **Spring Framework antes que Spring Boot:** el alumno entiende qué hace el contenedor antes de que Boot lo configure por él.
4. **S09 es un colchón:** no lleva concepto nuevo y absorbe retrasos. Si no hace falta, se usa para repaso y práctica. S05 es la sesión más cargada (alcance y ciclo de vida de los beans); si se queda larga, el ciclo de vida pasa a S09.
5. **El número de guías, actividades y soluciones varía por sesión.** Lo fija el planteamiento de cada una.
6. **El ejemplo cambia cada sesión,** pero la estructura se mantiene, para que el alumno reconozca el patrón.

## UD04. Spring Boot

**Horas:** 27 en la programación (contenidos: qué es Spring Boot, Maven y dependencias, controladores REST, endpoints RESTful). **Reparto:** parte 1, 8 horas antes de Navidad (S01 a S04); parte 2, 19 horas después de las vacaciones. **Hilo conductor:** el Club Pádel Sol (3 pistas, reservas de 1 hora de 10:00 a 21:00; reglas: nombre obligatorio, hora válida y pista libre). **Actividades:** en cada sesión los alumnos repiten lo que se ha mostrado con otro dominio, las salas de ensayo de música (3 salas, bloques de 1 hora por la tarde; reto: capacidad máxima de personas), con un punto de control por sesión.

### Parte 1: antes de Navidad

S03 y S04 se dedicaron a repasar `@Autowired` y la separación entre servicio y repositorio, así que **`@Controller` con Thymeleaf y el formulario con `@PostMapping` pasan a enero**, al principio de la parte 2, antes de REST. Después se recuperó `@Controller` con Thymeleaf: se dio el viernes 18 dic (S05) y el lunes 21 dic (S06) se hizo una actividad con las salas de ensayo. El formulario con `@PostMapping` queda para la sesión siguiente. REST sigue siendo una evolución sobre el mismo servicio y repositorio.

| Sesión | Fecha | Horas | Problema | Concepto nuevo | Mini aplicación | Actividad | Estado del plan |
|---|---|---|---|---|---|---|---|
| S01 | lun 30 nov | 2 | En UD03 se montaba todo a mano: ¿qué nos quita Boot? | Crear el proyecto Boot desde IntelliJ; `@SpringBootApplication`, `application.properties`, `@Value`; `@Service` | Pádel: reglas de reserva, probadas desde `main` | Salas de ensayo: repetir el pádel (clases, servicio, datos en el fichero) y reto | Impartida |
| S02 | mié 2 dic | 2 | ¿De dónde sale cada librería y dónde se guardan las reservas? | `pom.xml`, padre, starters, servidor embebido; `@Repository`, `@Autowired` | Pádel: servicio y repositorio, con el servidor arrancado | Salas de ensayo: repositorio y starters | Impartida; material en Drive (guía + zip, actividad, solución + zip, guion) |
| S03 | jue 3 dic | 2 | `@Autowired` no quedó claro en S02 | Repaso: explicar `@Autowired` otra vez, con más calma | Sin material nuevo | Sin actividad | Impartida (repaso) |
| S04 | vie 4 dic | 2 | Tampoco quedó clara la separación entre servicio y repositorio | Repaso de `@Service`, `@Repository` y `@Autowired`, sin concepto nuevo | Tienda de bicis (no pádel): servicio con repositorio | La actividad de S02 (salas de ensayo), en clase o en casa | Impartida (repaso); material en Drive (guía + zip, guion) |
| S05 | vie 18 dic | 2 | ¿Cómo ve la socia las reservas en el navegador? | `@Controller`, `@GetMapping`, `Model`, Thymeleaf (`th:text`, `th:each`) | Pádel: página de reservas con tabla | Ninguna: poca asistencia, la guía la explicó el profesor | Impartida; material en Drive (guía + zip y presentación) |
| S06 | lun 21 dic | 2 | Asentar lo de S05 con otro dominio | Ninguno: resumen de S05 y actividad | Salas de ensayo: página `/ensayos` con tabla | Salas de ensayo (reto: página `/horario`) | Material en Drive (resumen, actividad + zip, solución + zip) |

**Java de primero:** la regla de UD03 sigue vigente (todo elemento de Java o de Spring se explica la primera vez que aparece, qué hace y para qué lo usamos, como se hizo con `Collections.shuffle`). Se usa el Java más básico posible (listas, `for`, `if`, excepciones) y, si hace falta algo más (`LocalTime`, `Optional`, `stream`), se explica al aparecer. Lo mismo vale para HTML y Thymeleaf.

**Por qué Spring Boot ayuda (eje de S01):** sin rehacer nada, se explica el recorrido de Java sin framework a Spring y de Spring a Spring Boot comparando con lo que los alumnos ya han escrito en UD03: los objetos con `new` a mano (S01), el contenedor, el `pom.xml` con cada librería y su versión, `@PropertySource` y el servidor web escrito a mano (S10). Para cada cosa se dice qué había que escribir y qué hace Boot por nosotros. Se explica todo sin dar nada por sabido.

**Tres miniejemplos en S01:** el mismo proyecto mínimo (el starter básico y un `main` que escribe una línea) se crea de tres formas: con el generador de IntelliJ (`New Project > Spring Boot`), con start.spring.io (web) abriéndolo después en IntelliJ, y con VS Code y la extensión de Spring Boot. El proyecto del pádel se sigue desarrollando en IntelliJ. En S02 los starters se añaden a mano en el `pom.xml` y se recarga Maven.

Si S04 va justa, el mensaje de error pasa a enero. Si S01 queda densa, `@Repository` pasa a S02, que ya lo lleva.

### Parte 2: después de Navidad (19 h)

Controladores REST (`@RestController`, que une `@Controller` y `@ResponseBody`), `@PostMapping` con JSON, `@PathVariable`, `@RequestBody`, PUT y DELETE, códigos HTTP y errores, el cliente web de S10 sobre la API, un proyecto de API completo y la prueba final de la unidad.

**Carpetas en Drive:** `UD04_Spring_Boot_Parte1` y `UD04_Spring_Boot_Parte2`. La numeración de sesiones continúa dentro de la unidad (la parte 2 empieza en S05).

## Ideas para más adelante

- **Cliente en el navegador (S10, últimos 50 minutos):** lo construye el profesor en directo sobre el proyecto de las bicicletas: una página con HTML, CSS y JavaScript en ficheros separados que pide datos a la aplicación Spring, con un servidor HTTP que arranca como bean (el que trae Java, sin Spring Boot). La guía tiene 6 pasos y un zip de 5 puntos de control probados; el guion del profesor reparte los 50 minutos e incluye recortes y tabla de fallos. Sin persistencia (la flota vive en memoria). En S09 no dio tiempo a terminar la actividad (unos casi terminan, otros les falta poco).
- **Spring Boot:** vista en el navegador con Thymeleaf, y que los alumnos escriban un cliente para la aplicación de un compañero.
- **Un juego en consola** con las piezas de Spring Core (por ejemplo, una arena donde cada personaje elige su ataque con `@Qualifier`).

## Pendiente de decidir

- Confirmar el plan de las sesiones S04 a S09.
- Qué actividad lleva cada una de S07 a S09.
- Fecha de cierre de la 1.ª evaluación.
- `@Service` (S01 de UD04, lun 30 nov), `@Repository` y `@Autowired` (S02, con repaso en S03 y S04) se ven en UD04. La programación didáctica los lista en UD03: hay que corregirla.
- Reparto del resto de unidades del módulo.

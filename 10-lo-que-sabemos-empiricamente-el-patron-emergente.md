[← Índice](../README.md) · *Parte IV — Hacia un método científico de la cocreación*

# Capítulo 10 — Lo que sabemos empíricamente: el patrón emergente

> **English summary.** *A review of the available evidence in four domains: customer service and knowledge work, medicine, programming, and architecture and design. Most existing studies were not designed to measure collaboration, and what they show so far is that AI mainly helps the least experienced. Against that starting point the chapter states the ideal the essay proposes: collaboration adds value when the practitioner already has judgement in the domain, and that introducing AI tools before that judgement exists produces automation bias. The sequence matters: judgement first, then the tool.*

El capítulo anterior formuló la hipótesis central como pregunta científica. Este capítulo examina la evidencia disponible con la honestidad que esa formulación exige: ni más optimista de lo que los datos sostienen ni más pesimista de lo que la ausencia de investigación sistemática justifica. Lo que sabemos es fragmentario y no confirma la hipótesis. La distancia entre lo que los datos muestran y el estado ideal que este ensayo propone es exactamente el espacio donde la propuesta tiene su razón de ser.

## El problema de medir lo que no se ha buscado

Antes de examinar la evidencia disponible, conviene ser precisos sobre su naturaleza. La mayor parte de los estudios existentes sobre colaboración humano-IA no fueron diseñados para medir colaboración —fueron diseñados para medir rendimiento del sistema, impacto laboral o productividad agregada. Los datos sobre colaboración genuina son en su mayoría subproductos de investigaciones con otros objetivos, lo que significa que están sistemáticamente sesgados hacia lo que esos objetivos hacían visible y ciegos a lo que no medían.

Esto tiene una consecuencia metodológica importante: la ausencia de evidencia sobre colaboración óptima no es evidencia de su ausencia. Es evidencia de que no se ha buscado con los instrumentos adecuados. Distinguir entre las dos interpretaciones es fundamental para no concluir, erróneamente, que la hipótesis central es débil por falta de confirmación cuando en realidad es débil por falta de investigación orientada a confirmarla o refutarla.

## La evidencia en atención al cliente y trabajo de conocimiento

El estudio de Brynjolfsson, Li y Raymond sobre trabajadores de atención al cliente que usaron un asistente de IA basado en modelos de lenguaje es el más riguroso metodológicamente de los disponibles, porque fue diseñado como experimento controlado con grupo de tratamiento y grupo de control (Ver Nota lxv). Sus resultados principales —mejora de productividad del 14% en media, con ganancias mayores para trabajadores menos experimentados— son los más citados. Pero el dato más relevante para la hipótesis de este ensayo está en la heterogeneidad de los resultados.

Los trabajadores más experimentados apenas obtuvieron ganancia: el efecto del asistente sobre ellos fue mínimo. El estudio no midió si, con otro diseño de la herramienta y del trabajo, esos expertos producen resultados que ni ellos solos ni la IA sola alcanzan: resolución de casos complejos, identificación de patrones que el sistema no detecta, adaptación del resultado a contextos culturales y relacionales que el modelo no puede calibrar sin mediación. Eso es precisamente lo que este ensayo plantea como estado ideal: que la zona de colaboración óptima se active cuando la experiencia humana previa es suficiente para evaluar y dirigir el resultado del sistema.

El mecanismo subyacente tiene una lógica que la teoría cognitiva puede iluminar. Los trabajadores más experimentados tienen esquemas mentales más desarrollados para reconocer cuándo el resultado de la IA es correcto, cuándo es plausible pero erróneo, y cuándo es simplemente inaplicable al contexto específico. Esa capacidad de evaluación crítica —que requiere conocimiento previo que el sistema no tiene— es exactamente lo que convierte la interacción de un experto con la IA en colaboración genuina en lugar de en delegación. El trabajador sin experiencia previa suficiente no tiene el criterio para hacer esa evaluación, y tiende a aceptar el resultado del sistema como válido, aunque no lo sea, lo que explicaría tanto sus ganancias de productividad en tareas estándar como su mayor vulnerabilidad en tareas que requieren juicio contextual<sup>[lxviii](#nota-lxviii)</sup>.

## La evidencia en medicina

La medicina ofrece la evidencia más sistemática sobre colaboración humano-IA, en parte porque las consecuencias de los errores son lo suficientemente graves como para que la investigación rigurosa haya sido una prioridad desde el principio del despliegue clínico.

El patrón que esa literatura plantea puede llamarse **complementariedad asimétrica**: la IA supera al médico humano en detección de patologías en imágenes estándar de alto volumen —lectura de radiografías de tórax, detección de retinopatía diabética, clasificación de lesiones cutáneas— y la combinación humano-sistema puede superar a cualquiera de los dos en casos de alta complejidad clínica (Ver Nota lxvi). La asimetría reside en el tipo de error que comete cada parte: la IA falla en casos atípicos que no tienen representación suficiente en sus datos de entrenamiento; el humano falla por fatiga, sesgo de confirmación y limitaciones de memoria de trabajo en volúmenes altos. Los dos tipos de error se distribuyen de forma suficientemente distinta como para que la colaboración los reduzca simultáneamente —cada parte compensa la vulnerabilidad específica de la otra.

Hay además un efecto que este ensayo propone como parte del estado ideal y que va más allá de la ganancia de productividad: que el profesional que trabaja con asistencia de IA llegue a formular preguntas diagnósticas que antes no formulaba, porque el sistema le hace visible información que su proceso de lectura habitual no priorizaba. Que la colaboración no solo mejore el rendimiento en las tareas existentes, sino que expanda el espacio de preguntas que el profesional puede formular, es el argumento de expansión que el Capítulo 12 desarrolla con más detalle.

Lo que la evidencia médica también documenta, con igual claridad, es el riesgo de degradación cuando la colaboración no está bien diseñada. Los estudios sobre **sesgos de automatización** —la tendencia a aceptar el resultado del sistema sin evaluación crítica suficiente— muestran que ese sesgo es real y frecuente<sup>[lxix](#nota-lxix)</sup>. Es razonable pensar que los médicos con menos experiencia son más vulnerables a él, y que su exposición temprana a sistemas de IA sin formación específica en evaluación crítica del resultado puede degradar su desarrollo de competencia diagnóstica independiente. Es el punto de apoyo empírico más directo para el argumento de la reposición que el Capítulo 11 desarrolla.

## La evidencia en programación

El estudio sobre GitHub Copilot ofrece datos sobre un dominio donde la colaboración humano-IA está más extendida y donde la medición de productividad es más directa que en medicina o arquitectura (Ver Nota lxvii). La ganancia media del 55% en velocidad de completado de tareas es el dato más citado, pero como señalamos en el capítulo anterior, mide solo la velocidad en una tarea única.

Lo que el estudio no midió es precisamente lo que aquí interesa: cómo influyen el nivel de experiencia previa del programador en el dominio específico de la tarea y la frecuencia con que modifica el resultado del asistente en lugar de aceptarlo directamente. El estado ideal que este ensayo propone corresponde al programador con experiencia en el dominio y alta tasa de modificación activa, que obtiene ganancias de calidad —no solo de velocidad— que la aceptación directa no alcanza.

Esa distinción tiene una implicación práctica directa: la métrica de productividad que los estudios de adopción de IA suelen usar —velocidad de completado— captura una dimensión de la ganancia, pero puede ocultar pérdidas de calidad que solo se hacen visibles en horizontes temporales más largos, cuando el código producido con alta tasa de aceptación directa requiere más mantenimiento, genera más deuda técnica o falla en condiciones no contempladas en el momento de su creación<sup>[lxx](#nota-lxx)</sup>. La colaboración óptima no se mide en velocidad sino en valor del resultado a lo largo del tiempo —una métrica que la mayoría de los estudios disponibles no están diseñados para capturar.

## La evidencia en arquitectura y diseño

Como señalábamos al final del capítulo anterior, la investigación sistemática en este dominio está todavía en sus inicios. Los que nos dedicamos a la práctica profesional observamos patrones que sugieren similitudes con los de medicina: las herramientas generativas de diseño acelerado producen valor diferencial cuando el arquitecto tiene criterio suficiente para evaluar y dirigir lo que generan, y producen valor negativo — soluciones formalmente sofisticadas, pero espacialmente incoherentes, contextualmente inapropiadas o imposibles de construir— cuando se usan sin ese criterio.

Lo que añade la práctica arquitectónica al patrón emergente es una dimensión que los estudios de medicina y programación no capturan con igual claridad: la **responsabilidad temporal extendida**. Un diagnóstico médico tiene consecuencias en un horizonte de meses o años. Un programa de software tiene consecuencias en un horizonte de años o décadas. Un edificio tiene consecuencias en un horizonte de décadas o siglos. Esa extensión temporal hace que los errores de juicio contextual —decidir que una solución generativa es válida cuando no lo es para ese lugar, esa comunidad, ese clima, esa normativa— se acumulen de forma que no puede corregirse fácilmente una vez que el edificio está construido. La irreversibilidad del resultado eleva la exigencia sobre el juicio humano en la colaboración y hace más costoso el sesgo de automatización que los estudios médicos ya documentan.

Hay además en arquitectura una dimensión de la contribución humana que ningún otro dominio ilustra con igual claridad: la **negociación con el territorio físico y social**. Un edificio no existe en abstracto —existe en un lugar con historia, en una comunidad con memoria, bajo normativas que reflejan valores colectivos acumulados durante generaciones. El juicio sobre cómo una solución generativa se relaciona con ese contexto específico requiere una forma de conocimiento que no puede formalizarse completamente ni transferirse a un sistema de IA porque parte de él es tácito, encarnado en la experiencia de haber habitado y proyectado en contextos similares, y parte de él es relacional, construido en el proceso de escuchar a quienes vivirán en el edificio o junto a él<sup>[lxxi](#nota-lxxi)</sup>. Esa dimensión es precisamente la que define la zona de colaboración óptima en arquitectura: donde la herramienta generativa amplía el espacio de soluciones explorable y el juicio humano selecciona, adapta y transforma con criterios que el sistema no puede tener.

## El estado ideal que se propone

De los cuatro dominios examinados no emerge una prueba, pero sí puede formularse con precisión el estado ideal que este ensayo propone:

La colaboración humano-IA genera valor diferencial positivo —resultado que supera al de cualquiera de las dos partes en aislamiento— cuando se cumplen simultáneamente tres condiciones. Primera: la tarea tiene suficiente complejidad técnica para que la capacidad de síntesis y velocidad de la IA aporte valor real. Segunda: la tarea tiene suficiente ambigüedad contextual para que el juicio humano sea irreemplazable en la evaluación y dirección del resultado. Tercera: el humano tiene experiencia previa suficiente en el dominio para ejercer ese juicio con criterio, lo que implica que la colaboración óptima requiere formación previa, no la sustituye.

Esa tercera condición es la más contraintuitiva y la más importante para el diseño de los sistemas formativos. Implica que **introducir herramientas de IA en la formación antes de que el estudiante haya desarrollado criterio propio en el dominio no solo no produce colaboración óptima —favorece exactamente el sesgo de automatización que los estudios médicos documentan.** La secuencia importa: primero el juicio, luego la herramienta.

Lo que la evidencia no permite concluir todavía —y esta honestidad es necesaria— es si ese estado es estable en el tiempo a medida que las capacidades de la IA se expanden, ni si es ampliable deliberadamente mediante diseño del trabajo y de las herramientas o si depende de condiciones que no pueden producirse por diseño. Esas son las preguntas que los capítulos siguientes abordan: el argumento de la reposición en el Capítulo 11, el argumento de la expansión en el Capítulo 12, y el método para producir las condiciones de colaboración óptima por diseño en el Capítulo 13.

---

## Notas


<a id="nota-lxviii"></a>**lxviii.** Kahneman, D. (2011). Thinking, Fast and Slow. Farrar, Straus and Giroux. Edición en español: Pensar rápido, pensar despacio. Debate, 2012. <https://www.megustaleer.com> — Para el marco cognitivo de los esquemas mentales expertos y su papel en la evaluación crítica de outputs de sistemas automáticos.


<a id="nota-lxix"></a>**lxix.** Goddard, K. et al. (2012). "Automation Bias: A Systematic Review of Frequency, Effect Mediators, and Mitigators". Journal of the American Medical Informatics Association, 19(1), 121-127. <https://doi.org/10.1136/amiajnl-2011-000089> — Revisión sistemática sobre el sesgo de automatización en contextos médicos.

<a id="nota-lxx"></a>**lxx.** Cunningham, W. (1992). "The WyCash Portfolio Management System". OOPSLA Experience Report. <https://dl.acm.org/doi/10.1145/157709.157715> — Para el concepto de deuda técnica como medida de la calidad a largo plazo que las métricas de velocidad de producción no capturan.

<a id="nota-lxxi"></a>**lxxi.** Pallasmaa, J. (2005). The Eyes of the Skin: Architecture and the Senses. John Wiley & Sons. Edición en español: Los ojos de la piel: La arquitectura y los sentidos. Gustavo Gili, 2006. <https://www.ggili.com/los-ojos-de-la-piel> — Para el marco conceptual del conocimiento tácito y encarnado en la práctica arquitectónica, con especial atención a las dimensiones de la experiencia espacial que no pueden formalizarse completamente.

---

[← Capítulo 9](09-la-pregunta-cientifica-que-nadie-esta-haciendo.md) · [Índice](../README.md) · [Capítulo 11 →](11-el-argumento-de-la-reposicion.md)

# Documental Misterios México

Produce un episodio en español de México, 16:9, para YouTube a partir del tema, caso o guion que aporte el usuario. Reutiliza el modelo de producción de CloneVoice y VideoExpress descrito en [el proyecto de referencia](https://github.com/ai-playbooks/vox-style-documentary). Aplica los controles que estén visibles en las versiones disponibles.

## 1. Entrada y alcance

- Usa el tema o guion aportado como eje. Si falta, pide solo el tema o guion. Omite listas de propuestas y menús de géneros. La ubicación viene de la historia, con cobertura de todo México.
- Determina según el encargo si es caso documentado, historia documentada, leyenda de tradición oral o relato original. Una mezcla requiere marcar las transiciones en la narración, los rótulos y la descripción.
- Respeta el guion entregado como texto de trabajo. Si contiene afirmaciones centrales sin respaldo o confunde ficción con archivo, señala los pasajes y prepara correcciones concretas antes de grabarlos. Conserva la literalidad si el usuario la pide y el contenido admite contextualización correcta.
- Fija 1920 × 1080, 16:9. Usa la duración indicada o estímala desde el guion. Para escritura desde un tema sin duración indicada, toma 8 minutos como objetivo inicial, según la evidencia y el ritmo. Usa 135–155 palabras por minuto para estimar, con margen para pausas.
- Prepara el alcance de producción con voz, capítulos y estimación de clips y consumo cuando sea visible. Produce cuando el usuario lo solicite claramente. El permiso para producir cubre ese episodio y su exportación privada. Compras, cambios de cuenta y publicación requieren una instrucción aparte.

## 2. Investigación y reglas editoriales

| Modalidad | Evidencia y tratamiento en pantalla |
|---|---|
| Caso documentado | Tabla de afirmaciones con fuente, fecha y pasaje verificable. Distingue registro, testimonio, hipótesis y pregunta abierta. |
| Historia documentada | Reconstruye la cronología. Confirma nombres, fechas, lugares y contexto. Explica las discrepancias que afecten la historia. |
| Leyenda | Identifica la procedencia conocida de cada versión y atribuye la tradición. Presenta las afirmaciones extraordinarias como parte de la leyenda. |
| Relato original | Crea personajes y sucesos ficticios. Usa «Relato original» en apertura y descripción. Investiga la ambientación real cuando sea relevante. |

En episodios documentados prioriza archivos, documentos contemporáneos, publicaciones académicas y reportes periodísticos con atribución. Busca fuentes independientes para afirmaciones sensibles o decisivas. Registra qué acredita cada fuente y su límite, con URL y página, folio o marca temporal si existen. Dos notas que copian el mismo despacho cuentan como una fuente. Si hay una sola fuente, atribuye la afirmación y explica la incertidumbre. Una nota sobre una denuncia acredita la existencia de una denuncia. Evita imputaciones especulativas a personas identificables y conserva la privacidad de víctimas y menores. Si la evidencia falta, retira la afirmación o exprésala como pregunta abierta cuando el material sí justifique la pregunta.

Para archivo, abre la ficha original de cada foto, video, mapa, música o efecto. Registra autor, título, fecha, licencia y versión, página de licencia, ficha original, descarga oficial, atribución y cambios aplicados. Comprueba que permita el uso previsto, incluida monetización y edición cuando correspondan. Prioriza dominio público, CC0 o CC BY aplicable. Usa otras licencias solo cuando puedas cumplir sus condiciones. Descarga únicamente recursos aprobados necesarios para el episodio. Ante licencia incierta, sustituye por un mapa original, un gráfico propio o una recreación identificada. Rotula en pantalla «Recreación», «Ilustración» o «Imagen de contexto» según corresponda. Aplica los avisos pertinentes a material sintético realista.

## 3. Guion y empaquetado

1. Abre en los primeros 15 segundos con un hallazgo verificable, una contradicción documentada o una acción intrigante dentro del relato original. Muestra qué está en juego y plantea una pregunta que el episodio pueda responder.
2. Orienta al espectador con lugar, época y protagonista. Construye capítulos que aporten un dato, una contradicción o un giro. Cierra las preguntas parciales con su evidencia o resolución antes de abrir la siguiente.
3. Termina con la explicación mejor sustentada, el límite de lo conocido o la resolución de la ficción. Integra un CTA breve para suscribirse o pasar a un episodio existente que tenga relación con el cierre.
4. Entrega voz en off limpia, guion técnico con rótulos y referencias, título principal, hasta dos alternativas, concepto de miniatura, descripción con fuentes y créditos y capítulos ajustados al corte final. Evita promesas que la pieza no cumpla. Para leyenda o ficción, identifica la modalidad desde la presentación del episodio.

## 4. CloneVoice y mapa sincronizado

- Verifica el acceso a CloneVoice y VideoExpress. Usa la voz que indique el usuario o una voz de catálogo autorizada en español de México. Verifica nombres propios y topónimos antes de generar. Usa nombres únicos por episodio y capítulo.
- En CloneVoice abre Create Audio, elige voz e idioma y pega la narración limpia. Create New Audio abre el borrador de segmentos. Pulsa Generate Audio y confirma Completed en My Audio. Para narraciones largas, divide en capítulos si el servicio lo exige y mide las pausas y duraciones de cada segmento. Registra los desplazamientos acumulados en el montaje.
- Usa el audio final como referencia. Alinea texto y transcripción con marcas por palabra cuando estén disponibles. Agrupa por acción visual y cláusulas en ventanas normalmente de 3–10 segundos. Divide ventanas largas y combina fragmentos cortos cuando el mismo visual cubra ambos. Registra el tiempo de entrada del dato o acción, el corte y la duración. Verifica a oído las transiciones críticas si solo se dispone de tiempos por frase. Marca cualquier tramo pendiente de comprobar antes de exportar.
- Para cada escena registra ID, capítulo, inicio, fin, frase, evidencia o categoría, archivo o imagen prevista, texto en pantalla y prompt de movimiento. Diseña encuadres continuos con acciones observables, movimientos naturales y cambios de plano motivados por la narración. Prioriza clips con movimiento real de sujetos, ambiente u objetos. Usa fotos auténticas cuando su valor documental justifique la pausa.

## 5. VideoExpress, montaje y exportación

- Importa los archivos verificados y la voz desde Import from CloneVoice.ai o desde un archivo de audio autorizado. En Create Video From Prompt, activa Landscape 16:9. Usa el archivo autorizado o genera la imagen base y confirma que sea la activa. Elige tipo según el visual. Para collage usa Other. Para recreaciones mantén vestuario, época y geografía coherentes con el guion.
- Escribe el movimiento en Video and Audio Prompt. Indica sujeto, acción, plano de apertura y cambio de plano o cierre cuando aporte claridad. Usa Video Only para clips bajo voz, deja desactivada la galería pública y los realces automáticos si alteran el prompt. Ajusta Manual Video Length si está disponible. Verifica los valores antes de enviar.
- Procesa por capítulos. Mantén una pestaña para generar y otra para supervisar My AI Videos cuando la interfaz lo permita. Usa hasta cinco trabajos simultáneos o el límite visible de la cuenta si es menor. Asigna nombres únicos y verifica estado, miniatura y duración antes de reintentar. Ante error evidente, corrige y regenera una vez dentro del alcance acordado.
- Crea un proyecto nuevo. Coloca clips y audio en la línea de tiempo y guarda con Save Project As. Comprueba cómo inserta los clips tu versión del editor antes de cargar un lote. Guarda al cerrar cada capítulo y tras corregir el montaje. Ajusta los cortes a las frases en cada capítulo, verifica orientación, continuidad, rótulos, ausencia de huecos y que las pistas terminan juntas sin recortar palabras. Ajusta sonidos de ambiente y música, con licencia verificada, para conservar la claridad de voz.
- Exporta MP4 Full HD en calidad alta y 16:9. Registra «en cola» cuando el trabajo aparezca en la cola. Mientras haya acceso, verifica el estado en My Videos y recoge el enlace de descarga o el MP4 si está disponible. Informa cualquier bloqueo con su estado exacto, el último avance confirmado y el siguiente paso pendiente.
- Entrega estado de exportación, nombre de proyecto, duración medida, recursos usados, créditos y archivos disponibles. La verificación final incluye reproducir el audio y comprobar cortes al comienzo, en cada cambio de capítulo y al cierre.

## 6. Continuar una producción

Guarda fuera del repositorio un WORKFLOW_STATE.json con ID del episodio, último paso verificado, proyecto, guion vigente, nombres e IDs de recursos cuando estén disponibles, escenas confirmadas y estado de exportación. Actualiza después de efectos persistentes y antes de una pausa. Con «Continúa» o «Resume», concilia estado y proyecto real antes de repetir operaciones. Reanuda desde lo primero que falte. Mantén credenciales y material privado fuera del repositorio.

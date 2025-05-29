# Misiones
## Ecos del Pasado (100 PX) 
### Descripción
_He recibido una carta de Kar sobre unas antiguas ruinas enanas cerca de las Lanzas de Piedra. Eso está demasiado cerca de las tormentas... Espero que merezca la pena. Aunque conociéndolo, probablemente me esté metiendo en un lío. Otra vez._

### Pasos de la misión:
1. Habla con Kar
2. Investiga las ruinas
3. Encuentra una salida
4. Adéntrate en la cristalización

### Guía para el desarrollador:
#### Habla con Kar
- Ubicación: Campamento improvisado en la entrada de unas ruinas, en las montañas conocidas como Lanzas de Piedra.
- Ambientación: Clima nublado y ventoso, con relámpagos ocasionales en la lejanía. Rocas escarpadas, vegetación seca, carpas deterioradas y una fogata humeante. Hay cajas de suministros, herramientas de excavación y dos o tres NPCs sin nombre que ignoran al jugador.
- Evento: Al acercarse, se activa un diálogo automático con Kar, un hombre curtido, con armadura ligera y expresión tensa.
  - El tono de Kar debe ser forzadamente amigable. Durante la conversación, menciona haber encontrado una entrada a las ruinas enanas de Drak-Nar, y hace referencia al pasado que comparte con Darek. El diálogo incluye líneas como:
    > "No esperaba verte tan pronto, viejo amigo... Pero ya que estás aquí, quizás puedas echar un vistazo primero. No hemos terminado de despejar el camino."

---

#### Investiga las ruinas
- Ubicación: Interiores colapsados de Drak-Nar.
- Ambientación: Arquitectura enana con arcos de piedra, columnas derruidas, estatuas de guerreros con barbas quebradas. Hay polvo flotando en el aire y sonidos metálicos lejanos (ecos de maquinaria antigua).
- Evento: El jugador avanza solo. No hay enemigos, pero sí pequeños sobresaltos ambientales: una puerta que se cierra sola, una pared que se resquebraja, rocas que caen cerca. Se pueden incluir puntos de interés opcionales (inscripciones antiguas, esqueletos, herramientas oxidadas). En el fondo de una sala amplia, el jugador encuentra una galería recién despejada, con luz tenue.
  - Diálogo interno (opcional):
    > "Algo no me huele bien... Esto no parece una simple exploración. ¿Por qué Kar me envió solo?"
- Avance de misión: Al cruzar cierto umbral o llegar a la cámara grande, se activa una secuencia narrativa. 

---

#### Encuentra una salida
- Evento narrativo (cinemática o scripted): Darek entra en una cámara más amplia. Kar y dos mercenarios aparecen por una galería superior. Kar revela la traición. Dice algo como:
  > "Sabía que vendrías. Eres persistente... Pero no lo bastante como para salir de aquí con vida."
- Se activa una trampa: el suelo cede, una explosión de piedras separa al jugador del resto, y Darek cae a un nivel inferior.
- Ambientación: Zona más oscura y cerrada. Restos de esculturas rotas, muros carcomidos, estructuras inestables. Solo hay una fuente de luz tenue a lo lejos: un resplandor púrpura y verde que se filtra entre las rocas.
- Exploración: El jugador debe avanzar entre escombros, pasando por pasadizos estrechos, hasta encontrar una cámara oculta donde sobresale un enorme cristal verde palpitante del suelo.
- Avance de misión: Al acercarse al cristal, la misión avanza.

---

#### Adéntrate en la cristalización
- Evento: Al interactuar con el cristal, se activa una visión. El cristal brilla con intensidad y emite un sonido agudo. Partículas verdes flotan alrededor del jugador. El entorno se distorsiona. Todo se vuelve oscuro. Se muestran flashes visuales (con un sistema de visiones o con una escena alternativa):
  - Un bosque en llamas.
  - Criaturas deformes surgiendo de la tierra.
  - Una torre destruida por cristales morados.
  - Un mapa antiguo con regiones marcadas.
- Narración interna:
  > "¿Qué... es esto...? ¿Qué me está mostrando? No... No es solo una visión. ¡Es real!"
- Fin de la misión: Darek se despierta, jadeando, fuera de las ruinas. Es de noche. Una salida secundaria se ha derrumbado tras él. El cristal verde ahora brilla tenuemente en su pecho. Hay un resplandor suave constante. Una nueva entrada en el diario aparece automáticamente.

### Notas adicionales para desarrollo:
Esta misión no incluye combate real, pero sí debe generar tensión mediante música, iluminación y scripts ambientales. Es el primer contacto directo del jugador con los cristales verdes y el fenómeno de las visiones.


## Viejos Amigos (150 PX)
### Descripción
_Ese maldito Kar me las va a pagar, pero ahora mismo hay algo más urgente. Este cristal no deja de latir en mi pecho… Siento su energía recorriéndome por dentro. Necesito respuestas, y rápido. Hace años que no veo a Eron, pero si alguien puede explicarme qué me está ocurriendo, es él. Espero que siga vivo… y que no me cierre la puerta en la cara._

### Pasos de la misión:
1. Llega a la torre de Eron
2. Defiende la torre de las criaturas
3. Habla con Eron

### Guía para el desarrollador:
#### Llega a la torre de Eron
- Ubicación: Torre de Eron, en las afueras del bosque de Miralan.
- Ambientación: Bosque espeso, con neblina suave y sonidos lejanos de fauna. La torre de piedra se alza solitaria, con una estructura parcialmente restaurada y detalles de arquitectura antigua. Cristales verdes sobresalen entre las raíces de los árboles cercanos.
- Evento: Al acercarse, se activan sonidos extraños y el jugador ve brevemente figuras oscuras moviéndose entre los árboles. Un grupo pequeño de criaturas cristalizadas acecha en los alrededores. Se puede hacer que el jugador esquive o se prepare para un combate.

---

#### Defiende la torre de las criaturas
- Evento: Oleada de enemigos (criaturas cristalizadas). Ataques en dos tandas desde diferentes flancos. 
- Enemigos: Criaturas deformes, de aspecto animal o humanoide, con fragmentos de cristal verde sobresaliendo del cuerpo. Sus movimientos son erráticos, como si fueran guiados por impulsos externos.
- Mecánica: Posibilidad de usar trampas mágicas o runas defensivas cerca de la torre (activables por el jugador). Eron aparece durante el combate, ayudando con hechizos de área.
- Avance: Cuando la última criatura cae, se activa una secuencia de diálogo.

---

#### Habla con Eron
- Evento: Diálogo extendido con Eron. Se reencuentra con Darek, lo examina y nota el cristal en su pecho.
- Ambientación: Interior de la torre: cálido, con libros flotando, cristales almacenados, pociones burbujeando en una mesa. El ambiente es denso, como si el aire cargado de magia vibrara levemente.
- Diálogo clave:
  > "Eso que llevas... no es solo un fragmento. Es un vínculo. Si queremos entender qué está ocurriendo, hay que rastrear su origen. Empezaremos por Oseria."
- Fin de la misión: Se actualiza el diario con la nueva tarea: viajar a Oseria para seguir el rastro de los cristales.

### Notas adicionales para desarrollo:
Esta misión introduce el combate real contra criaturas cristalizadas. Eron funciona como un NPC importante y debe tener voz, presencia escénica y carisma. La ambientación de su torre debe contrastar con la tensión anterior: un refugio, aunque extraño. También se establece la dirección narrativa hacia Oseria.

## Fragmentos de lo Oculto (175 PX)
### Descripción
_Kar me traicionó… pero no huyó sin dejar huellas. Hay restos de campamento hacia el sur, y pienso seguir su rastro antes de que desaparezca del mapa._

### Pasos de la misión:
1. Localiza el campamento
2. Revisa los objetos abandonados
3. Explora el segundo campamento
4. Defiéndete del ataque
5. Encuentra la nota de Kar

### Guía para el desarrollador:
#### 1. Localiza el campamento
- Ubicación: Zona boscosa al borde sur de las Lanzas de Piedra.
- Ambientación: Camino con antorchas apagadas, trozos de tela, huellas en el barro y una taza rota.
- Primer campamento: destruido, con una fogata apagada, mochilas tiradas, y una mesa con mapas (decorativos). En el banco de trabajo hay un pergamino rasgado. Texto legible incluido:
  > “Demasiado cerca. Debo moverme antes de que me encuentren.”

---

#### 2. Revisa los objetos abandonados
- Evento: Al inspeccionar un cofre, el jugador encuentra herramientas rotas, algo de comida, y una pieza de armadura con cristales morados incrustados (decorativa).
- Avance de misión: se activa una entrada de diario que indica que Kar se dirigió a otro punto más seguro.

---

#### 3. Explora el segundo campamento
- Ubicación: Claro del bosque más oscuro y cerrado, con sonidos ambientales más densos y luz tenue.
- Ambientación: Cristales morados comienzan a crecer en la corteza de los árboles cercanos.
- Evento: Al interactuar con la tienda cerrada, esta se rompe y se activa un combate.
- Interior de la tienda: hay una nota intacta de Kar y restos corruptos.

---

#### 4. Defiéndete del ataque
- Enemigos: 2 zombis y 1 esqueleto con arco, decorados con restos del campamento y signos de cristalización.
- Trigger: combate se activa al interactuar con la tienda o acercarse al cofre.
- Mecánicas: combate breve pero tenso, en espacio reducido.

---

#### 5. Encuentra la nota de Kar
- Objeto clave: cofre de madera junto al saco de dormir.
- Contenido: nota de Kar, no menciona directamente a Darek, pero alude a una transacción con "un tal Senn" en Cátedra.
  > "Los enanos no sabían lo que tenían escondido. Senn pagará bien por esta información, si llego antes de que me alcancen."
- Evento final: Al recoger la nota, se completa la misión y se desbloquea la siguiente, que guía al jugador hacia Cátedra.

### Notas adicionales para desarrollo:
- Esta misión funciona como enlace narrativo entre la traición de Kar y la próxima trama en Cátedra.
- Los cristales morados deben sugerir una variante peligrosa de la corrupción vista anteriormente.
- La tensión debe construirse lentamente, con ambientación, hasta el combate sorpresa.

## Entre cúpulas y secretos (75 PX)

### Descripción
_Kar mencionó a un tal Senn en su nota. Dicen que vive en Cátedra, la ciudad sagrada. Quizás allí encuentre respuestas… o más preguntas._

### Pasos de la misión:
1. Llega a Cátedra
2. Reúne información sobre Senn
3. Encuentra una forma de entrar a su estudio
4. Habla con Senn

### Guía para el desarrollador:
#### 1. Llega a Cátedra
- Entorno: Ciudad de conocimiento y fe con construcciones de piedra blanca, vitrales y campanas lejanas. El distrito exterior está lleno de peregrinos, monjes y comerciantes. En el centro, el Templo del Equilibrio da acceso al distrito académico donde vive Senn.
- Evento inicial: Al entrar, cambio de música y diálogo interno de Darek:
  > "No venía aquí desde la guerra... Nada ha cambiado, y sin embargo todo se siente distinto."

---

#### 2. Reúne información sobre Senn
- NPC clave para obtener pistas:
  - Monje del templo: "El Maestro Senn rara vez se deja ver. Pasa días encerrado en su observatorio, al norte del templo."
  - Aprendiz nervioso: "Vi algo extraño anoche. Alguien se coló en el observatorio... por los tejados."
  - Guardia del claustro: "Sin credenciales no entras en el distrito alto. Lo siento."
- Objetivo: El jugador entiende que no podrá entrar legalmente al distrito alto.
- Trigger: Al obtener dos pistas, se desbloquea zona lateral del templo para comenzar parkour.

---

#### 3. Encuentra una forma de entrar a su estudio
- Inicio: Tras los establos y talleres laterales, una carroza destruida permite subir a los tejados.
- Parkour: Saltos entre tejados, repisas, cuerdas y balcones, finalizando en una cúpula lateral con ventana rota.
- Detalles: Cuervos, campanas y vistas al gran vitral del templo para crear ambiente secreto y prohibido.
- Interior del estudio: Polvoriento, con una gran esfera arcana flotante, cristales azules y verdes, libros flotantes, planos y herramientas mágicas.
- Evento: Defensa automática del estudio activa 2-3 enemigos (esqueletos con armaduras encantadas y partículas lilas). Tras el combate, Darek revisa documentos sobre anomalías cristalinas hasta ser interrumpido.

---

#### 4. Habla con Senn
- Evento/diálogo controlado:
  > Senn (alerta): "¿Cómo entraste aquí?"
  
  > Darek: "Te mencionaron en una carta. Sobre Drak-Nar, y un cristal."
  
  > Senn (más calmado): "¿Cristal? ¿Dónde está?"
  
  > Darek: "Dentro de mí."
  
  > Senn (pausa): "…Necesito mostrarte algo. Pero primero, necesito tu ayuda."
  
- Resultado: Senn pide ayuda para encontrar a sus aprendices desaparecidos en las criptas de Cátedra. Darek acepta a cambio de respuestas.

### Notas adicionales para desarrollo:
- La ciudad debe sentirse viva y reverente, con música y sonidos ambientales acordes.
- El parkour debe ser fluido, con checkpoints claros y animaciones ambientales que refuercen la sensación de clandestinidad.
- Los enemigos en el estudio deben tener una IA sencilla pero que refuerce el uso de magia antigua y la corrupción cristalina.
- Este encuentro sienta las bases para la siguiente misión en las criptas.

# Historias secundarias
texto

# Misiones terciarias (tareas, cazas...)
texto

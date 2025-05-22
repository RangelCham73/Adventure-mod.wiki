# Misiones
## Ecos del Pasado (100 PX)
### Descripción
_He recibido una carta de Kar sobre unas antiguas ruinas enanas cerca de las Lanzas de Piedra. Eso está demasiado cerca de las tormentas... Espero que merezca la pena. Aunque conociéndolo, probablemente me esté metiendo en un lío. Otra vez._
### Pasos de la misión:
1. Habla con Kar.
2. Investiga las ruinas.
3. Encuentra una salida.
4. Adéntrate en la cristalización.
### Guía para el desarrollador:
#### Habla con Kar
- Ubicación: Campamento improvisado en la entrada de unas ruinas, en las montañas conocidas como Lanzas de Piedra.
Ambientación: Clima nublado y ventoso, con relámpagos ocasionales en la lejanía. Rocas escarpadas, vegetación seca, carpas deterioradas y una fogata humeante. Hay cajas de suministros, herramientas de excavación y dos o tres NPCs sin nombre que ignoran al jugador.
- Evento: Al acercarse, se activa un diálogo automático con Kar, un hombre curtido, con armadura ligera y expresión tensa.
El tono de Kar debe ser forzadamente amigable. Durante la conversación, menciona haber encontrado una entrada a las ruinas enanas de Drak-Nar, y hace referencia al pasado que comparte con Darek. El diálogo incluye líneas como:
> "No esperaba verte tan pronto, viejo amigo... Pero ya que estás aquí, quizás puedas echar un vistazo primero. No hemos terminado de despejar el camino."

***

2. Investiga las ruinas
- Ubicación: Interiores colapsados de Drak-Nar.
- Ambientación: Arquitectura enana con arcos de piedra, columnas derruidas, estatuas de guerreros con barbas quebradas. Hay polvo flotando en el aire y sonidos metálicos lejanos (ecos de maquinaria antigua).
- Evento: El jugador avanza solo. No hay enemigos, pero sí pequeños sobresaltos ambientales: una puerta que se cierra sola, una pared que se resquebraja, rocas que caen cerca.Se pueden incluir puntos de interés opcionales (inscripciones antiguas, esqueletos, herramientas oxidadas). En el fondo de una sala amplia, el jugador encuentra una galería recién despejada, con luz tenue. 
- Diálogo interno (opcional):
> "Algo no me huele bien... Esto no parece una simple exploración. ¿Por qué Kar me envió solo?"
- Avance de misión: Al cruzar cierto umbral o llegar a la cámara grande, se activa una secuencia narrativa. 

***

3. Encuentra una salida
- Evento narrativo (cinemática o scripted): Darek entra en una cámara más amplia. Kar y dos mercenarios aparecen por una galería superior. Kar revela la traición. Dice algo como:
> "Sabía que vendrías. Eres persistente... Pero no lo bastante como para salir de aquí con vida."
- Se activa una trampa: el suelo cede, una explosión de piedras separa al jugador del resto, y Darek cae a un nivel inferior.
- Ambientación: Zona más oscura y cerrada. Restos de esculturas rotas, muros carcomidos, estructuras inestables. Solo hay una fuente de luz tenue a lo lejos: un resplandor púrpura y verde que se filtra entre las rocas.
- Exploración: El jugador debe avanzar entre escombros, pasando por pasadizos estrechos, hasta encontrar una cámara oculta donde sobresale un enorme cristal verde palpitante del suelo.
- Avance de misión: Al acercarse al cristal, la misión avanza.

4. Adéntrate en la cristalización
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

## Un viejo amigo (150 PX)
### Descripción:
_Ese maldito Kar me las va a pagar, pero ahora mismo hay algo más urgente. Este cristal no deja de latir en mi pecho… Siento su energía recorriéndome por dentro. Necesito respuestas, y rápido. Hace años que no veo a Eron, pero si alguien puede explicarme qué me está ocurriendo, es él. Espero que siga vivo… y que no me cierre la puerta en la cara._
### Pasos de la misión:
1. Encuentra la torre.
2. Defiende la torre.
3. Habla con Eron.

## Guía para el desarrollador:
1. Encuentra la torre
- Ubicación: La Torre de Eron se encuentra al borde de una meseta elevada, rodeada de riscos, árboles marchitos y niebla espesa. La zona debe parecer aislada y ligeramente hostil, con el ambiente cambiando gradualmente a medida que el jugador se acerca.
- Ambientación progresiva: Al salir de las ruinas, se inicia una transición climática: el cielo se oscurece, aparecen nubes densas y comienza a caer una llovizna ligera. Pequeñas grietas cristalinas de color negro empiezan a aparecer en el terreno. A medida que el jugador se acerca a la torre, se notan cambios en la vegetación: hojas apagadas, raíces deformadas, y cristales morados creciendo entre los árboles.
- Trigger narrativo: Al llegar a la entrada de la torre, se activa un evento ambiental:
   - Un temblor leve sacude el terreno.
   - Una grieta en el suelo se abre y emite un resplandor verde intermitente.
   - Se escuchan chillidos distorsionados desde la grieta.
- Diseño de entorno: La torre debe ser alta, con una arquitectura de piedra antigua, ventanas con vidrios rotos y una pequeña escalinata de acceso. En el interior se verá luz tenue desde las rendijas.
2. Defiende la torre
- Evento: Justo cuando el jugador se aproxima a tocar la puerta de la torre, la grieta cercana explota, liberando criaturas cristalinas (Seran zombies/equeletos con bloques de amatista y partes de armadura) deformadas (entre 3 y 5). Estas criaturas deben parecer artificiales, como si hubieran sido formadas de roca, metal y cristal (verdes y moradas), y deben emitir zumbidos mágicos al acercarse.
- Combate: El combate no debe ser extremadamente difícil, pero debe obligar al jugador a moverse, esquivar y tener cuidado con el entorno (puede haber rocas que caen, grietas nuevas que se abren, etc.). La torre misma también debe reaccionar: un escudo arcano tenue parpadea en sus muros al recibir impactos de las criaturas.
- Trigger: Al eliminar a todas las criaturas, el campo se silencia, y la puerta de la torre se abre lentamente con un crujido. Un NPC anciano con túnica gris aparece en la entrada: Eron.
3. Habla con Eron”
- Escena dialogada: El jugador entra a la torre. El interior es cálido, repleto de libros, frascos, herramientas mágicas y mapas colgados en las paredes. Eron se muestra sorprendido, preocupado y un poco aliviado al ver a Darek, aunque le regaña por haber tardado tanto. Durante el diálogo, Darek le muestra el cristal. Eron se inquieta y empieza a examinarlo con magia. Su tono cambia a gravedad inmediata.
- Diálogo esencial: Eron dice frases como:
> "¿De dónde has sacado esto, Darek? Esto no es un simple cristal. Está vivo."

> "Estos patrones... esta resonancia… Está conectada a algo mucho más antiguo de lo que imaginaba."

> "Has traído algo muy peligroso contigo. No para ti… sino para todos."
- Cierre de misión: Eron propone investigar el cristal más a fondo, pero antes deberán sellar el brote que ha emergido cerca. Aparece un nuevo marcador de misión que inicia el Acto 1.

### Detalles adicionales para desarrollo:
Eron debe tener líneas grabadas o texto con expresividad profunda: mezcla de sabiduría, temor y urgencia. El interior de la torre se convierte en un hub seguro, que podrá ser visitado en el futuro para otras misiones. La presencia de los cristales negros/morados en el entorno implica que esta corrupción no es local, sino parte de una red que se expande. El cristal del jugador emite pulsos más fuertes durante los momentos clave (como cuando Eron lo examina).

## Fragmentos de lo Oculto (75 PX)
### Descripción:
_Kar me traicionó… pero no huyó sin dejar huellas. Hay restos de campamento hacia el sur, y pienso seguir su rastro antes de que desaparezca del mapa._
### Pasos de la misión:
1. Localiza el campamento.
2. Revisa los objetos abandonados.
3. Explora el segundo campamento.
4. Defiéndete del ataque.
5. Encuentra la nota de Kar.
### Guía para el desarrollador:
1. Localiza el campamento
- Tras el prólogo, el jugador comienza en una zona boscosa al borde de las Lanzas de Piedra. Una pista en el diario de Darek marca que Kar huyó hacia el sur, en dirección a Cátedra. Debe seguir un camino señalizado con antorchas apagadas y pequeños restos (trozos de tela, huellas en el barro, una taza rota).
- Diseño del entorno: Zona rocosa con árboles dispersos. El primer campamento está destruido: la fogata apagada, mochilas tiradas, un pequeño pergamino rasgado (no legible). Hay un banco de trabajo y una mesa con mapas (decorativos). Se incluye un texto legible: 
> “Demasiado cerca. Debo moverme antes de que me encuentren.”
2. Revisa los objetos abandonados
- El jugador debe interactuar con el contenido del cofre. Hay herramientas rotas, algo de comida y una pieza de armadura con cristales morados incrustados (decorativo). Trigger de avance: al inspeccionar el cofre, se activa una entrada de diario que sugiere que Kar se movió hacia un segundo punto más seguro.
3. Explora el segundo campamento
- Más adelante, el jugador encuentra otro campamento en un pequeño claro entre árboles. Aquí el ambiente es más denso y opresivo, con sonidos ambientales más oscuros y una luz tenue. Cristales morados han comenzado a crecer en la corteza de algunos árboles cercanos.
- Diseño del entorno: La tienda está cerrada, pero al interactuar con ella, se rompe y libera enemigos. Se utilizan zombies con armadura parcial y partículas moradas para simular la corrupción. En el interior de la tienda hay una nota intacta de Kar.
4. Defiéndete del ataque
- Cuando el jugador interactúa con la tienda o el cofre, se activa el ataque. Aparecen 3 enemigos: 2 zombies y 1 esqueleto con arco (todos decorados como si portaran los restos del campamento y cristalización parcial).
- Trigger de combate: al abrir el cofre o acercarse demasiado a la tienda.
5. Encuentra las notas de Kar
Las cartas se encuentra en un cofre de madera al lado del saco de dormir. La nota de Kar no menciona a Darek directamente, pero habla de “entregar documentos a un tal Senn” en la ciudad de Cátedra.
- Texto de la nota (mas o menos):
> "Los enanos no sabían lo que tenían escondido. Senn pagará bien por esta información, si llego antes de que me alcancen."
- Trigger final: al recoger la nota, se completa la misión y se desbloquea la siguiente, que guía al jugador a Cátedra.

## Entre cúpulas y secretos (75 PX)
### Descripción visible para el jugador:
_Kar mencionó a un tal Senn en su nota. Dicen que vive en Cátedra, la ciudad sagrada. Quizás allí encuentre respuestas… o más preguntas._
### Pasos de la misión:
1. Llega a Cátedra.
2. Reúne información sobre Senn.
3. Encuentra una forma de entrar a su estudio.
4. Habla con Senn.
### Guía para el desarrollador:
1. “Llega a Cátedra”
- Entorno: Cátedra debe representar una ciudad de conocimiento y fe. Construcciones de piedra blanca, vitrales, campanas lejanas. El distrito exterior está lleno de peregrinos, monjes y comerciantes. En el centro, el Templo del Equilibrio da acceso al distrito académico, donde vive Senn.
- Evento inicial: Al entrar, se puede activar un efecto ambiental: cambio de música, diálogo interno de Darek como "No venía aquí desde la guerra... Nada ha cambiado, y sin embargo todo se siente distinto.”
2. “Reúne información sobre Senn” (Esto se modificará, seguramente)
- El jugador debe hablar con al menos dos NPC clave para avanzar:
   - Monje del templo: “El Maestro Senn rara vez se deja ver. Pasa días encerrado en su observatorio, al norte del templo.”
   - Aprendiz nervioso: “Vi algo extraño anoche. Alguien se coló en el observatorio... por los tejados.”
   - Guardia del claustro: “Sin credenciales no entras en el distrito alto. Lo siento.”
- Objetivo: Dar al jugador el contexto necesario para que entienda que no podrá entrar legalmente. Esto desbloquea la siguiente etapa de exploración.
- Trigger de avance: Al recibir dos pistas clave, se marca una zona lateral del templo donde comienza el parkour.
3. “Encuentra una forma de entrar a su estudio”
- Aquí se presenta una sección de jugabilidad activa:
   - Inicio: tras los establos y talleres laterales del templo, hay una carroza destruida que permite subir a los tejados.
   - Parkour: el jugador debe saltar entre tejados, repisas, cuerdas y balcones. La ruta termina en una cúpula lateral con una ventana rota.
- Detalles ambientales: cuervos, campanas, vistas al gran vitral del templo. Debe sentirse como una zona secreta y prohibida.
- Diseño del estudio: Interior polvoriento, con una gran esfera arcana flotando, cristales azules y verdes en vitrinas, libros flotando, planos, herramientas mágicas.
- Evento: Mientras explora, se activa una defensa automática del estudio: 2–3 enemigos (esqueletos con armaduras encantadas y partículas lilas). Deben representar un sistema mágico antiguo. Tras el combate, Darek empieza a revisar documentos sobre anomalías cristalinas… hasta que lo interrumpen.
4. “Habla con Senn”
Evento o diálogo controlado:
- Senn aparece en la puerta, acompañado por una aprendiza armada. Lanza un hechizo que apaga los sistemas defensivos.
- Diálogo clave (guia de dialogo):

> Senn (alerta): “¿Cómo entraste aquí?”

> Darek: “Te mencionaron en una carta. Sobre Drak-Nar, y un cristal.”

> Senn (más calmado): “¿Cristal? ¿Dónde está?”

> Darek: “Dentro de mí.”

> Senn (pausa): “…Necesito mostrarte algo. Pero primero, necesito tu ayuda.”

- Resultado: Senn le pide ayuda para encontrar a sus aprendices desaparecidos en las criptas de Cátedra. Darek acepta a cambio de respuestas.

# Historias secundarias
texto

# Misiones terciarias (tareas, cazas...)
texto

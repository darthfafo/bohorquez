# Bohórquez — El Inca del Tucumán
## Propuesta del primer nivel: «Cádiz, 1620»

Para jugar, abrí `index.html` desde un servidor local (por ejemplo, `python3 -m http.server 8137` en esta carpeta) y entrá a http://localhost:8137.

---

### Concepto
Aventura 3D de exploración al estilo Nintendo DS: dos pantallas, render interno de 256×192 escalado en píxeles, low-poly, texturas pixeladas y niebla. Las referencias del guion son Pokémon, Undertale y Chubut 1865. No hay combate. El jugador habla, hace mandados, toma decisiones morales y administra su **reputación**.

- **Una sola pantalla:** el mundo en 3D, con cámara en tercera persona a 3/4 y diálogos en cuadro de pergamino. Arriba, pestañas **Controles · Mapa · Objetivos · Inventario**; en la esquina, un minimapa redondo, la barra de fama y el objetivo actual.
- **Mapa general:** las zonas de Cádiz se desbloquean al recorrerlas, cada una con su descripción.
- **Forma de Cádiz:** una península, como en las vistas de época: la bahía al norte, el océano al sur y en la punta (con huertas y el castillo de Santa Catalina), y al oeste la Puerta de Tierra y el istmo que va a la Isla de León.
- **El puerto:** además de la plaza, el muelle y la galeona, están el barrio de Santa María (iglesia de Santa Cruz, botica, pozo, lavanderas) y la playa de La Caleta (barcas, pescadores, castillo de Santa Catalina). Se puede entrar a la taberna, el colegio, la casa de Doña Remedios, el almacén, la iglesia y la botica; de noche solo quedan abiertas la taberna y la casa de Remedios. La vista «El viaje» muestra la ruta hasta Tucumán y se va abriendo capítulo a capítulo.
- **Placa de capítulo** al estilo de las campañas de Age of Empires II: un mapa de época de fondo, texto de contexto y las habilidades de Pedro.
- **Objetivo permanente:** «Siempre: cuida tu fama», como el «Juana debe sobrevivir» del Age.

### Historia del capítulo
Pedro Chamijo tiene 18 años y es huérfano, nacido en Arabal (Granada). Vive en un callejón del puerto de Cádiz, de donde salen las flotas a las Indias. Los jesuitas le enseñaron algunas letras antes de que se escapara del colegio. El capítulo termina cuando Pedro se cuela como polizón en la galeona de la flota de Tierra Firme rumbo a Portobelo. Eso enlaza con el Capítulo 2, la travesía, y después con el cruce del istmo.

### Estructura (cumple el arco «Vida en Cádiz» del guion)
| # | Objetivo | Misión del guion | Mecánica |
|---|----------|------------------|----------|
| 1 | **Conseguir algo para comer** | «Afanar para comer» | Elección: robarle pan a Catalina cuando se distrae chismeando (sigilo por tiempos; si te ve, −10 de reputación) **o** ganárselo llevándole agua a Doña Remedios (+15). |
| 2 | **Aprender a leer** | «Educación jesuita» / «Aprender a leer sobre crónicas de América» | El padre Jerónimo perdió 3 hojas de una crónica de Indias que el viento esparció por la ciudad: una en el laberinto de fardos del almacén, otra entre las barcas de La Caleta y otra junto a un altar de la iglesia. No se marcan en el mapa: hay que preguntarle a la gente. Hay que encontrarlas, y al aprender a leer se leen: el oro de las islas, el Cuzco del «hijo del Sol», el cerro de plata de Potosí. Aquí nace la idea de «hacer la América». |
| 3 | **Ayudar en el muelle** | «Ganarse el favor de los trabajadores del puerto» | Puzzle de empujar 3 cajas hasta las marcas de tiza (estilo sokoban, se puede reiniciar). |
| 4 | **Ganarse la confianza del puerto** | Sistema de reputación | El capataz solo te confía el manifiesto con reputación ≥ 40. |
| 5 | **Leer el manifiesto** | Saber leer abre puertas | Solo si Pedro sabe leer descubre la barrica nº 7 vacía y que la galeona zarpa esa noche. |
| 6 | **Colarse en la galeona** | «Colarse en un barco» | Cae la noche. El alguacil hace la ronda con su farol y un cono de visión, y las pilas de cajas tapan la vista. Si te ve, te echa a la plaza. Alternativa: sobornarlo. |

**Encargo opcional, «La bolsa del ancla»:** una bolsa tirada en un callejón. Se la podés devolver al marinero Bernal (+10 de reputación y un consejo) o quedártela. Con ese dinero podés comprar el pan o sobornar al alguacil. Es la primera decisión de «pícaro» de Pedro.

### Reputación
La barra va de 0 a 100 y arranca en 20. Las acciones honradas la suben; que te vean robar o sobornar la baja. En este capítulo funciona como llave: se necesita 40 para que el capataz confíe. Más adelante debería dividirse en **reputación entre españoles** y **reputación entre indígenas**, que es el conflicto central del final en Tucumán.

### Personajes del nivel
Pedro Chamijo · Padre Jerónimo (jesuita) · Catalina, panadera · Vecina chismosa · Pescadero · Mateo, capataz del muelle · Bernal, marinero viejo (habla de Portobelo, el istmo y el Paitití) · Doña Remedios · niños jugando a las cinco piedras · marinero de guardia (sin licencia de la Casa de Contratación no se sube) · alguacil del muelle.

### Pantalla final
Resume las decisiones del jugador: cómo consiguió el pan, qué hizo con la bolsa, si se coló o sobornó, y la reputación final.

### Notas históricas usadas (del guion y los resúmenes de Piossek y Lorandi)
- Pedro Chamijo, nacido en Arabal (Granada), en los muelles de Cádiz hacia 1620, a los 18 años.
- Pobreza del «pobre blanco», vagabundaje e instrucción con los jesuitas, porque saber leer era la «llave maestra».
- Flota de Tierra Firme → Portobelo → istmo de Panamá → Lima: es el arco siguiente del guion.
- El Paitití aparece en boca de un marinero, como semilla de la estafa de 1630 al virrey Chinchón.
- Banderas y velas con la cruz de Borgoña.

**Encargos secundarios:** el agua de Doña Remedios, la bolsa del ancla, el aceite del boticario (paga en maravedís honrados, que sirven para comprar pan, dar limosna o sobornar) y la limosna al mendigo.

### Pendiente / próximos pasos
- **Arte:** reemplazar los modelos de cubos por el diseño definitivo de Pedro y del resto. Hace falta la imagen o referencia del personaje: la carpeta de Drive no estaba accesible.
- **Audio:** música chiptune; hoy solo hay blips.
- **Textos:** revisar el registro de época de los diálogos (hoy es un castellano peninsular neutro).
- **Plataformas:** controles táctiles y mando para jugar en tablet o celular.
- **Capítulo 2 (la travesía):** el barco por pisos con NPCs y encargos (mover cajas, cocinar) y el descubrimiento de a dónde va el barco.

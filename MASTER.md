# MASTER — Festival Regional del Guiso (La Escondida, Chaco)

## Qué es este proyecto
Sitio web de una sola página (`index.html` + `styles/main.css` + `scripts/main.js`) para el Festival Regional del Guiso, evento anual gastronómico en la Colonia/Paraje Km 548, La Escondida, Chaco. La web sirve para difundir el evento y canalizar inscripciones (cocineros, emprendedores, sponsors, etc.) vía Google Forms, eTickets y WhatsApp.

Actualmente el sitio publicado corresponde a la **3° edición** (agosto 2024). El objetivo activo es remasterizarlo para la **4° edición** (2026), manteniendo el mismo esqueleto técnico y actualizando contenido, fechas, links y contactos.

## Datos generales del evento

- **Ubicación:** Colonia / Paraje Km 548, La Escondida, Chaco. Coordenadas usadas en el mapa embebido: `-27.094151290611347, -59.42381363112523`.
- **Intendente de La Escondida:** Alfredo Caballero (contador, técnico en administración de empresas), electo 2023 por el NEPAR.
- **Organizan / apoyan:** Municipio de La Escondida, Intendencia Alfredo Caballero, Turismo Chaco, Gobierno del Chaco.
- **Historial:**
  - 1° edición (2023): 23 cocineros participantes.
  - 3° edición: 16 de agosto de 2025, ~56 cocineros, ~5.000 asistentes, presencia del gobernador Leandro Zdero, sumó cicloturismo.
  - 4° edición (2026): en organización. Cierre de inscripciones a la competencia gastronómica: **9 de agosto**. Fecha del festival: **15 y 16 de agosto**, con dos jornadas y sedes distintas: 15/8 = Día de la Destreza Criolla en la cancha de balastro; 16/8 (domingo) = Competencia Gastronómica y Festival en el Paraje Kilómetro 548, jornada central con acceso libre y gratuito. Hora: a confirmar. Actividades confirmadas por la portada oficial: show en vivo, feria de emprendedores, patio gastronómico, 3 categorías compitiendo por el mejor guiso. Esperan superar los 7.000 asistentes de la edición anterior. Hay "ollas populares" solidarias (cualquiera puede llevar su olla y cocinar gratis para compartir) y familias de la zona ofrecen hospedaje a visitantes de otras localidades. Fuente: nota de Radio Facundo Quiroga (28/07/2026) con declaraciones del intendente Alfredo Caballero.

## Contactos confirmados (4° edición, competencia gastronómica por franja etaria)

| Categoría | WhatsApp |
|---|---|
| 7 a 12 años | 3624255712 |
| 13 a 17 años | 3625484356 |
| 18 años y más | 3625524942 |

Fuente: flyer oficial publicado por Humberto (DrGallo) Maidana en Facebook, 28/07/2026.

## Estructura técnica del sitio (actualizada 30/07 — 4° edición)

- `index.html` — página única con secciones: Hero (imagen de portada 2026 a ancho completo, sin texto HTML encima), Categorías de participación (3 tarjetas por franja etaria con link directo a WhatsApp y teléfono alternativo, título único "Participá en el concurso con tu receta"), Info del evento (fecha/lugar/hora + mapa embebido + aclaración 15 vs 16 de agosto + dato de +7.000 asistentes), Ollas Populares (espíritu solidario + cita del intendente), Hospedaje (familias que ofrecen alojamiento + CTA WhatsApp), Edición anterior (3 fotos destacadas + ranking de ganadores del 3er festival), Galería (4 fotos + botón a Drive con el resto del banco), Footer con logos de sponsors. La sección de sorteos quedó comentada/quitada hasta tener la imagen 2026.
- `styles/main.css` — todos los estilos, mobile responsive con breakpoints en 768px y 480px. El hero ya no usa overlay ni background-image con parallax: es un `<img>` de ancho completo (`.hero-image`) más un CTA debajo (`.hero-cta`).
- `scripts/main.js` — scroll suave, animaciones on-scroll, efecto hover en galería. El código de parallax que apuntaba a `.hero-background` quedó inofensivo (esa clase ya no existe en el HTML, el script la busca con `querySelector` y no hace nada si no la encuentra).
- `img/` — banners, tarjetas de categoría, logos de sponsors (footer), `portada-4to-festival-2026.jpg` (portada oficial de la 4° edición), y `img/evento anterior/` (banco de 167 fotos oficiales del 3er festival). Solo se usan 3 fotos destacadas + 4 en la galería; el resto de las fotos se enlaza vía botón "Ver todas las fotos" al Drive de Fabricio: https://drive.google.com/drive/folders/1ysn-g36RT_QqBwUIuwq46_lz7Yjm7ua7
- Google Analytics (gtag) ya integrado con ID `G-3FFZS4XM9L`.
- Botón flotante de WhatsApp genérico apunta a un número de consultas generales (5493624215097) — no confundir con los 3 números por franja etaria de la competencia. Texto actualizado a "4°", número sin confirmar todavía.

Las categorías viejas de la 3° edición (contribución general, emprendedores locales/externos, auspiciantes, sponsor con links a Google Forms/eTickets) **fueron reemplazadas** por las 3 categorías de edad de la competencia de guiso, cada una con su propio WhatsApp (formato `wa.me/549` + número local a 10 dígitos).

## Cómo trabajamos este proyecto

1. **Información primero, sitio después.** Antes de tocar el HTML/CSS, se busca y confirma la info actualizada (fechas, precios, contactos, novedades) vía búsqueda web y material que Fabricio comparte (capturas, flyers, posts).
2. **No se inventan datos.** Si un dato no está confirmado (ej. fecha del evento, si cambian las categorías de inscripción), se deja marcado como "a confirmar" en vez de asumir o repetir el dato de la edición anterior.
3. **Cambios incrementales.** Se actualiza lo que ya está confirmado sin romper la estructura existente, y se van sumando cambios a medida que Fabricio aporta más datos (precios, fotos nuevas, decisión sobre categorías, fecha del evento).
4. **Registro en TASKS.md.** Todo pendiente y todo lo ya resuelto se anota ahí, para no perder el hilo entre sesiones.
5. **Entrega:** los archivos finales viven directamente en esta carpeta (`FestivalDelGuiso/`), no en el scratchpad — Fabricio puede abrir `index.html` en cualquier momento para ver el estado actual.

## Pendientes de decisión (le corresponden a Fabricio)

- Hora exacta del festival (fecha ya confirmada: 15 y 16 de agosto).
- Imagen/lista de sorteos y premios 2026 (sección quitada del HTML hasta tenerla).
- Fotos nuevas para la galería, o confirmar si se mantienen las de la edición anterior.
- Vigencia del número de WhatsApp flotante genérico y del footer de sponsors (`img/footer.png`).
- Si conviene sumar secciones propias para las nuevas actividades (show en vivo, feria de emprendedores, patio gastronómico) más allá de lo que ya muestra la imagen de portada.

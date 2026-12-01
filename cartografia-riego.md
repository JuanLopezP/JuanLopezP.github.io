---
title: "Cartografía de sectores de riego"
layout: single
permalink: /cartografia-riego/
author_profile: false
toc: true
toc_label: "En esta página"
toc_sticky: true
header:
  overlay_image: /assets/images/cartografia-riego/mapa-sectores.jpg
  overlay_filter: 0.6
  overlay_color: "#0d1117"
---

Mapa privado en Google My Maps con la posición GPS de cada llave de riego y los sectores de la viña dibujados sobre el terreno, para encontrar las llaves en segundos y ajustar el tiempo de riego al tamaño real de cada zona.

---

## Objetivo

Desde pequeño he acompañado a mi padre y a mis abuelos a cambiar el riego de los pozos y, muchas veces, acabábamos dando vueltas para encontrar la llave perdida entre tantos hilos. Mis abuelos siempre decían (y aún dicen): "era por aquí, al hilo veintitantos desde el principio de la viña". El problema es que ese "hilo veintitantos" podía ser uno de entre nueve posibles, así que la búsqueda se convertía en toda una aventura.

El objetivo era dejar de depender de la memoria: marcar con GPS tanto los sectores como las llaves, e incluso si están abiertas o cerradas, para que cualquiera pueda manejar el riego con solo tener el mapa.

## El problema

Normalmente no hay agua suficiente para regar toda la viña de golpe, así que se divide en sectores para repartirla. Si se planifica desde cero no hay problema, pero con el paso de los años aparecen las complicaciones:

- Las llaves de los sectores están repartidas por toda la viña.
- Se tapan con tierra al trabajar el campo.
- Los cilindros que las protegen se oxidan o se rompen.
- Las señales en los postes desaparecen entre la vegetación.

## La herramienta: Google My Maps

<div class="notice--info">
<strong>¿Por qué Google My Maps?</strong> Permite crear un mapa propio y privado, marcar con el móvil la posición exacta de cada punto y dibujar polígonos que calculan automáticamente su superficie.
</div>

Con My Maps hice dos cosas:

- **Marcar las llaves**: desde el móvil, en el propio campo, guardo la posición exacta de cada llave junto con una foto.
- **Dibujar los sectores**: cada sector se dibuja como un polígono sobre la imagen de satélite, y la herramienta calcula su superficie en hectáreas.

Con la superficie de cada sector se puede estimar el número de plantas, los litros que caen a través de los goteros y, con eso, ajustar el tiempo de riego según el tamaño real de cada zona.

## Implementación

### Llaves localizadas con GPS

<div class="project-img-text">
  <div class="project-img-text__img">
    <img src="/assets/images/cartografia-riego/llave-pata-app.jpg" alt="Ficha de una llave de riego en la app de Google Maps con la foto anotada">
  </div>
  <div class="project-img-text__text">
    <p>Cada llave tiene su propio punto en el mapa, dentro de la capa de <strong>Riego</strong>. Al abrirlo desde el móvil aparece su ficha con una foto del sitio, con anotaciones encima para identificar a simple vista qué es cada cosa.</p>
    <p>Desde la misma ficha, el botón <strong>Cómo llegar</strong> lleva directamente hasta la llave, aunque esté tapada con tierra o haya desaparecido la señal del poste.</p>
  </div>
</div>

<div class="project-img-text project-img-text--reversed">
  <div class="project-img-text__img">
    <img src="/assets/images/cartografia-riego/sector-app.jpg" alt="Ficha de la llave de un sector con la posición de abierto y cerrado marcada en la foto">
  </div>
  <div class="project-img-text__text">
    <p>En las llaves de sector, la foto indica también la <strong>posición de abierto y de cerrado</strong>. Así no hace falta recordar hacia dónde se gira cada una: basta con mirar la ficha antes de abrir o cerrar.</p>
  </div>
</div>

<figure class="project-figure">
  <img src="/assets/images/cartografia-riego/mapa-llave.jpg" alt="Vista de satélite en My Maps con el marcador de una llave y su foto">
  <figcaption>Vista del mapa en el ordenador: el marcador de la llave sobre la imagen de satélite, con su foto asociada.</figcaption>
</figure>

### Sectores dibujados sobre el terreno

<figure class="project-figure">
  <img src="/assets/images/cartografia-riego/mapa-sectores.jpg" alt="Sectores de riego dibujados como polígonos de colores en My Maps">
  <figcaption>Cada sector tiene su color y su marcador. Al seleccionar uno, My Maps muestra su superficie y su perímetro (en este ejemplo, 1,74 ha y 587 m).</figcaption>
</figure>

---

## Resultados

Durante el verano completé esta tarea en algunas de las tierras, y ahora nos permite llevar un control mucho más claro de los recursos hídricos:

- **Localizar las llaves en segundos**, con menos vueltas por la viña.
- **Optimizar tiempos y recursos**, ajustando el riego al tamaño real de cada sector para conseguir la máxima producción con el agua justa y necesaria.
- **Que cualquiera pueda manejar el riego** con solo tener el mapa, sin depender de quien recuerda dónde está cada llave.

## Publicación original

El proyecto se publicó originalmente en LinkedIn.

<a href="https://www.linkedin.com/posts/juanlopezpuebla_publicaci%C3%B3n-sobre-mymaps-los-veranos-ugcPost-7376737147875307520-_OQA/" class="btn btn--primary" target="_blank" rel="noopener noreferrer">Ver publicación en LinkedIn</a>

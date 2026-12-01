---
title: "Sistema eléctrico y domótico del sótano"
layout: single
permalink: /sotano/
author_profile: false
toc: true
toc_label: "En esta página"
toc_sticky: true
header:
  overlay_image: /assets/images/sotano/hero.jpg
  overlay_filter: 0.6
  overlay_color: "#0d1117"
---

Instalación eléctrica completa del sótano-garaje de una vivienda unifamiliar, desde el diseño del cuadro de distribución hasta la domótica: el termo, la calefacción y la bomba de achique se controlan con relés inteligentes.

---

## Objetivo

Diseñar y montar una instalación eléctrica segura, ampliable y preparada para la domótica. Además de cubrir las necesidades del día a día (iluminación, enchufes y equipos de mayor consumo), quería dejar la base lista para medir y automatizar el consumo de energía sin tener que rehacer nada más adelante.

## Alcance

- **Iluminación**: tres sectores independientes, cada uno con tres tubos LED de 1,5 m, y dos tubos más en la entrada que se encienden solos con sensores de presencia (PIR).
- **Enchufes**: tomas de uso general repartidas por las zonas de trabajo.
- **Cuadro de fuerza**: un subcuadro propio, alimentado con cable de 6 mm² desde el cuadro general, con una protección independiente para cada equipo de mayor consumo: lavadora, calefacción, termo eléctrico (2 kW) y descalcificador.
- **Domótica**: un relé eWeLink Basic enciende el termo a través de un contactor Schneider, un Shelly 1PM Gen 4 controla la calefacción y mide su consumo, y un segundo Shelly del mismo modelo, en otra caja, da corriente a la bomba de achique solo cuando se prevé lluvia.
- **Bomba de achique**: toma estanca IP44 conectada al circuito de enchufes del garaje.

## Arquitectura del sistema

Todo parte del cuadro principal de la vivienda, donde el garaje tiene tres magnetotérmicos propios:

- **Iluminación garaje**: alimenta todas las luces del sótano.
- **Enchufes garaje**: alimenta los enchufes de uso general y la bomba de achique.
- **Fuerza garaje**: alimenta el subcuadro de fuerza, donde están la lavadora, la calefacción, el termo y el descalcificador.

La línea de fuerza baja al sótano con cable de **6 mm²**, protegida por un magnetotérmico de **20 A** y un diferencial de **30 mA** propios. Así, si hay un fallo en alguno de esos equipos, solo se desconecta el subcuadro y el resto de la casa sigue con luz.

### Distribución de iluminación

| Sector | Zona | Cómo se enciende |
|--------|------|----------------|
| 1 — Escalera | Zona junto a la escalera | Conmutada: desde arriba y desde abajo de la escalera |
| 2 — Centro | Zona central del garaje | Interruptor en la escalera |
| 3 — Fondo | Fondo del garaje | Conmutada: desde la escalera y desde el fondo |
| Entrada | Escalera y portada, por dentro y por fuera | Automática, con dos sensores PIR |

Los interruptores de los tres sectores están juntos al pie de la escalera, y el primer sector también se puede encender desde arriba. Además, la entrada tiene dos tubos LED extra con un sensor PIR por dentro y otro por fuera, de modo que la luz se enciende sola tanto si bajas por la escalera como si entras por la portada.

### Cuadro de fuerza

| Protección | Calibre | Qué protege |
|------------|---------|----------------|
| Magnetotérmico curva C | 16 A | Termo eléctrico |
| Contactor Schneider | — | Enciende y apaga el termo según la orden del relé eWeLink |
| Magnetotérmico | 10 A | Calefacción (controlada por el Shelly) |
| Magnetotérmico | 10 A | Descalcificador |
| Magnetotérmico | 10 A | Lavadora |

## Implementación

### Cuadro eléctrico de fuerza

<div class="project-img-text">
  <div class="project-img-text__img">
    <img src="/assets/images/sotano/CuadroVacio.JPG" alt="Caja del cuadro vacía antes de instalar">
  </div>
  <div class="project-img-text__text">
    <p>Empecé con una caja de 7 módulos, a propósito más grande de lo que hacía falta en ese momento. Desde el principio tenía pensado añadir relés inteligentes y quería poder hacerlo sin cambiar la caja. Esa previsión fue clave cuando llegó el momento de montar los relés y el contactor.</p>
    <p>Los cables de 6 mm² llegan directamente desde el cuadro principal. Antes de colocar ningún componente, planifiqué por dónde iría cada cable dentro de la caja para evitar cruces y que fuera fácil trabajar en ella más adelante.</p>
  </div>
</div>

<div class="project-img-text project-img-text--reversed">
  <div class="project-img-text__img">
    <img src="/assets/images/sotano/CuadroSuperiorEnProceso.JPG" alt="Parte superior del cuadro durante el montaje">
  </div>
  <div class="project-img-text__text">
    <p>Para el cableado interior usé <strong>punteras crimpadas</strong> (ferrules) en las puntas de los cables. Es una técnica habitual en cuadros industriales: el cable queda bien sujeto en el borne y el contacto es limpio y duradero. Ya las había usado al cablear los robots del equipo de robótica, así que el proceso me resultó cómodo.</p>
    <p>Primero monté los puentes de la parte superior, que reparten la alimentación de la línea de 6 mm² entre todos los aparatos del cuadro.</p>
  </div>
</div>

<div class="project-img-text">
  <div class="project-img-text__img">
    <img src="/assets/images/sotano/Crimpado.JPG" alt="Detalle del crimpado de punteras">
  </div>
  <div class="project-img-text__text">
    <p>Detalle de las punteras en los cables de salida. Cada cable queda bien rematado e identificado, lo que facilita cualquier reparación o ampliación. Una instalación ordenada desde el principio evita sorpresas después.</p>
  </div>
</div>

<div class="project-img-text project-img-text--reversed">
  <div class="project-img-text__img">
    <img src="/assets/images/sotano/CuadroSuperiorTerminado.JPG" alt="Parte superior del cuadro terminada">
  </div>
  <div class="project-img-text__text">
    <p>Con la parte superior terminada, cada magnetotérmico queda conectado a su circuito. En un lateral se ve el <strong>contactor Schneider</strong>: el relé eWeLink Basic no enciende el termo directamente, sino que da la orden al contactor y es este el que soporta la corriente del termo. Así el relé trabaja descargado y dura mucho más.</p>
  </div>
</div>

<figure class="project-figure">
  <img src="/assets/images/sotano/CuadroFuerzaTerminado.JPG" alt="Cuadro de fuerza completamente terminado">
  <figcaption>Cuadro de fuerza terminado y etiquetado, listo para su instalación definitiva.</figcaption>
</figure>

---

### Integración domótica: relés Shelly y eWeLink

<div class="notice--info">
<strong>¿Por qué el Shelly 1PM Gen 4?</strong> Es uno de los pocos relés de su gama compatible de serie con <strong>Zigbee, Matter y Wi-Fi</strong>. Eso le permite funcionar con prácticamente cualquier sistema domótico sin depender de un hub concreto.
</div>

En la instalación hay dos relés **Shelly 1PM Gen 4**, que además de encender y apagar miden el consumo en tiempo real. El del cuadro de fuerza controla la **calefacción** y el otro, montado en una caja aparte, controla la **bomba de achique**. El **termo** tiene su propio relé, un **eWeLink Basic**, que actúa sobre el contactor Schneider.

Estas son sus funciones:

**Medición en tiempo real:**
- Potencia, tensión y corriente en cada momento.
- Estado de la calefacción y de la bomba: si están funcionando o en reposo.
- Historial de consumo que se puede exportar para analizarlo.

**Automatizaciones:**
1. **Horario del termo**: el relé eWeLink enciende el termo en las horas en las que es más probable que haya excedente de las placas solares. Por ejemplo, el fin de semana se enciende después de comer, porque por la mañana ya se gasta esa energía en lavadoras y otros aparatos. Con una hora y media al día el agua se mantiene caliente de un día para otro.
2. **Home Assistant**: los Shelly de la calefacción y la bomba se conectan directamente a la Wi-Fi, sin pasar por Matter, y se controlan en local desde el servidor de Home Assistant de casa.
3. **Próximos pasos**: la idea es cruzar los datos de consumo con el excedente real de las placas solares y con la previsión meteorológica, para encender cada equipo justo cuando sobra energía solar.

Los Shelly funcionan **en local**, sin depender de servidores en la nube, así que siguen funcionando aunque se caiga internet.

---

### Iluminación

La iluminación está dividida en tres sectores independientes (escalera, centro y fondo), para poder encender solo la zona que se está usando en lugar de todo el sótano. Cada sector tiene **tres tubos LED de 1,5 m**.

**Encendido desde la escalera:** los interruptores de los tres sectores están juntos al pie de la escalera, así que se puede encender cualquier zona sin cruzar el garaje a oscuras. El primer sector, el de la escalera, es conmutado: se enciende desde arriba antes de bajar, para no bajar a oscuras, y se apaga desde abajo.

**Sector del fondo (conmutado):** además del interruptor de la escalera, tiene un conmutador al fondo del garaje. Así se puede encender y apagar desde los dos extremos, sin tener que volver a la escalera para apagar la luz. Los cables que unen los dos conmutadores son de 1,5 mm².

**Entrada, con encendido automático:** la entrada tiene dos tubos LED más, controlados por **dos sensores de presencia PIR**, uno por dentro y otro por fuera. Si bajas por la escalera o entras por la portada, la luz se enciende sola sin tener que pulsar nada, y se apaga cuando deja de detectar movimiento.

Todo el cableado de iluminación va por tubo, con cable de **1,5 mm²**.

---

### Tomas de corriente y bomba de achique

<div class="project-img-text">
  <div class="project-img-text__img">
    <img src="/assets/images/sotano/InterruptorEnchufeYbomba.JPG" alt="Enchufe, interruptor y conexión de la bomba">
  </div>
  <div class="project-img-text__text">
    <p>Los enchufes de uso general están repartidos por las zonas de trabajo, para tener siempre una toma a mano cerca de donde se trabaja. Todos los circuitos de enchufes llevan cable de <strong>2,5 mm²</strong>.</p>
    <p>La <strong>bomba de achique</strong> se alimenta desde el circuito de enchufes del garaje, no desde el subcuadro de fuerza. Se enchufa en una toma estanca <strong>IP44</strong>. Es la típica bomba con boya: arranca sola cuando sube el nivel del agua y se para cuando baja. El Shelly no la enciende directamente, sino que solo le da corriente cuando es probable que llueva, para que no esté conectada todo el año. Lo explico en detalle en el proyecto de la <a href="/bomba-achique/">bomba de achique inteligente</a>.</p>
  </div>
</div>

<div class="project-img-text project-img-text--reversed">
  <div class="project-img-text__img">
    <img src="/assets/images/sotano/BombaGaraje.JPG" alt="Bomba de achique en su posición definitiva">
  </div>
  <div class="project-img-text__text">
    <p>La bomba de achique es sumergible y está en el punto más bajo del sótano. Tiene un interruptor de corte a mano, de forma que para revisarla o trabajar cerca de ella no hace falta ir hasta el cuadro principal.</p>
  </div>
</div>

---

## Problemas encontrados

### Espacio en el cuadro

Al añadir el contactor, que ocupa lo mismo que dos módulos, la caja de 7 módulos se quedó muy justa. Lo resolví recolocando los aparatos y cambiando algunos puentes de cable por peines de conexión, que ocupan menos. Funcionó, pero me dejó una lección clara: **hay que dimensionar el cuadro dejando al menos un 30 % de hueco libre** para futuras ampliaciones.

### Neutro para el relé inteligente

El Shelly 1PM Gen 4 necesita **neutro** para alimentarse, y en muchas instalaciones domésticas no llega a los puntos donde se colocan los interruptores. Como esta instalación era nueva, el neutro sí llegaba al cuadro, pero tuve que planificar cómo llevarlo hasta el Shelly sin afectar al resto del cableado.

### Elección de la protección del termo

Para elegir la protección del termo revisé su ficha técnica. Un termo de 2 kW consume unos **9 A** a 230 V, así que elegí un **magnetotérmico de 16 A curva C**, que deja un margen de seguridad suficiente. Esa corriente es demasiado para el relé eWeLink Basic, y por eso el termo no se conecta directamente al relé, sino a través del contactor Schneider.

### Tendido del cable de 6 mm² desde el cuadro principal

Para llevar el cable desde el cuadro principal hasta el sótano hubo que abrir rozas en varios tramos y aprovechar las canalizaciones existentes sin interferir con otras líneas. Lo más complicado fue la escalera: había muy poco espacio y tuve que usar tubo corrugado flexible para adaptarme al recorrido.

---

## Mejoras futuras

- **Integración completa con Home Assistant**: ver el consumo del sótano en el panel de energía de Home Assistant, junto con el del resto de la casa y en tiempo real.
- **Medición del consumo de toda la casa**: instalar un medidor de energía en el cuadro principal para ver el consumo total y compararlo con lo que producen las placas solares.
- **Ampliación del cuadro de fuerza**: cambiar la caja actual por una de 12 a 16 módulos para añadir relés inteligentes al resto de equipos y, si hace falta, una línea de 24 V en continua para sensores.

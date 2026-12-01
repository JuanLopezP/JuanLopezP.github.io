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

- **Iluminación**: tres circuitos independientes. El de acceso se enciende solo gracias a dos sensores de presencia (PIR).
- **Enchufes**: tomas de uso general repartidas por las zonas de trabajo y tomas de mayor potencia para el termo eléctrico (2 kW) y la caldera.
- **Cuadro de fuerza**: un subcuadro propio, alimentado con cable de 6 mm² desde el cuadro general, con una protección independiente para cada equipo.
- **Domótica**: un relé eWeLink Basic enciende el termo a través de un contactor Schneider, un Shelly 1PM Gen 4 controla la calefacción y mide su consumo, y un segundo Shelly del mismo modelo, en otra caja, controla la bomba de achique.
- **Bomba de achique**: línea dedicada con su propia protección y una toma estanca IP44.

## Arquitectura del sistema

Todo parte del cuadro principal de la vivienda. Desde allí baja al sótano una línea de **6 mm²** protegida por un magnetotérmico de **20 A** y un diferencial de **30 mA** propios. Así, si hay un fallo en el sótano, solo se desconecta el sótano y el resto de la casa sigue con luz.

### Distribución de iluminación

| Sector | Zona | Cómo se enciende |
|--------|------|----------------|
| 1 — Zona principal | Área central del garaje | Conmutada: se enciende y apaga desde dos puntos |
| 2 — Zona de trabajo | Banco de herramientas | Un interruptor para 2 focos orientables |
| 3 — Acceso y pasillo | Escalera y puerta de entrada | Automática, con sensor de presencia PIR |

En el sector 3 hay un segundo sensor PIR junto a la puerta que comunica con la vivienda, de modo que la luz se enciende sola en cuanto alguien baja.

### Cuadro de fuerza

| Protección | Calibre | Qué protege |
|------------|---------|----------------|
| Magnetotérmico curva C | 16 A | Termo eléctrico |
| Contactor Schneider | — | Enciende y apaga el termo según la orden del relé eWeLink |
| Magnetotérmico | 10 A | Calefacción (controlada por el Shelly) |
| Magnetotérmico | 10 A | Descalcificador |
| Magnetotérmico | 10 A | Usos varios y bomba de achique |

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
1. **Horario del termo**: con el relé eWeLink, el termo calienta en las horas en las que la luz es más barata (tarifa con discriminación horaria).
2. **Home Assistant**: la calefacción y la bomba se controlan desde el panel de la casa a través de Matter.
3. **Próximos pasos**: la idea es cruzar los datos de consumo con la previsión meteorológica o con los precios de la electricidad que publica Red Eléctrica para encender cada equipo en el momento más barato.

Los Shelly funcionan **en local**, sin depender de servidores en la nube, así que siguen funcionando aunque se caiga internet.

---

### Iluminación

La iluminación está dividida en tres sectores independientes, para poder encender solo la zona que se está usando en lugar de todo el sótano.

**Sector 1 — Zona principal (conmutada):** es la zona más grande, así que se puede encender y apagar desde dos puntos distintos del garaje. Tiene luminarias LED de superficie de 20 W que dan una luz uniforme, sin rincones oscuros. Los cables que unen los dos conmutadores son de 1,5 mm².

**Sector 2 — Zona de trabajo:** un interruptor enciende dos focos LED orientables de 30 W. Al ser orientables, la luz se puede dirigir a donde se esté trabajando, ya sea el banco de herramientas o el suelo.

**Sector 3 — Acceso, con encendido automático:** el pasillo de acceso y la entrada desde la vivienda tienen **sensores de presencia PIR con temporizador regulable**. La luz se enciende al detectar movimiento y se apaga sola pasado el tiempo configurado (entre 1 y 10 minutos), así nadie se deja la luz encendida y se ahorra energía.

Todo el cableado de iluminación va por canaleta corrugada con cable de **1,5 mm²**.

---

### Tomas de corriente y bomba de achique

<div class="project-img-text">
  <div class="project-img-text__img">
    <img src="/assets/images/sotano/InterruptorEnchufeYbomba.JPG" alt="Enchufe, interruptor y conexión de la bomba">
  </div>
  <div class="project-img-text__text">
    <p>Los enchufes de uso general están junto a los interruptores de la luz, para tener siempre una toma a mano cerca de donde se trabaja. Todos los circuitos de enchufes llevan cable de <strong>2,5 mm²</strong>.</p>
    <p>La <strong>bomba de achique</strong> tiene su propia línea, protegida por un magnetotérmico de 10 A y terminada en una toma estanca <strong>IP44</strong> donde se enchufa la bomba. La línea queda preparada para añadir más adelante un sensor de nivel (boya) que la ponga en marcha sola si el sótano se inunda.</p>
  </div>
</div>

<div class="project-img-text project-img-text--reversed">
  <div class="project-img-text__img">
    <img src="/assets/images/sotano/BombaGaraje.JPG" alt="Bomba de achique en su posición definitiva">
  </div>
  <div class="project-img-text__text">
    <p>La bomba de achique es sumergible y está en el punto más bajo del sótano. Su línea tiene un interruptor de corte a mano, de forma que para revisarla o trabajar cerca de ella no hace falta ir hasta el cuadro principal.</p>
  </div>
</div>

---

## Problemas encontrados

### Espacio en el cuadro

Al añadir el contactor, que ocupa lo mismo que dos módulos, la caja de 7 módulos se quedó muy justa. Lo resolví recolocando los aparatos y cambiando algunos puentes de cable por peines de conexión, que ocupan menos. Funcionó, pero me dejó una lección clara: **hay que dimensionar el cuadro dejando al menos un 30 % de hueco libre** para futuras ampliaciones.

### Neutro para el relé inteligente

El Shelly 1PM Gen 4 necesita **neutro** para alimentarse, y en muchas instalaciones domésticas no llega a los puntos donde se colocan los interruptores. Como esta instalación era nueva, el neutro sí llegaba al cuadro, pero tuve que planificar cómo llevarlo hasta el Shelly sin afectar al resto del cableado.

### Elección de la protección del termo

Para elegir la protección del termo revisé su ficha técnica. Un termo de 2 kW consume unos **9 A** a 230 V, pero al arrancar puede tener picos por encima de ese valor. Por eso elegí un **magnetotérmico de 16 A curva C**, que soporta esos picos sin saltar sin motivo y deja un margen de seguridad suficiente.

### Tendido del cable de 6 mm² desde el cuadro principal

Para llevar el cable desde el cuadro principal hasta el sótano hubo que abrir rozas en varios tramos y aprovechar las canalizaciones existentes sin interferir con otras líneas. Lo más complicado fue la escalera: había muy poco espacio y tuve que usar tubo corrugado flexible para adaptarme al recorrido.

---

## Mejoras futuras

- **Integración completa con Home Assistant**: ver el consumo del sótano en el panel de energía de Home Assistant, junto con el del resto de la casa y en tiempo real.
- **Bomba de achique automática**: añadir un sensor de nivel conectado al Shelly de la bomba para que arranque sola y me llegue un aviso al móvil si hay una inundación.
- **Medición del consumo de toda la casa**: instalar un medidor de energía en el cuadro principal para ver el consumo total y, en el futuro, compararlo con lo que produzca una instalación de placas solares.
- **Ampliación del cuadro de fuerza**: cambiar la caja actual por una de 12 a 16 módulos para añadir relés inteligentes al resto de equipos y, si hace falta, una línea de 24 V en continua para sensores.

+++
title = "SimProX · Simulación de procesos"
description = "Simulador educativo de procesos con interfaz web en español y motor DWSIM."
summary = "Simulador educativo de procesos con interfaz web en español y motor DWSIM."
date = "2026-11-12"
lastmod = "2026-12-04"
weight = 18
draft = false
+++

<img src="/images/logos/sim.svg" alt="SimProX · Simulación de procesos" width="280">

[**Abrir SimProX**](https://sim.lemeit.ar/) · [Ejemplos](https://sim.lemeit.ar/ejemplos.html) · [Documentación](https://wiki.lemeit.ar/sim/)

SimProX es un simulador de procesos con fines pedagógicos. Permite conectar equipos y corrientes, definir condiciones y estudiar balances de materia y energía mediante el motor DWSIM. Es un proyecto en desarrollo; su interfaz web no reproduce todas las funciones del editor de DWSIM.

## Qué permite explorar

- Corrientes de materia y energía, mezcladores, divisores, calentadores y enfriadores.
- Mezclas multicomponente y selección de modelos de propiedades físicas.
- Reactores de conversión y equilibrio dentro del alcance documentado.
- Ejemplos guiados, condiciones de entrada y resultados calculados para comparar.

## Cómo funciona

El navegador presenta el diagrama y los resultados; el cálculo lo realiza un motor DWSIM externo. En modo automático se elige un motor Windows o Debian y, si ninguno responde, un motor de respaldo en la nube; la administración también puede fijar uno. Para obtener resultados se necesita un motor disponible: abrir el editor o consultar su catálogo no equivale a ejecutar una simulación.

El alcance incluye el régimen estacionario, con recirculaciones en validación (ejemplos 17 a 19), y un tanque dinámico con dos válvulas (ejemplo 20). Hay 20 ejemplos guiados y una edición de escritorio (Desktop) en desarrollo, además de la versión web. Los ejemplos son resultados de modelos calculados, no mediciones experimentales ni una validación física independiente.

## Identidad y otros proyectos

La marca es **SimProX**, con una sigma griega en el logotipo y la bajada «Simulación de procesos». El portal conserva el dominio sim.lemeit.ar y el repositorio se llama `lemeit-sim`. La portada de Lemeit lo representa con un croquis de equipos y corrientes; ese dibujo no es un flowsheet validado.

Es un proyecto distinto de [Bestiario · Seres Térmicos](/projects/simus/bestiario/), el relato interactivo de modelos físicos.

## Enlaces

- [Simulador](https://sim.lemeit.ar/).
- [Ejemplos y guía de casos](https://sim.lemeit.ar/ejemplos.html).
- [Catálogo de objetos](https://sim.lemeit.ar/catalogo.html).
- [Wiki](https://wiki.lemeit.ar/sim/).
- [Código y documentación técnica](https://github.com/lemeit/lemeit-sim).

SimProX utiliza DWSIM y conserva las atribuciones y licencias de sus componentes. El repositorio declara GPL-3.0-or-later; las condiciones completas están en su archivo LICENSE.

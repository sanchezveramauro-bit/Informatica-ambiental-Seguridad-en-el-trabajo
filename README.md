# 🛡️ Seguridad en el trabajo en el sector informático

![Licencia](https://img.shields.io/badge/licencia-CC%20BY%204.0-blue)
![Estado](https://img.shields.io/badge/estado-completado-brightgreen)
![Módulo](https://img.shields.io/badge/m%C3%B3dulo-Fundamentos%20de%20Hardware-orange)
![RA](https://img.shields.io/badge/RA5-Prevenci%C3%B3n%20de%20riesgos-informational)

> **Riesgos laborales y prevención de riesgos desde un punto de vista informático.**
> Proyecto grupal · RA 5 · UD5 «Seguridad en el trabajo. Nociones sobre electricidad. Herramientas de trabajo».

---

## 📑 Índice

1. [Introducción](#1-introducción)
2. [Marco normativo básico](#2-marco-normativo-básico)
3. [Riesgos laborales en el entorno informático](#3-riesgos-laborales-en-el-entorno-informático)
   - [3.1 Riesgos ergonómicos](#31-riesgos-ergonómicos)
   - [3.2 Riesgos visuales](#32-riesgos-visuales)
   - [3.3 Riesgos psicosociales](#33-riesgos-psicosociales)
   - [3.4 Riesgos del entorno físico](#34-riesgos-del-entorno-físico)
4. [Prevención de riesgos en el puesto informático](#4-prevención-de-riesgos-en-el-puesto-informático)
5. [Nociones sobre electricidad y riesgo eléctrico](#5-nociones-sobre-electricidad-y-riesgo-eléctrico)
6. [Herramientas de trabajo y equipos de protección](#6-herramientas-de-trabajo-y-equipos-de-protección)
7. [Señalización y actuación en emergencias](#7-señalización-y-actuación-en-emergencias)
8. [Lista de comprobación del puesto de trabajo](#8-lista-de-comprobación-del-puesto-de-trabajo)
9. [Conclusiones](#9-conclusiones)
10. [Referencias](#10-referencias)
11. [Autores](#11-autores)

---

## 1. Introducción

Cuando pensamos en trabajos peligrosos nos vienen a la cabeza las obras o las fábricas, y rara vez una oficina con ordenadores. Sin embargo, el sector informático tiene sus propios riesgos: pasar **8 horas al día frente a una pantalla**, instalar cableado en un falso techo, mover un servidor de 30 kg o abrir una fuente de alimentación sin desconectarla son situaciones habituales para un técnico de sistemas microinformáticos y redes.

Este proyecto resume:

- **qué riesgos** aparecen en el trabajo con equipos informáticos,
- **cómo se previenen** (medidas organizativas, técnicas y equipos de protección),
- **qué normas** nos obligan, y
- **cómo actuar** si ocurre un accidente.

> [!NOTE]
> La **prevención de riesgos laborales** es el conjunto de actividades y medidas que se adoptan en todas las fases del trabajo para **evitar o disminuir los riesgos** derivados de él (Ley 31/1995, art. 4).

### Conceptos clave

| Concepto | Definición |
|---|---|
| **Peligro** | Fuente con capacidad de causar daño (p. ej., un cable pelado). |
| **Riesgo** | Probabilidad de que el peligro cause un daño, combinada con la gravedad del mismo. |
| **Accidente de trabajo** | Lesión corporal sufrida con ocasión o por consecuencia del trabajo. |
| **Enfermedad profesional** | Enfermedad contraída por la exposición continuada a un agente presente en el trabajo (p. ej., tendinitis por movimientos repetitivos). |
| **Prevención** | Medidas para evitar que el riesgo se materialice. |
| **Protección** | Medidas para reducir las consecuencias si el riesgo se materializa. |

---

## 2. Marco normativo básico

En España, la seguridad en el trabajo se apoya en una norma principal y varios reales decretos que la desarrollan. Los más relevantes para un técnico informático son:

| Norma | Qué regula | Por qué nos afecta |
|---|---|---|
| **Ley 31/1995**, de Prevención de Riesgos Laborales | Derechos y obligaciones de empresa y personal en materia de prevención. | Es la base de todo lo demás. |
| **R.D. 488/1997** | Trabajo con equipos que incluyen **pantallas de visualización**. | Regula la postura, la pantalla, la iluminación y las pausas. |
| **R.D. 486/1997** | Condiciones de los **lugares de trabajo** (espacio, temperatura, iluminación, orden). | Aplica a oficinas y salas técnicas. |
| **R.D. 614/2001** | Protección frente al **riesgo eléctrico**. | Cualquier intervención en equipos y cuadros. |
| **R.D. 842/2002** (REBT) | Reglamento Electrotécnico para Baja Tensión. | Instalaciones eléctricas y de red. |
| **R.D. 773/1997** | Utilización de **equipos de protección individual** (EPI). | Guantes, gafas, calzado, etc. |
| **R.D. 485/1997** | **Señalización** de seguridad y salud. | Señales de prohibición, advertencia, obligación… |
| **R.D. 487/1997** | **Manipulación manual de cargas**. | Traslado de equipos, SAI, servidores. |
| **Ley 10/2021** | Trabajo a distancia (**teletrabajo**). | Prevención en el domicilio. |

### Derechos y deberes

<details>
<summary><b>👷 Obligaciones de la empresa</b> (pulsa para desplegar)</summary>

- Evaluar los riesgos de cada puesto y planificar la actividad preventiva.
- Proporcionar formación e información adecuadas.
- Entregar gratuitamente los EPI necesarios.
- Vigilar la salud del personal (reconocimientos médicos).
- Elaborar un plan de emergencia.

</details>

<details>
<summary><b>🙋 Obligaciones del trabajador/a</b> (pulsa para desplegar)</summary>

- Usar correctamente los equipos y los EPI.
- No anular los dispositivos de seguridad.
- Informar de inmediato de cualquier situación de riesgo.
- Cooperar con la empresa y seguir las instrucciones de prevención.
- No poner en peligro ni a uno mismo ni a los compañeros.

</details>

---

## 3. Riesgos laborales en el entorno informático

![Categorías de riesgos laborales en un entorno informático](images/02-categorias-riesgos.svg)

*Figura 1. Principales categorías de riesgo en el trabajo con equipos informáticos (elaboración propia).*

### 3.1 Riesgos ergonómicos

La **ergonomía** adapta el puesto de trabajo a la persona, y no al revés. Una mala postura mantenida durante horas es la principal causa de las **lesiones musculoesqueléticas**.

| Riesgo | Causa habitual | Consecuencia |
|---|---|---|
| Dolor cervical | Pantalla demasiado baja o inclinar el cuello hacia el portátil. | Contracturas, cefaleas. |
| Dolor lumbar | Silla sin apoyo lumbar, estar sentado muchas horas. | Lumbalgia crónica. |
| Lesiones en muñeca y mano | Teclado y ratón mal colocados, movimientos repetitivos. | Tendinitis, síndrome del túnel carpiano. |
| Sedentarismo | Falta de pausas y de movimiento. | Problemas circulatorios, fatiga. |

![Puesto de trabajo con pantalla con la postura correcta](images/01-puesto-ergonomico.svg)

*Figura 2. Postura correcta frente al ordenador (elaboración propia, basada en el R.D. 488/1997).*

### 3.2 Riesgos visuales

Mirar una pantalla reduce la frecuencia de parpadeo, lo que provoca **fatiga visual** (también llamada _astenopía_ o síndrome visual informático). Los síntomas son ojos secos, picor, visión borrosa y dolor de cabeza.

Factores que lo agravan:

- Iluminación insuficiente o con **reflejos** y deslumbramientos.
- Pantalla con brillo o contraste mal ajustados.
- Distancia inadecuada o falta de pausas visuales.
- Textos pequeños o baja resolución.

### 3.3 Riesgos psicosociales

Son los derivados de la **organización del trabajo** y no tanto del puesto físico. En informática destacan:

- **Estrés laboral:** plazos ajustados, incidencias urgentes, atención al usuario.
- **Tecnoestrés:** malestar causado por el uso constante de las tecnologías o por la presión de aprender herramientas nuevas continuamente.
- **Burnout** (síndrome del «quemado»): agotamiento emocional por guardias y sobrecarga.
- **Hiperconexión:** estar siempre localizable. Frente a ello existe el **derecho a la desconexión digital** (Ley Orgánica 3/2018, art. 88).
- **Aislamiento** en el teletrabajo.

### 3.4 Riesgos del entorno físico

| Riesgo | Ejemplo informático | Prevención |
|---|---|---|
| **Caídas al mismo nivel** | Cables por el suelo, cajas de equipos en el paso. | Canaletas y orden. |
| **Caídas a distinto nivel** | Escaleras para instalar cableado o puntos de acceso Wi-Fi. | Escaleras certificadas, calzado adecuado. |
| **Manipulación de cargas** | Mover servidores, SAI o impresoras. | Pedir ayuda, usar carros; como referencia, no superar **25 kg** de forma individual. |
| **Ruido** | Sala de servidores con ventilación intensiva. | Protección auditiva si se superan 80 dB(A) (R.D. 286/2006). |
| **Temperatura** | Calor en salas de equipos. | Climatización y pausas. |
| **Golpes y cortes** | Bordes metálicos de chasis, tornillería. | Guantes y herramientas adecuadas. |
| **Incendio** | Sobrecarga de regletas, baterías de litio. | Mantenimiento, extintores adecuados. |

> [!WARNING]
> Las **baterías de litio** (portátiles, SAI, móviles) hinchadas o dañadas pueden incendiarse. Si una batería está abultada, **hay que retirarla del uso** y gestionarla como residuo peligroso.

---

## 4. Prevención de riesgos en el puesto informático

La normativa y la buena práctica establecen un orden de prioridad para elegir las medidas: **primero se elimina el riesgo en origen y, solo si no es posible, se protege a la persona**.

![Jerarquía de las medidas de prevención](images/03-jerarquia-prevencion.svg)

*Figura 3. Jerarquía de las medidas de prevención (elaboración propia).*

### 4.1 Medidas para el puesto con pantalla

| Elemento | Recomendación |
|---|---|
| **Pantalla** | A **40-70 cm** de los ojos. El borde superior a la altura de los ojos o ligeramente por debajo. Orientable e inclinable, sin reflejos. |
| **Teclado y ratón** | Delante del usuario, con espacio para apoyar las muñecas; muñecas rectas. |
| **Silla** | Regulable en altura, con respaldo que apoye la zona lumbar y base estable de cinco apoyos. |
| **Mesa** | Superficie mate, amplia y con hueco libre para las piernas. |
| **Iluminación** | En torno a 500 lux en oficina; luz natural lateral a la pantalla, nunca de frente o de espaldas. |
| **Ambiente** | Temperatura entre **17 y 27 °C** y humedad relativa entre 30 y 70 % en trabajo sedentario (R.D. 486/1997). |

### 4.2 Pausas y hábitos saludables

> [!TIP]
> **Regla 20-20-20:** cada **20 minutos**, mira durante **20 segundos** a un objeto situado a unos **20 pies** (≈ 6 m). Así relajas la vista.

- Haz **pausas** breves y frecuentes (el R.D. 488/1997 las exige cuando se trabaja de forma continuada con pantalla), mejor que una pausa larga.
- Levántate, camina y estira cuello, hombros y muñecas.
- Parpadea con frecuencia y mantén una buena hidratación.
- Alterna tareas con y sin pantalla siempre que sea posible.
- Atajo útil: en muchos sistemas, <kbd>Win</kbd> + <kbd>L</kbd> bloquea la sesión al levantarte, un buen recordatorio para hacer la pausa (y también una medida de seguridad informática 😉).

### 4.3 Prevención en el teletrabajo

La Ley 10/2021 obliga a que la empresa evalúe también los riesgos del puesto en el **domicilio**. Conviene:

1. Disponer de una zona de trabajo fija, con buena luz y silla adecuada.
2. Evitar trabajar con el portátil sobre las rodillas: usar **elevador + teclado y ratón externos**.
3. Respetar los horarios y la desconexión digital.
4. Revisar la instalación eléctrica (no sobrecargar regletas).

---

## 5. Nociones sobre electricidad y riesgo eléctrico

La electricidad es el riesgo más grave a la hora de **abrir o reparar equipos**. Para entenderlo basta con recordar la **ley de Ohm**:

$$ V = I \cdot R $$

donde $V$ es la tensión (voltios), $I$ la intensidad (amperios) y $R$ la resistencia (ohmios). **El daño en el cuerpo lo produce la intensidad**, y esta depende de la tensión y de la resistencia del cuerpo, que baja mucho si la piel está **mojada**.

### 5.1 Efectos de la corriente en el cuerpo (valores orientativos)

| Intensidad (corriente alterna) | Efecto |
|---|---|
| ~ 1 mA | Umbral de percepción: hormigueo. |
| ~ 10 mA | Contracción muscular: es posible **no poder soltar** el conductor. |
| ~ 30 mA | Riesgo de parada respiratoria. Es el límite de los **interruptores diferenciales** de alta sensibilidad. |
| > 75 mA | Riesgo de **fibrilación ventricular** (parada cardíaca). |

El resultado depende también del **tiempo** de contacto y del **recorrido** de la corriente por el cuerpo (mano-mano o mano-pie son los más peligrosos).

### 5.2 Tipos de contacto eléctrico

- **Contacto directo:** tocar una parte activa (cable pelado, borne de una fuente de alimentación).
- **Contacto indirecto:** tocar una masa metálica (carcasa) que se ha puesto en tensión por un fallo de aislamiento.

### 5.3 Protecciones eléctricas

| Dispositivo | Función |
|---|---|
| **Interruptor magnetotérmico** | Corta ante sobrecargas y cortocircuitos. |
| **Interruptor diferencial** | Corta si detecta una fuga a tierra (protege a las personas, sensibilidad 30 mA). |
| **Toma de tierra** | Conduce las fugas a tierra de forma segura. |
| **Doble aislamiento** | Evita el contacto con partes activas (símbolo ▣). |
| **SAI** | Mantiene la alimentación ante cortes y estabiliza la tensión. |

### 5.4 Reglas de oro en trabajos sin tensión

Antes de intervenir en una instalación, hay que seguir **siempre** este orden:

```mermaid
flowchart LR
    A[1. Desconectar] --> B[2. Prevenir realimentación]
    B --> C[3. Verificar ausencia de tensión]
    C --> D[4. Puesta a tierra y en cortocircuito]
    D --> E[5. Proteger y señalizar la zona]
```

> [!IMPORTANT]
> En un equipo informático, **desenchufa siempre el cable de alimentación** (no basta con apagarlo) y espera unos segundos a que se descarguen los condensadores antes de abrir la caja. **Nunca abras una fuente de alimentación**: mantiene tensión peligrosa incluso desconectada.

### 5.5 Electricidad estática (ESD)

La electricidad estática no daña a las personas, pero **sí a los componentes electrónicos** (placas, RAM, procesadores). Para evitarlo se trabaja con un puesto antiestático.

![Puesto de reparación con protección antiestática](images/04-proteccion-esd.svg)

*Figura 4. Puesto de trabajo antiestático (elaboración propia).*

---

## 6. Herramientas de trabajo y equipos de protección

### 6.1 Herramientas habituales y sus riesgos

| Herramienta | Uso informático | Riesgo principal | Precaución |
|---|---|---|---|
| **Destornilladores** (Phillips, Torx) | Abrir y montar equipos. | Pinchazos y cortes. | Aislados (1000 V) y del tamaño correcto; no apoyar la mano frente a la punta. |
| **Alicates y tijeras** | Cortar bridas y cables. | Cortes, proyecciones. | Cortar alejado del cuerpo; gafas si hay proyecciones. |
| **Crimpadora de RJ45** | Conectorizar cables de red. | Atrapamiento y cortes. | Cuidado con los dedos. |
| **Pelacables / cúter** | Preparar cables. | Cortes. | Corte hacia fuera del cuerpo. |
| **Multímetro / tester** | Medir tensión y continuidad. | Electrocución si se usa mal. | Comprobar puntas y rango; no medir en continuidad con tensión. |
| **Pulsera antiestática** | Protege componentes. | Ninguno si es del tipo con resistencia. | No usarla con alta tensión (por ejemplo, dentro de una fuente). |
| **Escalera** | Cableado en altura. | Caídas. | Superficie plana, tres puntos de apoyo. |
| **Soldador** | Reparar placas. | Quemaduras, humos. | Soporte, ventilación o extracción de humos. |

Reglas generales:

- Usar la herramienta **adecuada** al trabajo y para lo que fue diseñada.
- Revisar el estado antes de usarla; desechar si está dañada.
- Mantener ordenado el puesto y guardar la herramienta al terminar.
- Cuando haya tensión, utilizar herramientas **aisladas**.

### 6.2 Equipos de protección individual (EPI)

| EPI | Cuándo se usa |
|---|---|
| **Gafas de protección** | Corte de bridas, soldadura, limpieza con aire comprimido. |
| **Guantes** (corte o aislantes) | Chasis con bordes afilados; trabajo eléctrico (aislantes certificados). |
| **Calzado de seguridad** | Traslado de equipos pesados, trabajos con escaleras. |
| **Protección auditiva** | Salas de servidores con ruido elevado. |
| **Mascarilla** | Limpieza de polvo acumulado en equipos y racks. |
| **Pulsera antiestática** | Manipulación de componentes sensibles (ESD). |

> [!NOTE]
> Los EPI son la **última barrera**: solo se usan cuando el riesgo no se puede eliminar ni reducir con medidas colectivas (ver Figura 3). Deben llevar marcado **CE** y ser entregados por la empresa.

---

## 7. Señalización y actuación en emergencias

### 7.1 Señales de seguridad

![Señales de seguridad más habituales](images/05-senales-seguridad.svg)

*Figura 5. Tipos de señales de seguridad según el R.D. 485/1997 (elaboración propia).*

### 7.2 Protocolo ante un accidente: P.A.S.

Ante un accidente, aplicamos el método **P.A.S.**: **P**roteger, **A**visar, **S**ocorrer.

```mermaid
flowchart TD
    P[PROTEGER: asegurar la zona y cortar la corriente] --> A[AVISAR: llamar al 112]
    A --> S[SOCORRER: primeros auxilios si se sabe]
    S --> E[Esperar a los servicios de emergencia]
```

> [!WARNING]
> **Si una persona está en contacto con la corriente, no la toques directamente.** Primero corta la alimentación (desconecta el interruptor general o desenchufa). Si no es posible, sepárala con un objeto **aislante y seco** (por ejemplo, una escoba de madera).

### 7.3 Incendios en equipos eléctricos

| Agente extintor | ¿Apto para fuego eléctrico? |
|---|---|
| Agua | ❌ **No** (conduce la electricidad). |
| Espuma | ❌ No. |
| Polvo polivalente | ✅ Sí, pero ensucia y daña los equipos. |
| **CO₂** (dióxido de carbono) | ✅ **Sí, el más recomendable** en equipos electrónicos y salas de servidores: no deja residuo. |

Si no puedes extinguir el fuego con seguridad, **evacúa** siguiendo las señales y llama al **112**.

---

## 8. Lista de comprobación del puesto de trabajo

Puedes utilizar esta lista para revisar tu propio puesto:

- [x] La pantalla está a 40-70 cm y a la altura correcta de los ojos.
- [x] La silla tiene apoyo lumbar y está regulada.
- [x] Los pies apoyan en el suelo y las rodillas están a ~90°.
- [ ] No hay reflejos ni deslumbramientos en la pantalla.
- [ ] Los cables están recogidos y no hay obstáculos en el paso.
- [ ] Las regletas no están sobrecargadas ni encadenadas.
- [ ] Hay un extintor adecuado a mano y señalizado.
- [ ] Hago pausas cada hora y aplico la regla 20-20-20.
- [ ] Conozco las vías de evacuación y el teléfono de emergencias (112).

*(Las casillas marcadas son un ejemplo; cada persona debe revisar y completar las suyas.)*

---

## 9. Conclusiones

1. El trabajo informático **no está exento de riesgos**: los más frecuentes son los ergonómicos, los visuales y los psicosociales, y los más graves, los eléctricos y de incendio.
2. La **prevención** consiste en actuar primero sobre el origen del riesgo y dejar los EPI como último recurso.
3. Un puesto bien configurado (pantalla, silla, luz) y unos hábitos saludables (pausas, movimiento) **evitan la mayoría de las lesiones**.
4. Antes de abrir un equipo: **desconectar, esperar y proteger los componentes** frente a la electricidad estática.
5. Conocer las normas y los protocolos de emergencia permite **reaccionar con rapidez** y minimizar los daños.[^1]

[^1]: La seguridad es responsabilidad de todos: empresa, personal técnico y compañeros. Detectar y comunicar un riesgo a tiempo es una de las mejores formas de prevención.

---

## 10. Referencias

- Ley 31/1995, de 8 de noviembre, de Prevención de Riesgos Laborales. [BOE](https://www.boe.es/buscar/act.php?id=BOE-A-1995-24292)
- Real Decreto 488/1997, sobre disposiciones mínimas de seguridad y salud relativas al trabajo con equipos que incluyan pantallas de visualización. [BOE](https://www.boe.es/buscar/act.php?id=BOE-A-1997-8671)
- Real Decreto 486/1997, por el que se establecen las disposiciones mínimas de seguridad y salud en los lugares de trabajo. [BOE](https://www.boe.es/buscar/act.php?id=BOE-A-1997-8670)
- Real Decreto 614/2001, sobre protección frente al riesgo eléctrico. [BOE](https://www.boe.es/buscar/act.php?id=BOE-A-2001-15893)
- Real Decreto 485/1997, sobre señalización de seguridad y salud en el trabajo. [BOE](https://www.boe.es/buscar/act.php?id=BOE-A-1997-8669)
- Instituto Nacional de Seguridad y Salud en el Trabajo (INSST). [https://www.insst.es](https://www.insst.es)
- INSST: *Guía técnica para la evaluación y prevención de los riesgos relativos a la utilización de equipos con pantallas de visualización.* [https://www.insst.es](https://www.insst.es)
- Agencia Europea para la Seguridad y la Salud en el Trabajo (EU-OSHA). [https://osha.europa.eu](https://osha.europa.eu)
- Ministerio de Trabajo y Economía Social. [https://www.mites.gob.es](https://www.mites.gob.es)

> Las imágenes de este documento son **esquemas de elaboración propia** (formato SVG, carpeta [`images/`](images/)).

---

## 11. Autores

| Nombre y apellidos | Rol en el proyecto | GitHub |
|---|---|---|
| _Nombre Apellido 1_ | Investigación y redacción | [@usuario1](https://github.com/) |
| _Nombre Apellido 2_ | Maquetación y revisión | [@usuario2](https://github.com/) |
| _Nombre Apellido 3_ | Imágenes y referencias | [@usuario3](https://github.com/) |

**Ciclo formativo:** Sistemas Microinformáticos y Redes · **Módulo:** Fundamentos de Hardware · **Curso:** 2026/2027

📅 _Última actualización: diciembre de 2026_

---

<sub>Trabajo bajo licencia [Creative Commons BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es).</sub>

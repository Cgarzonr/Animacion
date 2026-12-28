# Animación 2D para Videojuegos en Unity

Repositorio del proyecto de animación 2D desarrollado en **Unity** para el curso de Animación 2D para Videojuegos (CUN). Cada integrante crea sus propios ejercicios de animación y, al final, todos aportan al proyecto conjunto: un personaje funcional y jugable dentro de Unity.

## Descripción del proyecto

El proyecto tiene dos componentes:

1. **Ejercicios individuales**: cada integrante desarrolla una serie de ejercicios cortos de animación (principios de animación, timing, spacing, curvas y animación por huesos) y los guarda en su propia carpeta.
2. **Proyecto conjunto**: un personaje 2D animado, montado como prefab en Unity, con al menos una animación por integrante (sin contar el idle), entregado como package de Unity.

## Participantes

| Integrante | Carpeta personal |
|---|---|
| Carlos Garzón | `Carlos_Garzon/` |

> Nota: por ahora el proyecto lo desarrolla un solo integrante. Para sumar a otra persona, basta con agregar una fila a esta tabla y crear su carpeta con el mismo formato.

## Herramientas

- **Unity** (motor, animación por huesos, Animator y curvas de animación)
- **Krita** (ilustración y animación de ejercicios)
- **Visual Studio Code** (scripts en C#)
- **Aseprite / LibreSprite** (opcional, para pixel art)
- **Git y GitHub** (control de versiones)

## Estructura de carpetas

```
Animacion/
├── README.md
├── LICENSE
│
├── Carlos_Garzon/                  # Trabajo individual del integrante
│   ├── Ejercicios/
│   │   ├── 01_Circuito_Esfera/     # Gravedad e interacción con el entorno
│   │   ├── 02_Esfera_Girando/      # Arcos de movimiento y falsa profundidad
│   │   ├── 03_Salto_Personaje/     # Anticipación, squash and stretch y overlap
│   │   └── 04_Caminado/            # Ciclo de caminado en Unity
│   ├── Personaje/
│   │   ├── Concepto/               # Lluvia de ideas, thumbnails, silueta
│   │   ├── Arte/                   # Line art, rellenos y partes del rig
│   │   └── Animaciones/            # Animaciones individuales del personaje
│   └── Package_ACA1/               # Package de Unity: escena, rig y animaciones
│
├── Proyecto_Conjunto/              # Entrega del ACA 2 (se crea en esa etapa)
│   ├── Unity/                      # Proyecto de Unity con el personaje jugable
│   ├── Animaciones/                # Animaciones finales de cada integrante
│   ├── Package_Final/              # Package entregable (.unitypackage)
│   └── Documentacion/              # PDF de entrega y notas del proyecto
│
└── Recursos/                       # Referencias, texturas y material de apoyo
```

### Convención de nombres

- Carpetas de integrantes: `Nombre_Apellido` (sin tildes ni espacios).
- Ejercicios: número de dos dígitos y nombre descriptivo, por ejemplo `01_Circuito_Esfera`.
- Cada ejercicio incluye sus archivos fuente (Krita o Unity) y una exportación de la animación (GIF o MP4) para revisarlo rápido.

## Ejercicios individuales

| N.º | Ejercicio | Qué se practica | Archivo |
|---|---|---|---|
| 01 | Circuito con una esfera cayendo | Gravedad, aceleración e interacción con el entorno | [`01_Circuito_Esfera.gif`](Carlos_Garzon/Ejercicios/01_Circuito_Esfera/01_Circuito_Esfera.gif) |
| 02 | Esferas girando | Arcos de movimiento y falsa profundidad en 2D | [`02_Dragon_Esferas.gif`](Carlos_Garzon/Ejercicios/02_Esfera_Girando/02_Dragon_Esferas.gif) |
| 03 | Salto de personaje | Anticipación, squash and stretch, acting y overlap | [`03_Cacatua_Salto.gif`](Carlos_Garzon/Ejercicios/03_Salto_Personaje/03_Cacatua_Salto.gif) |
| 04 | Ciclo base de caminado | Mecánica del paso, hecho en Unity con IK | [`04_Cacatua_Idle_Caminado.gif`](Carlos_Garzon/Ejercicios/04_Caminado/04_Cacatua_Idle_Caminado.gif) |

Los siguientes ejercicios se agregan a esta tabla a medida que se entreguen.

## Personaje: cacatúa ninfa bebé (ACA 1)

Personaje dibujado por capas en Krita y animado por huesos en Unity.

| Archivo | Contenido |
|---|---|
| [`Cacatua_ACA1.unitypackage`](Carlos_Garzon/Package_ACA1/Cacatua_ACA1.unitypackage) | Escena, personaje con rig (13 huesos, FK e IK), animaciones `Idle` y `Caminar`, y Animator Controller |
| [`Cacatua_bebe_rig.psd`](Carlos_Garzon/Personaje/Arte/Cacatua_bebe_rig.psd) | Arte por capas (11 piezas) |
| [`Cacatua_Idle.mp4`](Carlos_Garzon/Personaje/Animaciones/Cacatua_Idle.mp4) | Video de la animación `Idle` |

**Cómo abrir el package**

1. Crear un proyecto 2D (URP) en **Unity 6000.5.6f1**.
2. En **Package Manager**, instalar **2D Animation** y **2D PSD Importer** antes de importar.
3. Importar `Cacatua_ACA1.unitypackage` y abrir `Assets/Scenes/SampleScene`.
4. Pulsar **Play**: el personaje alterna el `Idle` y cuatro pasos de `Caminar`. Los controladores IK están en la escena, dentro de `raiz/controladores_IK`.

## Proyecto conjunto

El personaje del proyecto conjunto se construye con animación por huesos en Unity y debe cumplir:

- Prefab del personaje con rig funcional.
- Al menos **una animación por integrante**, sin contar el idle.
- Personaje controlable (jugable) dentro de Unity.
- Package de Unity entregable en `Proyecto_Conjunto/Package_Final/`.

### Plan de trabajo

| Etapa | Contenido |
|---|---|
| Semanas 1 y 2 | Creación del personaje: idea, silueta, thumbnails, line art y relleno |
| Hasta la semana 6 | Animatic con poses base y rig construido (entrega ACA 1) |
| Semanas finales | Pulido de animaciones y entrega del personaje jugable (entrega ACA 2) |

## Cómo usar este repositorio

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/Cgarzonr/Animacion.git
   ```
2. Abrir la carpeta `Proyecto_Conjunto/Unity/` desde **Unity Hub** con la versión de Unity indicada por el equipo.
3. Trabajar siempre dentro de la carpeta personal (`Carlos_Garzon/`) para los ejercicios, y subir al proyecto conjunto solo lo que ya esté revisado.

## Licencia

Este repositorio se distribuye bajo la licencia **CC0 1.0 Universal**. Consulta el archivo [LICENSE](LICENSE) para más detalles.

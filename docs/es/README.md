<div align="center">

<!-- Title -->
<img src="../../assets/super-pepe-bros-logo.svg" alt="Super Pepe Bros. RL" width="900">

<!-- Subtitle -->
_Videojuego de plataformas 2D y entorno experimental de aprendizaje por refuerzo_

[![Python](https://img.shields.io/badge/Python-Python%203-3776AB?labelColor=181825&style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Gymnasium](https://img.shields.io/badge/RL-Gymnasium-a6e3a1?labelColor=181825&style=for-the-badge)](https://gymnasium.farama.org/)
[![PyTorch](https://img.shields.io/badge/DQN-PyTorch-EE4C2C?labelColor=181825&style=for-the-badge&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Pygame](https://img.shields.io/badge/2D-Pygame-f9e2af?labelColor=181825&style=for-the-badge)](https://www.pygame.org/)
![Estado](https://img.shields.io/badge/Estado-En%20desarrollo-89b4fa?labelColor=181825&style=for-the-badge)
[![Licencia](https://img.shields.io/badge/Licencia-GPL--3.0-cba6f7?labelColor=181825&style=for-the-badge)](../../LICENSE)

[Read this README in English](../../README.md)

</div>

## Sobre el proyecto

**Super Pepe Bros. RL** es un videojuego original de plataformas 2D con desplazamiento horizontal y un entorno experimental para estudiar el aprendizaje por refuerzo. Una rana aventurera debe desplazarse, saltar, superar obstáculos y alcanzar la meta de cada nivel. El videojuego busca proporcionar un entorno controlado para investigar cómo aprenden los agentes ante diferentes representaciones de observación, señales de recompensa y condiciones ambientales.

El proyecto surge como trabajo académico individual de la asignatura Inteligencia Artificial: Aprendizaje Automático (INFO-02020) de la Universidad Católica Andrés Bello (UCAB). Su propósito más amplio es proporcionar una plataforma extensible y reproducible de experimentación con aprendizaje por refuerzo.

> **Estado de desarrollo:** el repositorio se encuentra en la fase de fundamentación. La arquitectura, las mecánicas, los algoritmos y los experimentos descritos a continuación están planificados; todavía no se dispone de políticas entrenadas ni resultados empíricos.

## Objetivos de investigación

- Diseñar un entorno propio con magnitudes iniciales fijas de salto y desplazamiento horizontal, gravedad, detección de colisiones y niveles originales.
- Separar el estado completo de la simulación de las observaciones locales del agente; los objetos fuera de su rango de percepción no deben ser accesibles para la política.
- Comparar Q-Learning tabular y Deep Q-Learning bajo condiciones controladas.
- Evaluar la estabilidad del aprendizaje, la eficiencia muestral, el costo computacional y la generalización a un nivel reservado.
- Garantizar la reproducibilidad mediante configuraciones explícitas, semillas aleatorias, evaluaciones independientes y checkpoints.

## Configuraciones de aprendizaje por refuerzo

| Setting | Representación de las observaciones | Método de aprendizaje |
|---|---|---|
| **1 — Discreto** | Distancias locales, geometría y movimiento seleccionados y discretizados en intervalos finitos; indicadores discretos del estado | Q-Learning tabular |
| **2 — Continuo** | Observaciones numéricas locales sin discretizar las variables continuas, con indicadores binarios cuando corresponda | Deep Q-Learning (DQN), mediante una red neuronal densa |

Ambos settings compartirán la misma simulación, el espacio de acciones discretas y la función de recompensa de referencia. Las acciones incluyen desplazamientos horizontales, saltos y sus combinaciones. Un espacio de observaciones continuo no requiere acciones continuas.

El alcance inicial comprende dos o tres niveles de entrenamiento y un nivel independiente reservado para evaluar la generalización. El agente observará únicamente una región limitada a su alrededor, no el nivel completo. Una vez completados los experimentos centrales, podrán estudiarse de forma independiente otras geometrías de percepción y configuraciones de recompensa.

## Modos de juego

| Modo | Propósito | Prioridad |
|---|---|---|
| **Jugador IA** | Observar una política inicial y las políticas entrenadas con Q-Learning y DQN | Esencial |
| **Jugador local** | Jugar con el teclado y verificar las mecánicas | Extensión |
| **Humano vs. IA** | Competir contra un agente en instancias independientes del mismo nivel | Extensión |

La prioridad académica es el modo Jugador IA y su evaluación experimental. Los modos adicionales no deben comprometer los objetivos de aprendizaje ni la reproducibilidad.

## Arquitectura

```text
                      Controladores humano / IA
                               |
                        Motor del juego
                 Física · colisiones · niveles
                         /              \
                Renderizado           Gymnasium
                  Pygame                  |
                                  Percepción local
                                    /          \
                         Estados discretos   Observaciones continuas
                                 |                   |
                             Q-Learning             DQN
                                    \              /
                                    Evaluación
```

La simulación estará desacoplada del renderizado, permitiendo el entrenamiento sin interfaz gráfica mediante CPU. Google Colab podrá aportar recursos computacionales adicionales para experimentos más costosos. El renderizado se reserva para el juego interactivo y las demostraciones.

## Stack tecnológico (planificado)

| Tecnología | Responsabilidad |
|---|---|
| Python | Motor del videojuego, entorno y experimentos |
| Pygame | Entrada, renderizado y juego interactivo |
| Gymnasium | Contrato del entorno, observaciones y acciones |
| NumPy | Operaciones numéricas y aprendizaje tabular |
| PyTorch | Modelo DQN y optimización |
| Jupyter / Google Colab | Flujo experimental reproducible y cómputo adicional |
| GitHub Actions / pytest | Verificaciones y pruebas automatizadas |

## Estructura del repositorio (propuesta)

```text
super-pepe-bros/
├── assets/                         # Recursos visuales propios e identidad
│   ├── super-pepe-bros-logo.svg     # Banner del README (logotipo renderizado)
│   └── super-pepe-bros-banner.txt   # Banner ASCII original en texto
├── src/                            # Implementación del juego y aprendizaje
│   ├── engine/                     # Simulación, física y colisiones
│   ├── environment/                # Contrato del entorno Gymnasium
│   ├── perception/                 # Observaciones locales y discretización
│   ├── agents/                     # Políticas inicial, Q-Learning y DQN
│   ├── gameplay/                   # Modos de juego y controladores
│   └── rendering/                  # Gráficos y controles Pygame
├── levels/                         # Niveles originales de entrenamiento y prueba
├── configs/                        # Configuraciones del entorno y experimentos
├── experiments/                    # Entradas de entrenamiento y evaluación
├── notebooks/                      # Notebooks académicos ejecutados y análisis
├── tests/                          # Pruebas unitarias y de integración
├── specs/                          # Especificaciones, planes y tareas
├── references/                     # Referencias públicas y contexto de investigación
├── docs/                           # Documentación técnica y de desarrollo
│   └── es/                         # Documentación en español
│       └── README.md
├── scripts/                        # Utilidades y scripts de validación
├── .github/                        # Plantillas y automatizaciones
├── AGENTS.md                       # Instrucciones para agentes (planificado)
├── .gitignore
├── LICENSE
└── README.md
```

Actualmente existen la documentación inicial, el directorio `assets/` con el banner y la configuración Git. Los demás directorios y archivos planificados se incorporarán a medida que se implementen sus componentes.

## Metodología experimental

1. Validar la física, las reglas de colisión, las condiciones terminales y el contrato de observación.
2. Evaluar una política sin entrenar o aleatoria como referencia.
3. Ejecutar entrenamientos piloto y seleccionar hiperparámetros mediante evaluaciones de desarrollo.
4. Entrenar las configuraciones seleccionadas de Q-Learning y DQN, conservando semillas, configuraciones y checkpoints.
5. Evaluar las políticas congeladas de manera independiente, incluido un nivel no utilizado para el entrenamiento ni la selección de hiperparámetros.
6. Reportar retornos, tasa de éxito por episodio, progreso, eficiencia y estabilidad del aprendizaje y costo computacional. Comparar las demostraciones antes y después bajo condiciones consistentes.

Los resultados solo se publicarán después de ejecutar y verificar los experimentos. En esta etapa no se afirma haber obtenido una política óptima.

## Primeros pasos

El repositorio es público. Clónalo mediante Git:

```bash
git clone https://github.com/super-pepe-rl/super-pepe-bros.git
cd super-pepe-bros
```

Los comandos de instalación, juego, entrenamiento y evaluación se documentarán cuando los puntos de entrada y sus dependencias se implementen y verifiquen. El motor previsto prioriza la ejecución mediante CPU y no requiere una GPU NVIDIA; el rendimiento real del entrenamiento se medirá experimentalmente.

## Hoja de ruta

- [ ] Establecer las convenciones, especificaciones y estrategia de pruebas.
- [ ] Implementar y validar el motor y los niveles originales.
- [ ] Definir la percepción parcial y los dos settings de observación.
- [ ] Implementar y evaluar Q-Learning y DQN.
- [ ] Medir la generalización y documentar resultados reproducibles.
- [ ] Integrar los modos interactivos y experimentos adicionales de percepción cuando sea viable.
- [ ] Preparar el notebook ejecutado, el código fuente y la demostración final.

## Desarrollo y contribuciones

Se prevé un flujo de desarrollo basado en especificaciones, pruebas automatizadas, ramas Git con alcance definido, pull requests y configuraciones experimentales trazables. Las instrucciones detalladas de contribución y reproducción se incorporarán antes de aceptar cambios.

## Créditos

Diseñado y desarrollado por **Javier Otero** ([@badjavii](https://github.com/badjavii)).

Super Pepe Bros. RL es un proyecto original e independiente. No está afiliado a Nintendo ni a ninguna franquicia de videojuegos existente; el código, los niveles y los recursos visuales propios se diseñarán sin reproducir recursos de terceros.

## Licencia

El software original de este repositorio se distribuye bajo la **GNU General Public License v3.0 únicamente (GPL-3.0-only)**. Consulta [LICENSE](../../LICENSE) para conocer los términos completos. Las bibliotecas, recursos y demás materiales de terceros con licencias independientes conservan sus respectivas licencias.

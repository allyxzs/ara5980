# Planificador de Trabajo y Ayuda Mutua · ARA 5980

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5980/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5980/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Planificador de Trabajo y Ayuda Mutua logo">

**Planificador de ayuda mutua e intercambio de días.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Planificador de ayuda mutua e intercambio de días. La demo es offline y determinista: misma entrada, misma salida, siempre.

- El plazo se vuelve un número semanal: tareas del campo restantes divididas por las semanas del plan. Ajusta el ritmo a la estación, nunca saltes la tarea de la que depende el cultivo.
- La ayuda mutua vive de reciprocidad: días intercambiados, tareas nombradas y seguridad acordada antes de empezar el trabajo.
- El progreso es información, no presión: una semana de campo más lenta es un dato para el plan, y la estación marca el ritmo antes que cualquier plazo. Para decisiones de animales, plagas, salud o emergencia, busca un profesional calificado o servicios de emergencia.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tu propiedad, animales, clientes o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:59800> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Tareas de trabajo y ayuda mutua planificadas** = `52.0`
- **Ya hecho** = `13.0`
- **Hecho por semana** = `1.0`
- **Semanas del plan** = `7.0`

Salidas:

- **Falta hacer**: `39.0`
- **Necesario por semana**: `5.57`
- **Proyección al plazo**: `20.0`
- **Progreso hasta aquí (%)**: `25.0`

```console
$ ./bin/ara5980 demo
Rural Work & Mutual Aid Planner
{"agent": "ara5980", "name": "Rural Work & Mutual Aid Planner", "inputs": [52.0, 13.0, 1.0, 7.0], "result": [39.0, 5.57, 20.0, 25.0]}
$ ./bin/ara5980 calculate 52.0 13.0 1.0 7.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara5980","port":59800}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tu propiedad, cultivos, animales y notas nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo y no reemplaza a un agrónomo, veterinario o servicios de emergencia, no da recomendación agronómica o veterinaria personalizada y no promete rendimiento ni precio. Manejo animal, plagas, salud y emergencia son solo educativos. La ayuda mutua vive de reciprocidad: días intercambiados, tareas nombradas y seguridad acordada antes de empezar el trabajo.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (59xx · Campo, Agricultura y Vida Rural).

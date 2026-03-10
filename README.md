<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=180&section=header&text=SynthIce%20%E2%80%A2%20FPGA%20%E2%80%A2%20Verilog%20%E2%80%A2%20Audio&fontSize=28&desc=Sintetizador%20digital%20sobre%20BlackIce40%20%E2%80%A2%20UNAL%20%E2%80%A2%20Electr%C3%B3nica%20Digital%20I&descSize=14&animation=fadeIn" width="100%" />
</div>

---

# 🎹 SynthIce — BlackIce40 · Verilog · Síntesis y Reproducción de Audio Digital

<div align="center">

![FPGA](https://img.shields.io/badge/FPGA-BlackIce40-0f172a?style=for-the-badge)
![Verilog](https://img.shields.io/badge/HDL-Verilog-2563eb?style=for-the-badge)
![Audio](https://img.shields.io/badge/Audio-S%C3%ADntesis%20Digital-16a34a?style=for-the-badge)
![PCB](https://img.shields.io/badge/PCB-KiCad-ef4444?style=for-the-badge)
![Licencia](https://img.shields.io/badge/Licencia-MIT-f59e0b?style=for-the-badge)
![GitHub](https://img.shields.io/badge/GitHub-%40samsanchezcar-181717?style=for-the-badge&logo=github)

**Sintetizador digital educativo basado en FPGA para generación de notas, modulación en tiempo real y reproducción de melodías almacenadas en ROM.**

[🎥 Video](#-video-demostrativo) • [🏗️ Arquitectura](#️-arquitectura-del-sistema) • [🧠 Módulos](#-módulos-principales) • [🚀 Compilación](#-compilación-y-programación) • [👥 Equipo](#-autores)

</div>

---

## 📖 Resumen Ejecutivo

**SynthIce** es un sintetizador digital implementado sobre la **FPGA BlackIce40** usando **Verilog HDL** y una metodología de diseño **top-down**. El sistema integra generación de notas musicales, control por encoders para modulación y ajuste de velocidad, reproducción de una pista almacenada en ROM, conversión digital-análoga mediante una red resistiva y amplificación de audio con **PAM8403**.

Este repositorio reúne el diseño RTL completo, restricciones de pines, archivos de simulación, informe final, paper en LaTeX, diagramas de planteamiento y diseño, archivos de fabricación PCB y evidencias del montaje físico. También documenta la transición desde el diseño pensado para PCB hasta la implementación funcional en **baquela universal**, utilizada para validar el prototipo final.

### Características Principales

- ✅ **Generación de notas en tiempo real** mediante entradas digitales
- ✅ **Modulación controlada por encoder** para variar el sonido en vivo
- ✅ **Reproducción de melodías desde ROM** con ajuste de velocidad
- ✅ **Mezcla digital-analógica** por red de resistencias
- ✅ **Amplificación externa con PAM8403** para salida a parlantes
- ✅ **Diseño completo en Verilog** con arquitectura modular
- ✅ **Archivos PCB y Gerbers** incluidos para fabricación
- ✅ **Documentación completa** del proceso de diseño, pruebas y resultados

---

## 🎥 Video Demostrativo

<div align="center">
  <a href="https://youtube.com/shorts/w9LVNDEdMGM">
    <img src="./assets/img/video_demo_card.png" alt="Video demostrativo de SynthIce" width="900" />
  </a>
  <p><em>Haz clic en la imagen para ver el video corto del funcionamiento del prototipo.</em></p>
</div>

---

## 🧾 Autores

<div align="center">

| Autor | Rol | Correo | GitHub |
|:------|:----|:-------|:-------|
| **Samuel David Sanchez Cardenas** | **Líder y diseñador principal del proyecto** | samsanchezca@unal.edu.co | [@samsanchezcar](https://github.com/samsanchezcar) |
| **Paula Valentina Álvarez Chaparro** | Integrante del equipo · Coautora listada en el informe | palvarezch@unal.edu.co | — |
| **Dayanna Segovia Arteaga** | Integrante del equipo · Coautora listada en el informe | daarteagas@unal.edu.co | — |

**Universidad Nacional de Colombia · Electrónica Digital I · 2024-S2**

</div>

---

## 🖼️ Recursos del Proyecto

<div align="center">

| Recurso | Descripción | Vista |
|:------:|:------------|:-----:|
| **Protoboard** | Validación inicial del sistema con FPGA, teclado y salida de audio | <img src="./assets/img/prototipo_protoboard.png" alt="Protoboard" width="240"/> |
| **Diseño PCB** | Tarjeta diseñada para integrar el sistema y organizar conexiones | <img src="./assets/img/diseno_pcb.png" alt="PCB" width="240"/> |
| **Baquela universal** | Implementación funcional final tras inconvenientes con la PCB | <img src="./assets/img/prototipo_baquela.png" alt="Baquela" width="240"/> |
| **Esquemático** | Conexión general de notas, encoders, switch de pista y salida de audio | <img src="./assets/img/esquematico_general.png" alt="Esquemático" width="240"/> |

</div>

---

## 📋 Tabla de Contenidos

1. [Introducción](#-introducción)
2. [Objetivos](#-objetivos)
3. [Arquitectura del Sistema](#️-arquitectura-del-sistema)
4. [Módulos Principales](#-módulos-principales)
5. [Hardware del Sistema](#-hardware-del-sistema)
6. [Estructura del Repositorio](#-estructura-del-repositorio)
7. [Compilación y Programación](#-compilación-y-programación)
8. [Simulación](#-simulación)
9. [Resultados de Implementación](#-resultados-de-implementación)
10. [Troubleshooting](#-troubleshooting)
11. [Referencias](#-referencias)
12. [Licencia](#-licencia)

---

## 📖 Introducción

SynthIce nace como una plataforma educativa para explorar la **síntesis digital de audio en FPGA** mediante una arquitectura modular. En lugar de depender de un sintetizador por software, el proyecto genera señales cuadradas directamente en hardware, permite manipular el sonido con entradas físicas y añade un subsistema de reproducción de melodías almacenadas en memoria.

El diseño sigue una metodología **top-down**, documentada en el informe y en el paper del proyecto. La funcionalidad se dividió en subsistemas de síntesis, modulación, reproducción y salida de audio, permitiendo simular, verificar e integrar cada bloque de forma independiente antes de su implementación final en la BlackIce40.

---

## 🎯 Objetivos

### Objetivo General

Diseñar e implementar un sintetizador digital basado en FPGA capaz de generar notas musicales en tiempo real, modular su comportamiento mediante encoders y reproducir una melodía almacenada en memoria usando Verilog sobre la plataforma BlackIce40.

### Objetivos Específicos

1. Implementar una arquitectura modular en Verilog para síntesis y reproducción de audio.
2. Generar notas musicales a partir de entradas digitales dedicadas.
3. Incorporar control por encoder para modulación y ajuste de velocidad de pista.
4. Almacenar y reproducir una melodía mediante un esquema ROM + contador.
5. Convertir la salida digital en una señal analógica apta para amplificación.
6. Validar el sistema por simulación y montaje físico.
7. Documentar el flujo completo desde los diagramas de planteamiento hasta la fabricación del PCB.

---

## 🏗️ Arquitectura del Sistema

### Diagrama General

```mermaid
flowchart LR
    subgraph Entradas
        BTN[Botones de notas]
        ENC1[Encoder A
Modulación / tono]
        ENC2[Encoder B
Velocidad de pista]
        SW[Botón de pista]
    end

    subgraph FPGA[FPGA BlackIce40]
        SYN[Sintetizador]
        MOD[Moduladores por encoder]
        ROM[ROM + contador]
        DIV[Divisores dinámicos]
        MIX[Salidas digitales de audio]
    end

    subgraph Salida[Etapa de salida]
        RES[Red de resistencias]
        PAM[PAM8403]
        SPK[Parlantes]
    end

    BTN --> SYN
    ENC1 --> MOD
    MOD --> SYN
    ENC2 --> ROM
    SW --> ROM
    ROM --> DIV
    SYN --> MIX
    DIV --> MIX
    MIX --> RES --> PAM --> SPK
```

### Evidencia de Arquitectura

<div align="center">
  <img src="./assets/img/arquitectura_modulos.png" alt="Arquitectura de módulos" width="950"/>
  <p><em>Extracto exportado del informe donde se documenta la arquitectura del generador de pistas y sus submódulos.</em></p>
</div>

### Cadena de Audio

<div align="center">
  <img src="./assets/img/cadena_audio.png" alt="Cadena de audio" width="950"/>
  <p><em>Sección del informe que muestra la etapa de mezcla resistiva y amplificación hacia los parlantes.</em></p>
</div>

---

## 🧠 Módulos Principales

El sistema fue construido como un conjunto de módulos Verilog reutilizables e integrables. Los más importantes son:

### `top.v`
Módulo superior del sistema. Integra el camino del sintetizador y el camino del reproductor de pista, y concentra las entradas de usuario y salidas de audio.

### `sintetizador.v`
Implementa la generación de notas en tiempo real. Instancia el divisor base de frecuencia, el bloque de modulación por encoder y múltiples canales de nota a través de `pulsadorNote.v`.

### `pulsadorNote.v`
Genera la onda cuadrada correspondiente a una nota individual cuando su entrada digital está activa. La frecuencia base puede ser modificada por el valor del modulador.

### `encoder.v` y `encoderMod.v`
Detectan el sentido de giro del encoder y lo traducen a un contador que altera el comportamiento del sintetizador en tiempo real.

### `reproductorPista.v`
Lee frecuencias desde la ROM, ajusta el reloj de reproducción y genera la onda cuadrada de la melodía almacenada.

### `romContador.v`
Implementa la ROM y el contador de direcciones que recorren secuencialmente la pista pregrabada.

### `frecDiv.v` y `frecDivMain.v`
Módulos de división de frecuencia utilizados tanto para síntesis de notas como para control temporal de la reproducción.

### Diagramas Incluidos

- `media/diagrams/design/encoder.png`
- `media/diagrams/design/encoderMod.png`
- `media/diagrams/design/reproductorPista.png`
- `media/diagrams/design/romContador.png`
- `media/diagrams/design/frecDivMain.png`
- `media/diagrams/design/top.png`

---

## 🔧 Hardware del Sistema

### Componentes Principales

| Componente | Función |
|:-----------|:--------|
| **BlackIce40 FPGA** | Plataforma principal de procesamiento digital |
| **Botones / teclados** | Selección de notas e interacción de usuario |
| **Encoders rotativos** | Modulación y ajuste de velocidad de reproducción |
| **Red resistiva** | Conversión y mezcla de señales digitales a una salida analógica |
| **PAM8403** | Amplificador de audio |
| **Parlantes** | Reproducción final del sonido |
| **PCB / baquela universal** | Integración física del sistema |

### Esquemático General

<div align="center">
  <img src="./assets/img/esquematico_general.png" alt="Esquemático general" width="1100"/>
  <p><em>Mapa general de conexiones del sistema incluyendo entradas, encoders, switch de pista y salida de audio.</em></p>
</div>

### Montaje Físico

<div align="center">
  <img src="./assets/img/prototipo_protoboard.png" alt="Montaje protoboard" width="420"/>
  <img src="./assets/img/prototipo_baquela.png" alt="Montaje baquela" width="420"/>
  <p><em>Validación en protoboard y versión funcional montada sobre baquela universal.</em></p>
</div>

---

## 📁 Estructura del Repositorio

```text
SynthIce_FPGA_Digital_Synthesizer/
├── assets/
│   └── img/                      # Imágenes optimizadas para el README y tarjeta del video
├── docs/
│   ├── paper/                    # Paper IEEE en LaTeX
│   ├── report/                   # Informe final en PDF
│   └── report_exports/           # Páginas renderizadas del informe
├── hardware/
│   ├── enclosure/                # Renders y recursos de carcasa
│   ├── pcb/                      # KiCad, Gerbers, PDFs y archivos de fabricación
│   └── schematic/                # Esquemático general del proyecto
├── media/
│   ├── diagrams/                 # Diagramas de planteamiento y diseño
│   ├── photos/                   # Fotos de prototipo, PCB y montaje
│   └── video/                    # Espacio reservado para recursos multimedia
├── references/
│   └── bibtex/                   # Bibliografía y artículos base
└── src/
    ├── constraints/              # Restricciones de pines (.pcf)
    ├── digital_logic/            # Archivos .dig de referencia
    ├── rtl/                      # Módulos Verilog principales
    └── sim/                      # Testbench y Makefile
```

---

## 🚀 Compilación y Programación

### Requisitos

- **yosys**
- **nextpnr-ice40**
- **icepack**
- flujo de programación compatible con **BlackIce40**
- acceso al dispositivo serie usado para configurar la FPGA (el Makefile original espera `/dev/ttyACM0`)

### Flujo típico

```bash
cd src/sim
make syn
make config
```

El Makefile incluido soporta síntesis, generación de bitstream, configuración de la FPGA y simulación. El diseño principal usa:

- `top.v` como punto de entrada integrado
- `top.pcf` para el mapeo de pines
- `top_tb.v` como testbench base de simulación

### Restricciones de Pines

El archivo `top.pcf` contiene el mapeo para:

- entradas de notas,
- encoder de modulación del sintetizador,
- encoder de velocidad de pista,
- botón de activación de la melodía,
- salidas individuales de notas y salida de pista.

---

## 🧪 Simulación

El proyecto incluye un testbench Verilog (`src/sim/top_tb.v`) que estimula secuencialmente las entradas de notas y genera un archivo de trazas para análisis.

Flujo sugerido:

```bash
cd src/sim
make sim
make wave
```

Los targets exactos dependen del entorno local, pero el Makefile documenta la intención de uso y también contempla inspección RTL del diseño.

---

## 📈 Resultados de Implementación

El informe documenta que el sistema fue validado funcionalmente y montado físicamente, pero también registra limitaciones prácticas que afectaron la integración final:

- hubo inconvenientes en la fabricación / soldadura de la PCB,
- la validación completa terminó realizándose sobre **baquela universal**,
- el sistema mantuvo su funcionalidad principal pese a esos cambios,
- el proyecto evidenció restricciones de corriente y GPIO al escalar la interfaz de entrada,
- la arquitectura demostró ser adecuada como plataforma educativa para síntesis digital.

### Evidencia de Prototipado y PCB

<div align="center">
  <img src="./docs/report_exports/pagina12_prototipado_y_pcb.png" alt="Prototipado y PCB" width="900"/>
</div>

### Carcasa y Resultados de Integración

<div align="center">
  <img src="./docs/report_exports/pagina13_carcasa_y_resultados.png" alt="Carcasa y resultados" width="900"/>
</div>

---

## 🐛 Troubleshooting

### ❌ El diseño no sintetiza

- Verifica que todos los módulos Verilog estén presentes en `src/rtl/`.
- Asegúrate de que la herramienta soporte el target **ice40**.
- Confirma que el módulo `top` sea el mismo que usa el Makefile.

### ❌ La FPGA no se configura

- Revisa la ruta del dispositivo serie definida en el Makefile.
- Verifica permisos del usuario sobre el puerto correspondiente.

### ❌ No se escucha audio

- Revisa el cableado de la red resistiva.
- Verifica alimentación y conexión del **PAM8403**.
- Comprueba primero si las salidas digitales están cambiando antes de la etapa de amplificación.

### ❌ Los encoders no responden bien

- Revisa el mapeo de pines en `src/constraints/top.pcf`.
- Confirma niveles lógicos, polaridades y supuestos de pull-up/pull-down en hardware.

### ❌ La PCB no coincide con el montaje final

El propio informe indica que, debido a problemas de fabricación e integración, el proyecto funcional terminó validándose en una **baquela universal**. Si se desea rehacer la PCB, conviene revisar de nuevo routing, orientación de conectores y calidad de soldadura antes de energizar el sistema.

---

## 📚 Referencias

Este repositorio incluye directamente:

- el **informe final** en `docs/report/`,
- el **paper IEEE** en `docs/paper/`,
- la **bibliografía y papers base** en `references/bibtex/`.

Las referencias académicas originales también aparecen citadas dentro del informe y del documento LaTeX del proyecto.

---

## 📄 Licencia

Este proyecto se distribuye bajo la licencia **MIT**. Consulta el archivo `LICENSE` para más detalles.

---

## 📖 Referencia Rápida de Archivos

```bash
# RTL principal
src/rtl/top.v
src/rtl/sintetizador.v
src/rtl/reproductorPista.v
src/rtl/pulsadorNote.v
src/rtl/romContador.v
src/rtl/encoder.v
src/rtl/encoderMod.v
src/rtl/encoderModB.v
src/rtl/frecDiv.v
src/rtl/frecDivMain.v

# Simulación
src/sim/top_tb.v
src/sim/Makefile

# Restricciones
src/constraints/top.pcf

# Documentación
docs/report/SynthIce_Informe.pdf
docs/paper/paper.tex

# Hardware
hardware/schematic/esquematico_synthice.png
hardware/pcb/kicad/sinte.kicad_pcb
hardware/pcb/gerbers/
```

---

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer&text=SynthIce%20%E2%80%A2%20BlackIce40%20%E2%80%A2%20Verilog%20%E2%80%A2%20UNAL&fontSize=18&animation=fadeIn" width="100%" />

  **🎹 Desarrollado como proyecto académico de síntesis digital sobre FPGA 🎹**

  ⭐ Si este proyecto te fue útil, considera darle una estrella en GitHub ⭐
</div>

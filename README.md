# StudioScanner3D
Sistema de escaneo y digitalización 3D automatizado mediante plataforma mecatrónica transparente, control mecatrónico embebido (ESP32) con doble cámara y reconstrucción tridimensional por Inteligencia Artificial Local.

# StudioScanner3D 📸🤖
> **by LosPollosHermanos**  
> *Sistema de digitalización y escaneo 3D automatizado mediante plataforma mecatrónica transparente, control embebido (ESP32) con sincronización multicámara y reconstrucción tridimensional por Inteligencia Artificial Local.*

![Android Native](https://img.shields.io/badge/Android-Kotlin-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![ESP32](https://img.shields.io/badge/Microcontrolador-ESP32_C++-000000?style=for-the-badge&logo=espressif&logoColor=white)
![Python Backend](https://img.shields.io/badge/Backend-Python_FastAPI-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch AI](https://img.shields.io/badge/AI_Model-PyTorch_/_TripoSR-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

---

## 📖 Tabla de Contenidos
1. [Descripción del Proyecto](#-descripción-del-proyecto)
2. [Problemática Real y Solución](#-problemática-real-y-solución)
3. [Arquitectura del Sistema](#-arquitectura-del-sistema)
4. [Estructura del Hardware](#-estructura-del-hardware)
5. [División del Equipo (Los Pollos Hermanos)](#-división-del-equipo-los-pollos-hermanos)
6. [Guía de Instalación y Despliegue](#-guía-de-instalación-y-despliegue)
7. [Licencia](#-licencia)

---

## 🔍 Descripción del Proyecto

**StudioScanner3D** es un prototipo mecatrónico e informático diseñado para la asignatura de Desarrollo de Aplicaciones Móviles e Integración con Robótica. 

A diferencia de los métodos de fotogrametría convencional (que requieren decenas de tomas manuales) o los escáneres industriales de alto costo, **StudioScanner3D** automatiza el proceso completo:
1. Un **plato de acrílico transparente** rota en pasos precisos operado por un motor NEMA 17 y un microcontrolador ESP32.
2. La **App de Android** sincroniza por **Bluetooth BLE** los disparos de la cámara principal lateral y una cámara zenital (superior), eliminando sombras oscuras y puntos ciegos en la base del objeto.
3. Las imágenes comprimidas se transmiten a un **Servidor Local en Python** con aceleración por GPU que procesa el modelo de Inteligencia Artificial (TripoSR / TRELLIS).
4. La App Android recibe y renderiza la malla 3D resultante (`.OBJ` / `.GLB`) en tiempo real utilizando un visor interactivo.

---

## 🛠️ Problemática Real y Solución

* **El Problema:** El modelado 3D manual de objetos físicos para impresión 3D, preservación digital o videojuegos exige un esfuerzo considerable o presupuestos elevados en escáneres industriales. Además, la fotogrametría manual estándar produce modelos incompletos ("huecos") por la falta de tomas en ángulos superiores o sombras en la base.
* **La Solución:** Una plataforma mecatrónica sincronizada por software que garantiza una iluminación uniforme, tomas $360^\circ$ automatizadas sin movimientos bruscos y reconstrucción por IA ultrarrápida sin requerir servicios en la nube de pago.

---

## 🏗️ Arquitectura del Sistema

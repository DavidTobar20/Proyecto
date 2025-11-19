
# **Proyecto Final – Sistemas Operativos**

## 📌 **Descripción General**

Este proyecto implementa un conjunto de módulos en C orientados a simular la reserva, administración y control de recursos utilizando conceptos fundamentales de **Sistemas Operativos**, tales como:

* Comunicación entre procesos
* Control de concurrencia
* Sincronización mediante semáforos
* Estructuras de datos y modularidad en C
* Compilación automatizada con **Makefile**

El objetivo principal es crear un sistema que permita manejar de forma segura las operaciones de reserva, evitando condiciones de carrera y garantizando la correcta gestión de los recursos disponibles.

---

## 📁 **Estructura del Proyecto**

```
Proyecto/
│
├── ModulosDeDefinicion/
│   ├── (archivos .h con definiciones y estructuras)
│
├── ModulosDelImplementacion/
│   ├── (archivos .c con la implementación de los módulos)
│
├── AgenteDeReservas.c
├── ControladorDeReservas.c
├── Makefile
│
├── ProyectoFinalSO_Aponte_Ramirez_Tobar.pdf
├── ProyectoSO_2025_30.pdf
│
└── README.md  (este archivo)
```

### 📄 **Descripción de los archivos principales**

* **AgenteDeReservas.c**
  Implementa los procesos/agentes encargados de solicitar y procesar reservas.
  Simula múltiples clientes interactuando con el sistema.

* **ControladorDeReservas.c**
  Coordina el acceso a los recursos y gestiona la concurrencia.
  Se apoya en semáforos u otros mecanismos para evitar conflictos.

* **ModulosDeDefinicion/**
  Contiene las definiciones de estructuras, constantes y funciones públicas.

* **ModulosDeImplementacion/**
  Incluye la lógica funcional asociada a los módulos definidos.

* **Makefile**
  Automática la compilación del proyecto.
  Permite generar los ejecutables con un simple comando:

  ```bash
  make
  ```

---

## 🚀 **Ejecución del Proyecto**

1. Clonar o descargar el repositorio.

2. Compilar el proyecto:

   ```bash
   make
   ```

3. Esto generará los ejecutables necesarios (por ejemplo):

   * `AgenteDeReservas`
   * `ControladorDeReservas`

4. Ejecutar primero el **controlador**, luego los **agentes**:

   ```bash
   ./ControladorDeReservas
   ./AgenteDeReservas
   ```

*El orden de ejecución es importante para garantizar la sincronización correcta.*

---

## 🧠 **Conceptos de Sistemas Operativos utilizados**

* Procesos concurrentes
* Exclusión mutua
* Semáforos (POSIX)
* Comunicación entre procesos
* Modularización en C
* Gestión básica de recursos
* Descomposición en módulos (definición vs implementación)

---

## 📝 **Autores**

Proyecto desarrollado por:
**Aponte – Ramírez – Tobar**
Pontificia Universidad Javeriana
Facultad de Ingeniería – Sistemas

---

## 📚 **Documentación del Proyecto**

Los informes asociados se encuentran en el repositorio:

* `ProyectoFinalSO_Aponte_Ramirez_Tobar.pdf`
* `ProyectoSO_2025_30.pdf`


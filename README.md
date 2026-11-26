# Sistema de Parqueaderos

Sistema de gestión y control de estacionamiento en consola desarrollado en **Python**. Nació como proyecto de Introducción a la Programación (Universidad Javeriana) y actualmente está en proceso de actualización, refactorización y mejora continua.

## Funcionalidades

* **Registro y gestión de usuarios:** creación, modificación y eliminación de usuarios con validación de cédula (10 dígitos), formato de nombre, tipo de usuario (*Estudiante*, *Profesor*, *Personal Administrativo*), tipo de vehículo y plan (*Mensualidad* o *Diario*).
* **Control de parqueo en 6 pisos:** administración de disponibilidad en pisos 1 al 5 (matrices de 10×10) y piso 6 (matriz de 5×10), asignando espacios según el tipo de vehículo (*Automóvil*, *Automóvil Eléctrico*, *Motocicleta* y *Discapacitado*).
* **Mapa visual e impresión de tiquete:** visualización en consola con colores para puestos disponibles/ocupados mediante `colorama` y generación de tiquete tabular con `tabulate`.
* **Retiro y cobro:** liberación automática del espacio y cálculo de tarifa para usuarios con plan diario.
* **Panel de administración:** consulta de base de datos de usuarios y estado actual de ocupación por piso.
* **Reportes:** módulo para estadísticas por tipo de usuario, tipo de vehículo y porcentaje de ocupación *(en desarrollo)*.

## Estructura del proyecto

```text
Sistema-de-Parqueaderos-/
├── proyecto.py               # Programa principal
├── base_datos_usuarios.json  # Registro activo de usuarios
├── ocupacion_pisos.json      # Estado actual de ocupación por piso
├── usuarios_parqueados.json  # Vehículos actualmente estacionados
├── profe_parqueaderos.json   # Distribución de puestos por tipo de vehículo
├── profe_usuarios.json       # Datos base de usuarios de prueba
├── reportesUsuarios.txt      # Salida de reporte por tipo de usuario
├── reporteVehiculos.txt      # Salida de reporte por tipo de vehículo
├── reportesPorcentaje.txt    # Salida de reporte de porcentajes
├── requirements.txt          # Dependencias del proyecto
└── .gitignore                # Archivos ignorados por Git
```

## Instalación y ejecución

1. **Clonar el repositorio:**
   ```bash
   git clone [https://github.com/santiago-ortega-bastidas/Sistema-de-Parqueaderos-.git](https://github.com/santiago-ortega-bastidas/Sistema-de-Parqueaderos-.git)
   cd Sistema-de-Parqueaderos-
   ```

2. **Crear y activar el entorno virtual:**
   ```bash
   python -m venv venv
   ```
   * En Windows (PowerShell):
     ```powershell
     .\venv\Scripts\activate
     ```
   * En Linux / macOS:
     ```bash
     source venv/bin/activate
     ```

3. **Instalar dependencias:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Ejecutar el programa:**
   ```bash
   python proyecto.py
   ```

## Mejoras en progreso

- [x] Configurar `.gitignore` y `requirements.txt`.
- [x] Limpiar archivos duplicados del repositorio.
- [x] Agregar validaciones de entrada y alertas a color en el registro de usuarios.
- [ ] Reemplazar usos inseguros de `eval()` y validar entradas en todos los menús.
- [ ] Completar la generación de reportes (`reportesUsuarios.txt`, `reporteVehiculos.txt`, `reportesPorcentaje.txt`).
- [ ] Corregir la lógica de cálculo de tarifas y manejo de datos al retirar vehículos.

## Autor

**Santiago Ortega Bastidas** — [santiago-ortega-bastidas](https://github.com/santiago-ortega-bastidas)

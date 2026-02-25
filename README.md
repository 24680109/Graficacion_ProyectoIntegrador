# Graficacion_ProyectoIntegrador
# Proyecto Integrador – Unidad 1

**Escenario Procedural con Animación de Cámara en Blender (Python + bpy)**

## 📌 Descripción General

Este proyecto integrador consiste en la creación de un **escenario procedural curvo** dentro de **Blender**, utilizando **Python y la librería bpy**, agregando además una **animación de cámara que recorre el camino generado**.

El objetivo principal es demostrar el uso de **programación procedural**, generación automática de geometría 3D y control de animaciones mediante código, permitiendo construir escenarios dinámicos sin intervención manual directa.

Este proyecto se basa en la tarea previa **"Escenario Procedural"**, extendiéndola con:

* Animación de cámara.
* Trayectoria curva.
* Uso de materiales personalizados.
* Generación automática del recorrido.

---

## 🎯 Objetivos del Proyecto

### Objetivo General

Diseñar y programar un escenario tridimensional procedural con animación de cámara utilizando Blender y Python.

### Objetivos Específicos

* Crear geometría 3D mediante programación.
* Implementar trayectorias curvas para el desplazamiento de la cámara.
* Automatizar la creación de materiales.
* Aplicar animación mediante keyframes.
* Generar un entorno visual dinámico.

---

## 🛠️ Herramientas Utilizadas

* **Blender** (versión 3.x o superior)
* **Python 3**
* **API bpy de Blender**

---

## 🧠 Descripción del Funcionamiento del Código

El código se divide en varias partes importantes que permiten la creación del escenario y su animación:

### 1️⃣ Creación de Materiales

Se genera una función que permite crear materiales personalizados con valores RGB exactos:

```python
def crear_material(nombre, r, g, b):
```

Esto permite definir colores específicos para las paredes del escenario, creando contraste visual.

---

### 2️⃣ Generación de la Animación de Cámara

La función `crear_animacion()` recibe una lista de posiciones y crea automáticamente:

* Una cámara
* Su animación
* Rotación automática siguiendo la curva

Se utilizan **keyframes** para controlar la posición y rotación de la cámara en el tiempo.

```python
def crear_animacion(posiciones):
```

La cámara se mueve suavemente a lo largo del recorrido generado, creando un efecto de desplazamiento continuo.

---

### 3️⃣ Construcción del Escenario Curvo

La función principal `generar_escenario_curvo()` se encarga de:

* Limpiar la escena
* Crear paredes
* Aplicar materiales
* Construir un suelo curvo
* Guardar posiciones de la cámara

```python
def generar_escenario_curvo():
```

Se utilizan funciones matemáticas (`cos`, `sin`) para generar una **trayectoria curva** que define tanto la forma del pasillo como el recorrido de la cámara.

---

### 4️⃣ Generación del Suelo Curvo

Se crea un plano y se utiliza el modificador **SCREW** para generar una superficie curva continua:

```python
mod_screw = suelo.modifiers.new(name="SueloLiso", type='SCREW')
```

Esto permite crear un camino suave que sigue la forma del pasillo.

---

### 5️⃣ Ejecución Final

Finalmente, se ejecuta la función principal:

```python
generar_escenario_curvo()
```

Esto genera automáticamente todo el escenario y la animación sin necesidad de intervención manual.

---

## ▶️ Ejecución del Proyecto

### Pasos para ejecutar el código en Blender:

1. Abrir **Blender**.
2. Ir a la pestaña **Scripting**.
3. Crear un nuevo archivo Python.
4. Pegar el código completo.
5. Presionar **Run Script**.

Al ejecutar el script:

* Se limpiará la escena.
* Se generará automáticamente el escenario curvo.
* Se creará la cámara animada.
* Se configurará la línea de tiempo con la animación.

---

```

---

## 🧩 Código Completo del Proyecto

```python
import bpy
import math

# Función para crear materiales con los colores exactos (R, G, B)
def crear_material(nombre, r, g, b):
    mat = bpy.data.materials.new(name=nombre)
    mat.diffuse_color = (r, g, b, 1.0)
    return mat


def crear_animacion(posiciones):
    scene = bpy.context.scene
    scene.frame_start = 1
    scene.frame_end = len(posiciones) * 10

    cam_data = bpy.data.cameras.new("Camara")
    cam = bpy.data.objects.new("Camara", cam_data)
    bpy.context.collection.objects.link(cam)
    scene.camera = cam

    frame = 1
    for i, pos in enumerate(posiciones):
        cam.location = pos
        angulo_actual = i * 0.05
        cam.rotation_euler = (math.radians(85), 0, angulo_actual + (math.pi / 2))
        cam.keyframe_insert(data_path="location", frame=frame)
        cam.keyframe_insert(data_path="rotation_euler", frame=frame)
        frame += 10


def generar_escenario_curvo():
    bpy.ops.object.select_all(action='SELECT')
    bpy.ops.object.delete()

    mat_base = crear_material("ParedOscura", 0.1, 0.1, 0.1)
    mat_acento = crear_material("ParedDetalle", 0.0, 0.4, 1.0)

    largo_pasillo = 60
    ancho_pasillo = 4
    radio = 20
    curvatura = 0.05

    posiciones_camara = []

    for i in range(largo_pasillo):
        angulo = i * curvatura

        x_cam = math.cos(angulo) * radio
        y_cam = math.sin(angulo) * radio
        posiciones_camara.append((x_cam, y_cam, 2.5))

        pos_izq = (math.cos(angulo) * (radio - ancho_pasillo),
                   math.sin(angulo) * (radio - ancho_pasillo), 1)

        bpy.ops.mesh.primitive_cube_add(location=pos_izq, rotation=(0, 0, angulo))
        pared_izq = bpy.context.active_object

        if i % 2 == 0:
            pared_izq.data.materials.append(mat_base)
        else:
            pared_izq.data.materials.append(mat_acento)
            pared_izq.scale.z = 1.5

        pos_der = (math.cos(angulo) * (radio + ancho_pasillo),
                   math.sin(angulo) * (radio + ancho_pasillo), 1)

        bpy.ops.mesh.primitive_cube_add(location=pos_der, rotation=(0, 0, angulo))
        pared_der = bpy.context.active_object
        pared_der.data.materials.append(mat_base)

    bpy.ops.mesh.primitive_plane_add(size=1, location=(radio, 0, 0))
    suelo = bpy.context.active_object
    suelo.scale.x = ancho_pasillo * 2
    suelo.scale.y = 0.01
    bpy.ops.object.transform_apply(scale=True)

    mod_screw = suelo.modifiers.new(name="SueloLiso", type='SCREW')
    mod_screw.angle = largo_pasillo * curvatura
    mod_screw.steps = 128

    suelo.location = (0, 0, 0)
    bpy.context.scene.cursor.location = (0, 0, 0)
    bpy.ops.object.origin_set(type='ORIGIN_CURSOR')
    suelo.data.materials.append(mat_base)

    crear_animacion(posiciones_camara)

    bpy.ops.object.select_all(action='DESELECT')


generar_escenario_curvo()
```

---

## 📸 Resultados Esperados
<img width="367" height="361" alt="image" src="https://github.com/user-attachments/assets/24c48cd8-cf25-48fb-83de-e6827e957c1d" />

<img width="403" height="218" alt="image" src="https://github.com/user-attachments/assets/0e9f9bb9-6d33-4fa0-b778-fd4222d579d7" />


<img width="456" height="283" alt="image" src="https://github.com/user-attachments/assets/17f7d202-49d5-4c74-9110-708305b2c73e" />


---

## 📝 Conclusión

Este proyecto demuestra cómo la programación procedural permite crear escenarios complejos de forma automática, reduciendo tiempos de modelado y facilitando la generación de animaciones dinámicas. La integración de Python con Blender abre amplias posibilidades en la automatización de contenido 3D.

---



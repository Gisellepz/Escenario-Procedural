# Escenario-Procedural
Evidencia de la práctica "Línea recta"

---

1. Preparación del Entorno

---

* **import bpy:** Es la librería fundamental que expone todos los datos y funciones de Blender a Python. Sin ella, no podrías manipular el escenario 3D.
* **import random:** Aunque no se usa activamente en este fragmento, se importa para añadir variabilidad aleatoria en la posición o color de los objetos.

---

2. Definición de Materiales (Atributos Visuales)

---
       def crear_material(nombre, color_rgb):
           mat = bpy.data.materials.new(name=nombre)
           mat.diffuse_color = (*color_rgb, 1.0) #RGBA
           return mat
   
* **Esta función crea la "piel" de los objetos.**
* **Modelo de Color:** Usa el modelo RGB (Red, Green, Blue). El código toma tres valores (ej. 0.8, 0.2, 0.0) y añade un cuarto valor (1.0) para el canal Alpha (transparencia).
* **diffuse_color:** Define cómo se ve el color bajo una luz básica, antes de aplicar sombreados más complejos como Phong o Gouraud.


---

3. Limpieza de la Escena

---
       bpy.ops.object.select_all(action='SELECT')
       bpy.ops.object.delete()
   
* **Automatización: Selecciona y borra todo lo existente para asegurar que el script genere un escenario limpio cada vez que se ejecute.**

---

4. Transformaciones Geométricas (Traslación y Escalamiento)

---

El corazón del script es un ciclo for que construye las paredes mediante transformaciones de matrices.

* **Traslación (Ubicación):**
location=(-ancho_pasillo, i * 2, 1): Coloca cada cubo en una coordenada $(x, y, z)$ específica.
Al multiplicar i * 2, el código desplaza cada cubo en el eje Y para formar el pasillo.

* **Escalamiento (Variedad Visual):**
pared_izq.scale.z = 1.5: Cambia el tamaño del objeto en el eje vertical. Esto evita que el diseño sea monótono, aplicando una lógica de "diseño integrado" mencionada en tus apuntes.


---

5. Lógica de Programación y Estética

---
       if i % 2 == 0:
          pared_izq.data.materials.append(mat_pared_a)
       else:
          pared_izq.data.materials.append(mat_pared_b)
   
* **Aquí se usa el operador módulo (%) para decidir qué material aplicar.**
* **Si la posición es par, usa el gris oscuro; si es impar, usa el naranja detallado. Esto es un ejemplo de generación procedural, donde el código toma decisiones de diseño por ti.**


---

6. Creación del Suelo

---

    bpy.ops.mesh.primitive_plane_add(size=1, location=(0, (largo_pasillo - 1), 0))
    suelo.scale.x = ancho_pasillo + 1
    suelo.scale.y = largo_pasillo + 1

* **Se añade un plano (matriz de píxeles/polígonos plana).**
* **Se ajusta su escala en X y Y para que cubra toda el área del pasillo generado.**

---

7. Código completo

---

     import bpy
     import random

     def crear_material(nombre, color_rgb):
        #Crea un material basico con un color especifico
        mat = bpy.data.materials.new(name=nombre)
        mat.diffuse_color = (*color_rgb, 1.0) #RGBA
        return mat

    def generar_escenario():
        # 1. Limpiar la escena previa
        bpy.ops.object.select_all(action='SELECT')
        bpy.ops.object.delete()
    
    # 2. Definir materiales (Basados en modelos de color
    mat_pared_a = crear_material("ParedOscura", (0.1,0.1,0.1))
    mat_pared_b = crear_material("ParedDetalle", (0.8, 0.2, 0.0)) #Un naranja rojizo
    
    # 3. Parametros del escenario
    largo_pasillo = 10
    ancho_pasillo = 4
    
    # 4. Ciclo para construir paredes (Transformacion: Traslacion)
    for i in range(largo_pasillo):
        #Pared Inquierda
        bpy.ops.mesh.primitive_cube_add(location=(-ancho_pasillo, i * 2, 1))
        pared_izq = bpy.context.active_object
        
        #Aplicar material de forma alternativa (LOgica de programacion)
        if i % 2 == 0:
            pared_izq.data.materials.append(mat_pared_a)
        else:
            pared_izq.data.materials.append(mat_pared_b)
            # Escalamiento para darle variedad visual 
            pared_izq.scale.z = 1.5
            
        #Pared Derecha
        bpy.ops.mesh.primitive_cube_add(location=(ancho_pasillo, i * 2, 1))
        pared_der = bpy.context.active_object
        pared_der.data.materials.append(mat_pared_a)
        
        
    # 5. Agregar un suelo (Escalamiento y Posicionamiento)
        bpy.ops.mesh.primitive_plane_add(size=1, location=(0, (largo_pasillo - 1), 0))
        suelo = bpy.context.active_object
        suelo.scale.x = ancho_pasillo + 1
        suelo.scale.y = largo_pasillo + 1

    generar_escenario()

--- 

8. Resultado (Imagen)

---

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/8ae03c89-52db-4b72-b472-c550dbf19fcd" />








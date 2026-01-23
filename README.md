Diseño Web
## Datos del estudiante
- Nombre: Lucero Jaime
- Número de registro: 3069230
- Carrera: IDS
- Semestre: 8tavo

## Datos de la materia
- Materia: Desarrollo de Aplicaicones Web
- Profesor: Hector Javier Elizondo 

## ¿Qué es Markdown?
Markdown lenguaje de marcado ligero que permite formatear texto de forma sencilla para crear documentos legibles y estructurados. Se usa comúnmente para README, documentación y notas.

# Tarea 1: *opciones de etiquetado de Markdown*

### 💡Encabezados:

  # Titulo 1
  ## Titulo 2
  ### Titulo 3
  #### Titulo 4 
  ##### Titulo 5
  ###### Titulo 6

### 💡Énfasis:
 
 - Para utilizar negrita: **Negrita** o __negrita__ 
 - Para utilizar cursiva:*Cursiva*
 - Para tachar el texto: ~~Tachado~~ 

### 💡Listados:
 
 Desordenadas
 - Lista con - 
 + Lista con +
 * Lista con *

 Ordenada
 1. Ordenada 
 2. Ordenada
 3. Ordenada

### 💡Imágenes:

 Se escribe:![texto](URLdelaimagen)

 ![Gatopan](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSxxAvS1CZbzB-hxaYsb5S7zlD4H2kI7-vd5Q&s)


### 💡Enclaces:

 Se escribe:[texto](URLdelaimagen)

 [Pagina de Petco](https://www.petco.com.mx/?srsltid=AfmBOoouVOuMq5-Mzc4Ck1pR1FpZl8d1t8xVtQ3owas2QQ8i37uomP3S)


### 💡Citar:

 > "El amor no consiste en mirarse el uno al otro, sino en mirar juntos en la misma dirección"
 >  --El Principito

### 💡Codigo:

 Código en bloque:

 ```python  
 print("Hola, mundo")  
 ```

### 💡Tabla:

 | Encabezado 1  | Encabezado 2  |  
 |---------------|---------------|  
 | Fila 1, Col 1 | Fila 1, Col 2 |  
 | Fila 2, Col 1 | Fila 2, Col 2 |

### 💡Separadores: 
***
---

# Comandos de git 

1.  Verifique el estado de un repositorio local.

    ```console
    git status
    ```
     
2.	Agregue archivos individuales o globalmente.
 
    Agregar archivos **individuales**

    ```console
    git status
    ```
    Agregar archivos **globales**

    ```console
    git add .  
    ```

3.	Agregue comentarios a la confirmación.

    ```console
    git commit -m "Mensaje de cambios"
    ```

4.	Sube tus cambios al repositorio remoto.

    ```console
    git push origin nombre_rama
    ```

5.	Crear, navegar y eliminar ramas.

    **Crear**

    ```console
    git branch nombre_de_la_rama
    ```
    **Navegar**

    ```console
    git branch 
    ```
    **Eliminar**

    ```console
    git branch -d nombre_de_la_rama   
    ```

6.	Retrocede un repositorio a un commit específico.

    1. Primero tenemos que ver historial de commits
    ```console
    git log
    ```
    2. Volver a un commit específico
    ```console
    git checkout hash_del_commit
    ```
    3. Restablecer la rama actual
    ```console
    git reset --hard hash_del_commit
    ```


 


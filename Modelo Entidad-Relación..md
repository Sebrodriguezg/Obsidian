
---

## 1. Entidad **PELÍCULA**

- **Atributos**:
    
    - `id_pelicula (PK)` → clave primaria, identifica de forma única cada película.
        
    - `titulo`, `sinopsis`, `fecha_estreno`, `duracion`, `genero`, `calificacion`.
        
- **Rol**: es la entidad central del modelo, porque todo gira alrededor de la película.
    
- **Claves**:
    
    - `id_pelicula` es **PK** → no puede repetirse, evita duplicados.
        

---

## 2. Entidad **DIRECTOR**

- **Atributos**:
    
    - `id_director (PK)`
        
    - `nombre`, `fecha_nacimiento`.
        
- **Relación con PELÍCULA**:
    
    - Una película tiene **un solo director**.
        
    - Un director puede dirigir **muchas películas**.
        
    - Esto es una relación **1 a N**.
        
- **Implementación técnica**:
    
    - En la tabla `PELÍCULA` se guarda un campo `id_director (FK)` que apunta a `DIRECTOR.id_director`.
        
    - Así se asegura que toda película esté vinculada a un director existente.
        

---

## 3. Entidad **PAÍS**

- **Atributos**:
    
    - `id_pais (PK)`
        
    - `codigo_pais`, `nombre`.
        
- **Relación con PELÍCULA**:
    
    - Cada película es producida en **un solo país**.
        
    - Un país puede producir **muchas películas**.
        
    - Esto es una relación **1 a N**.
        
- **Implementación técnica**:
    
    - En la tabla `PELÍCULA` se guarda `id_pais (FK)` que apunta a `PAIS.id_pais`.
        
    - Garantiza integridad: no se puede registrar una película con un país que no exista.
        

---

## 4. Entidad **ACTOR**

- **Atributos**:
    
    - `id_actor (PK)`
        
    - `nombre`.
        
- **Relación con PELÍCULA**:
    
    - Una película puede tener **muchos actores**.
        
    - Un actor puede participar en **muchas películas**.
        
    - Esto es una relación **N a N**.
        

---

## 5. Entidad **REPARTO** (tabla intermedia)

- **Atributos**:
    
    - `id_pelicula (FK)`
        
    - `id_actor (FK)`
        
- **Rol**: resuelve la relación **N a N** entre PELÍCULA y ACTOR.
    
- **Claves**:
    
    - La PK suele ser compuesta: `(id_pelicula, id_actor)` → así cada actor solo aparece una vez por película.
        
- **Funcionamiento**:
    
    - Cada fila representa a un actor participando en una película concreta.
        
    - Ejemplo: `(id_pelicula=3, id_actor=5)` significa “el actor con id=5 participa en la película con id=3”.
        

---

## 6. PK y FK en general

- **PK (Primary Key)**: identificador único de cada fila. No se repite y no puede ser nulo.
    
- **FK (Foreign Key)**: referencia a una PK en otra tabla. Sirve para mantener integridad referencial.
    
- **Reglas**:
    
    - No se puede insertar una FK si no existe la PK correspondiente.
        
    - Si se borra una PK, puede estar restringido el borrado o en cascada, dependiendo de la configuración.
        

---

## 7. Resumen de relaciones

- **PELÍCULA – DIRECTOR**: 1 a N (un director puede dirigir varias películas, una película solo tiene un director).
    
- **PELÍCULA – PAÍS**: 1 a N (un país produce muchas películas, cada película tiene un país).
    
- **PELÍCULA – ACTOR**: N a N, resuelta con **REPARTO**.
    

---

## 8. Ventajas del modelo

- Evita duplicidad de datos (ejemplo: no repetir país ni director en cada película).
    
- Permite consultas complejas (ej: “todas las películas dirigidas por Tim Burton producidas en USA con Johnny Depp en el reparto”).
    
- Escalable: se pueden agregar más atributos sin romper consistencia.
    

# Etiquetas PK y FK

En un **Modelo Entidad–Relación lógico (MER lógico)**, no todos los atributos deben tener la etiqueta `PK` o `FK`.  
La convención es la siguiente:

1. **Clave primaria (PK):**
    
    - Cada entidad (tabla) debe tener al menos un atributo marcado como `PK` (Primary Key).
        
    - Ejemplo: `id_pelicula` en **PELICULA**, `id_director` en **DIRECTOR**, `id_actor` en **ACTOR**, etc.
        
2. **Clave foránea (FK):**
    
    - Se marcan como `FK` aquellos atributos que son **referencias a claves primarias de otras entidades**.
        
    - Ejemplo: En la tabla **REPARTO**, `id_pelicula` y `id_actor` son `FK` porque vienen de **PELICULA** y **ACTOR**.
        
3. **Atributos simples (ni PK ni FK):**
    
    - No se etiquetan con nada.
        
    - Ejemplo: `titulo`, `sinopsis`, `duracion`, `genero`, etc.
        

---

✅ Entonces:

- **Sí es necesario** que cada tabla tenga identificada su **PK**.
    
- **Sí es necesario** marcar los atributos que funcionan como **FK**.
    
- **No es necesario** marcar todos los demás atributos, porque no forman parte de llaves.
    

En tu diagrama está bien:

- `id_pelicula`, `id_director`, `id_actor`, `id_pais` → tienen `PK`.
    
- En **REPARTO**, `id_pelicula` y `id_actor` → están como `FK`.
    
- Los atributos como `titulo`, `nombre`, `fecha_estreno` no requieren etiquetas.
    

¿Quieres que te prepare este mismo diagrama en formato **código SQL (CREATE TABLE …)** para que veas cómo quedaría la implementación en base de datos?
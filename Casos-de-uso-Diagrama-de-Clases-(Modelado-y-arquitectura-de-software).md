# Casos de Uso

## Caso de Uso 1: Registrar Usuario

### 📌 Identificación
- **Nombre del caso de uso**: Registrar Usuario  
 
- **Actor principal**: Usuario no autenticado  

### 🎯 Descripción
Permite a una persona crear una cuenta en el sistema para participar en la gestión de torneos. Este registro es necesario para acceder a funcionalidades como inscribir equipos, visualizar torneos o programar partidos.

### 📋 Flujo Principal
1. El usuario accede al sitio web y selecciona la opción "Registrarse".
2. Se muestra el formulario de registro con los campos requeridos: nombre completo, correo electrónico, contraseña.
3. El usuario completa el formulario y envía los datos.
4. El sistema valida la información:
   - El email no debe estar registrado previamente.
5. Si todo es correcto, el sistema crea la cuenta y redirige al usuario a la página de inicio de sesión.
6. Se muestra un mensaje de confirmación.

### ✅ Postcondiciones
- El nuevo usuario queda registrado en la base de datos del sistema.
- El usuario podrá iniciar sesión posteriormente.

![CASO1](https://github.com/user-attachments/assets/61a9d5ae-16a6-42f7-a28f-328b9f6592fa)

---

## Caso de Uso 2: Crear Torneo

### 📌 Identificación
- **Nombre del caso de uso**: Crear Torneo  
- **Actor principal**: Administrador

### 🎯 Descripción
Permite a un administrador del sistema crear un nuevo torneo. Se definen sus características, como nombre, categoría, fechas y cantidad de equipos participantes.

### 📋 Flujo Principal
1. El administrador accede al panel de administración.
2. Selecciona la opción "Crear torneo".
3. Se muestra un formulario para ingresar los datos del torneo:
   - Nombre del torneo
   - Categoría (Ej. Sub-18, Libre, etc.)
   - Fecha de inicio y final
   - Número de equipos esperados
   - Modalidad (todos contra todos, eliminación, etc.)
4. El administrador completa los campos y envía el formulario.
5. El sistema valida los datos y crea el torneo en la base de datos.
6. Se redirige al panel del torneo recién creado.

### ✅ Postcondiciones
- El nuevo torneo queda registrado en el sistema y disponible para agregar equipos y programar partidos.

![CASO2](https://github.com/user-attachments/assets/ba435c90-689a-45ab-a616-5eeadb429d66)


---

## Caso de Uso 3: Registrar Resultado de Partido

### 📌 Identificación
- **Nombre del caso de uso**: Registrar Resultado de Partido  
- **Actor principal**: Administrador

### 🎯 Descripción
Permite cargar el resultado final de un partido disputado dentro de un torneo, incluyendo goles, tarjetas y observaciones si es necesario.

### 📋 Flujo Principal
1. El actor accede al fixture del torneo.
2. Selecciona el partido disputado.
3. Se despliega un formulario con los siguientes campos:
   - Goles de cada equipo
   - Jugadores que anotaron
   - Tarjetas amarillas y rojas
   - Observaciones del partido (opcional)
4. Se completan los datos y se confirma el registro.
5. El sistema guarda el resultado y actualiza automáticamente la tabla de posiciones y estadísticas.

### ✅ Postcondiciones
- El partido queda marcado como “Finalizado”.
- La tabla de posiciones y métricas del torneo se actualizan automáticamente.

![CASO3](https://github.com/user-attachments/assets/3b59a696-d1fa-4233-8ed0-e34ad3f8ad75)

# DIAGRAMA DE CLASES

![DIAGRAMA DE CLASES](https://github.com/user-attachments/assets/dc13d648-14e7-4eb7-a379-628bcb039273)


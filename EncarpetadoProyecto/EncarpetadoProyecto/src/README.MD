# 📚 Documentación Completa - Academix

## Integrantes:

Alexander Chavarriaga (Equipo de Desarrollo)
Julián Esteban Ramírez Osorio (Equipo de Desarrollo)
Kevin Betancur Sierra (Scrum Master)
Karen Milena Urrutia Álvarez (Equipo de Desarrollo)
Laura Munera Palacios (Equipo de Desarrollo)
Miguel Andrés Culma Acuña (Equipo de Desarrollo)
Nataly Quintero Acevedo (Product Owner)

## Sistema de Gestión de Notas Académicas

**Versión:** 1.0
**Desarrollado por:**
**Institución:** CESDE
**Fecha:** Noviembre 2025

---

## 📋 Tabla de Contenidos

1. [Introducción](#introducción)
2. [Estructura del Proyecto](#estructura-del-proyecto)
3. [Módulos del Sistema](#módulos-del-sistema)
4. [Funciones Principales](#funciones-principales)
5. [Guía de Uso](#guía-de-uso)
6. [Ejemplos de Código](#ejemplos-de-código)
7. [Preguntas Frecuentes](#preguntas-frecuentes)

---

## 🎯 Introducción

**Academix** es un sistema de gestión de notas académicas desarrollado en Java que permite:

- ✅ Registrar usuarios (estudiantes, docentes, acudientes)
- ✅ Gestionar materias y sus códigos
- ✅ Registrar calificaciones de actividades
- ✅ **Calcular promedios por materia**
- ✅ **Calcular promedios generales del período**
- ✅ **Generar reportes completos de rendimiento académico**
- ✅ Sistema de autenticación de usuarios

### ¿Por qué Academix?

Tradicionalmente, las instituciones educativas manejan las notas en cuadernos físicos o planillas de Excel, lo cual es:
- ❌ Lento y propenso a errores
- ❌ Difícil de acceder desde cualquier lugar
- ❌ No proporciona cálculos automáticos

**Academix soluciona estos problemas** mediante un sistema digital, automatizado y fácil de usar.

---

## 📁 Estructura del Proyecto

```
ACADEMIX/
│
├── src/
│   ├── auth/                    # Módulo de Autenticación
│   │   └── Login.java
│   │
│   ├── users/                   # Módulo de Usuarios
│   │   └── User.java
│   │
│   ├── subjects/                # Módulo de Materias
│   │   └── Subject.java
│   │
│   ├── notes/                   # Módulo de Notas
│   │   └── Note.java
│   │
│   ├── calculator/              # Módulo de Cálculos ⭐
│   │   └── GradeCalculator.java
│   │
│   ├── tests/                   # Módulo de Pruebas
│   │   ├── AcademixTests.java
│   │   └── AcademixTestsInteractivo.java
│   │
│   └── App.java                 # Punto de entrada principal
│
└── README.md
```

---

## 🧩 Módulos del Sistema

### 1. Módulo de Autenticación (`auth`)

**Archivo:** `Login.java`

**Propósito:** Gestionar el acceso al sistema mediante usuario y contraseña.

**Atributos:**
- `username` (String): Nombre de usuario
- `password` (String): Contraseña del usuario

**Métodos:**
- `autenticar(String user, String pass)`: Verifica si las credenciales son correctas
  - **Retorna:** `true` si son correctas, `false` si no

**Ejemplo de uso:**
```java
Login login = new Login();
login.username = "admin";
login.password = "1234";

if (login.autenticar("admin", "1234")) {
    System.out.println("Acceso concedido");
}
```

---

### 2. Módulo de Usuarios (`users`)

**Archivo:** `User.java`

**Propósito:** Representar a los usuarios del sistema (estudiantes, docentes, acudientes).

**Atributos:**
- `nombre` (String): Nombre completo del usuario
- `correo` (String): Correo electrónico
- `telefono` (String): Número de teléfono
- `rol` (String): Rol en el sistema (Estudiante/Docente/Acudiente)

**Métodos:**
- `mostrarInfo()`: Imprime toda la información del usuario en consola

**Ejemplo de uso:**
```java
User estudiante = new User();
estudiante.nombre = "Kevin Betancur";
estudiante.correo = "kevin@academix.com";
estudiante.telefono = "123456789";
estudiante.rol = "Estudiante";

estudiante.mostrarInfo();
```

---

### 3. Módulo de Materias (`subjects`)

**Archivo:** `Subject.java`

**Propósito:** Representar las materias o asignaturas del programa académico.

**Atributos:**
- `nombre` (String): Nombre de la materia (ej: "Matemáticas")
- `codigo` (String): Código único de la materia (ej: "MAT101")
- `docenteId` (String): ID del docente que imparte la materia

**Métodos:**
- `mostrarInfo()`: Imprime la información de la materia

**Ejemplo de uso:**
```java
Subject materia = new Subject();
materia.nombre = "Programación";
materia.codigo = "PRG101";
materia.docenteId = "DOC001";

materia.mostrarInfo();
```

---

### 4. Módulo de Notas (`notes`)

**Archivo:** `Note.java`

**Propósito:** Representar una calificación individual de una actividad.

**Atributos:**
- `valor` (double): La calificación numérica (0.0 - 5.0)
- `descripcion` (String): Descripción de la actividad (ej: "Examen parcial")
- `fecha` (String): Fecha de registro
- `materia` (String): Materia a la que pertenece

**Métodos:**
- `esValida()`: Verifica si la nota está entre 0 y 5
- `esAprobatoria()`: Verifica si la nota es mayor o igual a 3.0
- `mostrarInfo()`: Muestra toda la información de la nota

**Ejemplo de uso:**
```java
Note nota = new Note();
nota.valor = 4.5;
nota.descripcion = "Examen final";
nota.fecha = "30/09/2025";
nota.materia = "Matemáticas";

if (nota.esAprobatoria()) {
    System.out.println("¡Aprobado!");
}
```

---

### 5. Módulo de Cálculos ⭐ (`calculator`)

**Archivo:** `GradeCalculator.java`

**Propósito:** Este es el módulo más importante del sistema. Contiene todas las funciones para calcular promedios.

#### **Función 1: `calcularPromedioMateria()`**

Calcula el promedio de **UNA materia** basándose en múltiples actividades.

**Parámetros:**
- `nombreMateria` (String): Nombre de la materia
- `actividades` (double[]): Array con las notas de cada actividad

**Retorna:** El promedio calculado (double)

**Validaciones:**
- ✅ Verifica que haya al menos 1 actividad
- ✅ Todas las notas deben estar entre 0 y 5
- ✅ Muestra si la materia está aprobada (≥ 3.0) o reprobada

**Ejemplo:**
```java
double[] actividades = {4.5, 4.8, 4.2};
double promedio = GradeCalculator.calcularPromedioMateria("Matemáticas", actividades);
// Resultado: 4.5
```

**Salida en consola:**
```
╔════════════════════════════════════════════════╗
║       PROMEDIO DE MATERIA - Matemáticas       ║
╚════════════════════════════════════════════════╝

📋 ACTIVIDADES:

   Actividad 1: 4.5
   Actividad 2: 4.8
   Actividad 3: 4.2

──────────────────────────────────────────────────
   Promedio de Matemáticas: 4.50
   Estado: ✅ APROBADA
──────────────────────────────────────────────────
```

---

#### **Función 2: `calcularPromedioGeneral()`**

Calcula el promedio general del estudiante en **TODAS sus materias**.

**Parámetros:**
- `materias` (String[]): Array con los nombres de las materias
- `notas` (double[]): Array con el promedio de cada materia

**Retorna:** void (imprime el reporte en consola)

**Validaciones:**
- ✅ Debe haber al menos 5 materias
- ✅ La cantidad de materias debe coincidir con la cantidad de notas
- ✅ Todas las notas deben estar entre 0 y 5

**Ejemplo:**
```java
String[] materias = {"Matemáticas", "Español", "Ciencias", "Inglés", "Historia"};
double[] notas = {4.5, 4.0, 3.7, 4.9, 2.8};

GradeCalculator.calcularPromedioGeneral(materias, notas);
```

**Salida en consola:**
```
╔════════════════════════════════════════════════╗
║         ACADEMIX - REPORTE DE NOTAS            ║
╚════════════════════════════════════════════════╝

📋 DETALLE POR MATERIA:

   Matemáticas              | Nota: 4.5 | ✅ APROBADA
   Español                  | Nota: 4.0 | ✅ APROBADA
   Ciencias Naturales       | Nota: 3.7 | ✅ APROBADA
   Inglés                   | Nota: 4.9 | ✅ APROBADA
   Historia                 | Nota: 2.8 | ❌ REPROBADA

──────────────────────────────────────────────────

📊 RESUMEN ACADÉMICO:

   Total de materias:       5
   Materias aprobadas:      4
   Materias reprobadas:     1
   Promedio General:        4.18

──────────────────────────────────────────────────

🎉 ¡FELICITACIONES! Has APROBADO el período académico.

══════════════════════════════════════════════════
```

---

#### **Función 3: `calcularPromedioCompleto()` ⭐ (LA MÁS AVANZADA)**

Esta es la función más completa. Calcula:
1. El promedio de cada materia (con todas sus actividades)
2. El promedio general del período
3. Un reporte completo y detallado

**Parámetros:**
- `materias` (String[]): Array con los nombres de las materias
- `actividadesPorMateria` (double[][]): Array bidimensional con las actividades de cada materia

**Estructura del array bidimensional:**
```java
double[][] actividades = {
    {4.5, 4.8, 4.2},  // Actividades de Matemáticas
    {4.0, 3.8, 4.3},  // Actividades de Español
    {3.5, 3.7, 4.0}   // Actividades de Ciencias
};
```

**Ejemplo completo:**
```java
String[] materias = {"Matemáticas", "Español", "Ciencias", "Inglés", "Historia"};

double[][] actividades = {
    {4.5, 4.8, 4.2},      // Matemáticas: 3 actividades
    {4.0, 3.8, 4.3},      // Español: 3 actividades
    {3.5, 3.7, 4.0},      // Ciencias: 3 actividades
    {4.7, 4.9, 5.0},      // Inglés: 3 actividades
    {2.8, 3.2, 3.5}       // Historia: 3 actividades
};

GradeCalculator.calcularPromedioCompleto(materias, actividades);
```

**Salida en consola:**
```
╔════════════════════════════════════════════════╗
║      ACADEMIX - REPORTE COMPLETO DE NOTAS      ║
╚════════════════════════════════════════════════╝

📋 DETALLE POR MATERIA Y ACTIVIDADES:

▶ Matemáticas:
     Actividad 1: 4.5
     Actividad 2: 4.8
     Actividad 3: 4.2
   → Promedio: 4.50 | ✅ APROBADA

▶ Español:
     Actividad 1: 4.0
     Actividad 2: 3.8
     Actividad 3: 4.3
   → Promedio: 4.03 | ✅ APROBADA

▶ Ciencias Naturales:
     Actividad 1: 3.5
     Actividad 2: 3.7
     Actividad 3: 4.0
   → Promedio: 3.73 | ✅ APROBADA

▶ Inglés:
     Actividad 1: 4.7
     Actividad 2: 4.9
     Actividad 3: 5.0
   → Promedio: 4.87 | ✅ APROBADA

▶ Historia:
     Actividad 1: 2.8
     Actividad 2: 3.2
     Actividad 3: 3.5
   → Promedio: 3.17 | ✅ APROBADA

══════════════════════════════════════════════════

📊 RESUMEN FINAL DEL PERÍODO:

   Total de materias:       5
   Materias aprobadas:      5
   Materias reprobadas:     0
   PROMEDIO GENERAL:        4.06

──────────────────────────────────────────────────

🎉 ¡FELICITACIONES! Has APROBADO el período académico.

══════════════════════════════════════════════════
```

---

### 6. Módulo de Pruebas (`tests`)

#### **Archivo 1: `AcademixTests.java`**

Contiene pruebas **automáticas** con datos predefinidos. Útil para:
- ✅ Demostrar todas las funcionalidades rápidamente
- ✅ Verificar que todo funciona correctamente
- ✅ Presentaciones donde no se necesita interacción

**Método principal:**
- `ejecutarTodasLasPruebas()`: Ejecuta todas las pruebas automáticamente

---

#### **Archivo 2: `AcademixTestsInteractivo.java`**

Contiene pruebas **interactivas** donde el usuario ingresa datos mediante `Scanner`. Incluye un menú completo con 8 opciones:

**Opciones del menú:**

1. **Probar Sistema de Login** - Ingresas usuario y contraseña
2. **Registrar Usuario** - Ingresas datos de un nuevo usuario
3. **Registrar Materia** - Ingresas datos de una materia
4. **Registrar Nota Individual** - Ingresas una nota específica
5. **Calcular Promedio de UNA Materia** - Ingresas actividades de una materia
6. **Calcular Promedio General** - Ingresas promedios de todas las materias
7. **Calcular Reporte Completo ⭐** - La opción más completa
8. **Ejecutar todas las pruebas automáticas**
0. **Salir**

---

## 🚀 Guía de Uso

### Instalación y Ejecución

#### **Requisitos:**
- Java JDK 8 o superior
- Un IDE (VS Code, Eclipse, IntelliJ) o compilador de Java

#### **Pasos para ejecutar:**

1. **Clona o descarga el proyecto**

2. **Navega a la carpeta del proyecto**
   ```bash
   cd ACADEMIX
   ```

3. **Compila el proyecto**
   ```bash
   javac -d bin src/**/*.java
   ```

4. **Ejecuta la aplicación**
   ```bash
   java -cp bin App
   ```

---

### Uso Básico

#### **Modo Automático:**

En `App.java`, descomenta esta línea:
```java
AcademixTests.ejecutarTodasLasPruebas();
```

Ejecuta y verás todas las pruebas automáticas.

---

#### **Modo Interactivo (Recomendado para demostraciones):**

En `App.java`, usa esta línea:
```java
AcademixTestsInteractivo.ejecutarPruebasInteractivas();
```

Ejecuta y verás el menú interactivo donde puedes ingresar tus propios datos.

---

### Ejemplos de Flujos de Uso

#### **Flujo 1: Calcular promedio de una materia**

1. Ejecuta el programa
2. Selecciona opción **5**
3. Ingresa el nombre de la materia: `Matemáticas`
4. Ingresa cantidad de actividades: `3`
5. Ingresa las notas:
   - Actividad 1: `4.5`
   - Actividad 2: `4.8`
   - Actividad 3: `4.2`
6. El sistema calcula y muestra: Promedio = 4.5 ✅ APROBADA

---

#### **Flujo 2: Calcular promedio general del período**

1. Ejecuta el programa
2. Selecciona opción **6**
3. Ingresa cantidad de materias: `5`
4. Para cada materia ingresa:
   - Nombre de la materia
   - Promedio de la materia (ya calculado previamente)
5. El sistema muestra el reporte completo con promedio general

---

#### **Flujo 3: Reporte completo (Más impresionante) ⭐**

1. Ejecuta el programa
2. Selecciona opción **7**
3. Ingresa cantidad de materias: `5`
4. Para cada materia:
   - Ingresa nombre de la materia
   - Ingresa cantidad de actividades
   - Ingresa cada nota de cada actividad
5. El sistema:
   - Calcula el promedio de cada materia
   - Calcula el promedio general
   - Muestra un reporte completo y detallado

---

## 💡 Ejemplos de Código

### Ejemplo 1: Uso básico de todas las clases

```java
// Crear usuario
User estudiante = new User();
estudiante.nombre = "Kevin Betancur";
estudiante.correo = "kevin@academix.com";
estudiante.rol = "Estudiante";
estudiante.mostrarInfo();

// Crear materia
Subject materia = new Subject();
materia.nombre = "Programación";
materia.codigo = "PRG101";
materia.mostrarInfo();

// Crear nota
Note nota = new Note();
nota.valor = 4.5;
nota.descripcion = "Examen final";
nota.materia = "Programación";
nota.mostrarInfo();

// Verificar login
Login login = new Login();
login.username = "admin";
login.password = "1234";
boolean acceso = login.autenticar("admin", "1234");
```

---

### Ejemplo 2: Calcular promedio de una materia

```java
String materia = "Matemáticas";
double[] actividades = {4.5, 4.8, 4.2, 4.0};

double promedio = GradeCalculator.calcularPromedioMateria(materia, actividades);
System.out.println("Promedio: " + promedio);
```

---

### Ejemplo 3: Calcular promedio general

```java
String[] materias = {
    "Matemáticas",
    "Español",
    "Ciencias Naturales",
    "Inglés",
    "Historia"
};

double[] notas = {4.5, 4.0, 3.7, 4.9, 2.8};

GradeCalculator.calcularPromedioGeneral(materias, notas);
```

---

### Ejemplo 4: Reporte completo con arrays bidimensionales

```java
String[] materias = {"Matemáticas", "Español", "Ciencias"};

// Array bidimensional: cada fila es una materia, cada columna es una actividad
double[][] actividades = {
    {4.5, 4.8, 4.2},  // Matemáticas tiene 3 actividades
    {4.0, 3.8},       // Español tiene 2 actividades
    {3.5, 3.7, 4.0, 4.2}  // Ciencias tiene 4 actividades
};

GradeCalculator.calcularPromedioCompleto(materias, actividades);
```

---

## ❓ Preguntas Frecuentes

### ¿Por qué necesito al menos 5 materias?

Esto simula un período académico real. Un estudiante típicamente tiene 5 o más materias por período.

---

### ¿Las notas pueden ser decimales?

Sí, las notas pueden tener decimales (ej: 4.5, 3.8, 4.25). El sistema acepta valores entre 0.0 y 5.0.

---

### ¿Qué pasa si ingreso una nota mayor a 5?

El sistema valida automáticamente y muestra un mensaje de error:
```
❌ ERROR: La nota debe estar entre 0 y 5.
```

---

### ¿Cuál es la nota mínima para aprobar?

**3.0** es la nota mínima aprobatoria (sistema colombiano estándar).

---

### ¿Puedo tener diferentes cantidades de actividades por materia?

**¡Sí!** Con la función `calcularPromedioCompleto()` cada materia puede tener diferente cantidad de actividades:
```java
double[][] actividades = {
    {4.5, 4.8, 4.2},           // Materia 1: 3 actividades
    {4.0, 3.8, 4.3, 4.5},      // Materia 2: 4 actividades
    {3.5, 3.7}                 // Materia 3: 2 actividades
};
```

---

### ¿Cómo cambio entre modo automático e interactivo?

En el archivo `App.java`, comenta/descomenta las líneas:

```java
// Modo automático
// AcademixTests.ejecutarTodasLasPruebas();

// Modo interactivo
AcademixTestsInteractivo.ejecutarPruebasInteractivas();
```

---

### ¿Qué conceptos de programación usa este proyecto?

- ✅ **Programación Orientada a Objetos** (clases, objetos, atributos, métodos)
- ✅ **Arrays** (simples y bidimensionales)
- ✅ **Ciclos** (for, while)
- ✅ **Condicionales** (if-else, switch)
- ✅ **Validaciones** de datos
- ✅ **Entrada de datos** (Scanner)
- ✅ **Modularización** (separación en paquetes)
- ✅ **Documentación** (JavaDoc)
- ✅ **Manejo de errores**

---

## 🎓 Conclusión

**Academix** es un sistema completo de gestión de notas que demuestra conocimientos sólidos en:

1. ✅ Estructuración de proyectos Java
2. ✅ Programación orientada a objetos
3. ✅ Manejo de arrays y estructuras de datos
4. ✅ Validación de datos y manejo de errores
5. ✅ Interacción con el usuario mediante Scanner
6. ✅ Generación de reportes y cálculos automáticos
7. ✅ Documentación profesional del código


---

## 📞 Contacto y Soporte

**Desarrollador:**
**Institución:** CESDE
**Proyecto:** Academix - Sistema de Gestión de Notas

---

## 📝 Notas Adicionales

### Posibles Mejoras Futuras

- 🔄 Persistencia de datos (guardar en archivos o base de datos)
- 🔐 Sistema de roles más robusto
- 📊 Gráficos y estadísticas visuales
- 📧 Envío de reportes por correo
- 🌐 Interfaz gráfica (GUI) o aplicación web
- 📱 Versión móvil

### Limitaciones Actuales

- Los datos se pierden al cerrar el programa (no hay persistencia)
- Solo funciona en consola (no tiene interfaz gráfica)
- El sistema de login es básico (sin encriptación)

---

**¡Gracias por usar Academix! 🎉**
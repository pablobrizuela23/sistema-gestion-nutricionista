# 🥗 Sistema de Gestión para Nutricionistas

Aplicación de escritorio desarrollada en **Java Swing** para la gestión integral de pacientes, planes nutricionales y controles.  
El sistema permite a los profesionales de la nutrición administrar información de pacientes, asignar planes alimenticios, registrar controles y generar reportes.  
Incluye conexión a base de datos **MariaDB/MySQL**, validaciones y una interfaz gráfica intuitiva.

---

## ✨ Características
- 👩‍⚕️ **Gestión de pacientes**: alta, baja, modificación y consulta.
- 📋 **Administración de planes nutricionales** personalizados.
- 📅 **Registro de controles periódicos** y evolución del paciente.
- 📊 **Generación de reportes** de progreso y estado nutricional.
- 🔒 Validaciones de datos y manejo de errores.
- 🖥️ Interfaz gráfica amigable con **Java Swing**.

---

## 🛠️ Tecnologías usadas
- ☕ **Java JDK 17+**
- 🎨 **Java Swing**
- 🗄️ **MariaDB/MySQL**
- 🔌 **JDBC**
- 📦 Librerías externas incluidas en la carpeta `lib/`:
  - Conector JDBC para MariaDB/MySQL.
  - Librerías gráficas adicionales si corresponde.

---

## 📦 Requisitos
- Java JDK 17 o superior.
- IntelliJ IDEA o NetBeans.
- MariaDB/MySQL (puede usarse XAMPP para levantar el servidor).
- Dependencias externas incluidas en la carpeta `lib/`.

---

## ⚙️ Configuración

### 1. Clonar el repositorio
```bash
git clone https://github.com/JNZader-Vault/Nutricionista73Group_4.git
```

### 2. Abrir el proyecto
- Abrir en IntelliJ IDEA o NetBeans.

- Configurar el SDK de Java (mínimo JDK 17).

### 3. Agregar librerías externas
En IntelliJ:

1. File > Project Structure > Modules > Dependencies > + > JARs or Directories

2. Seleccionar las librerías dentro de la carpeta lib/.

3. Aplicar cambios.

### 4. Configurar la base de datos
1. Iniciar XAMPP y activar el módulo MySQL.

2. Crear la base de datos y tablas necesarias (ejemplo):

```bash
CREATE DATABASE nutricionista;
USE nutricionista;

CREATE TABLE paciente (
    idPaciente INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50),
    apellido VARCHAR(50),
    edad INT,
    peso DOUBLE,
    altura DOUBLE,
    estado BOOLEAN
);

CREATE TABLE plan (
    idPlan INT AUTO_INCREMENT PRIMARY KEY,
    descripcion VARCHAR(255),
    fechaInicio DATE,
    fechaFin DATE,
    idPaciente INT,
    FOREIGN KEY (idPaciente) REFERENCES paciente(idPaciente)
);

CREATE TABLE control (
    idControl INT AUTO_INCREMENT PRIMARY KEY,
    idPaciente INT,
    fecha DATE,
    peso DOUBLE,
    observaciones VARCHAR(255),
    FOREIGN KEY (idPaciente) REFERENCES paciente(idPaciente)
);

```


3. Configurar la clase Conexion con usuario, contraseña y nombre de base de datos:
   ```bash
   Connection con = DriverManager.getConnection(
    "jdbc:mysql://localhost:3306/nutricionista", "root", ""


## ▶️ Uso
1. Inicia el servidor MySQL desde XAMPP (o directamente MariaDB).

2. Abre el proyecto en IntelliJ.

3. Configura una Run Configuration para ejecutar la clase principal (ejemplo: Main).

4. Ejecuta el programa:

- Run > Run 'Main'

5. Se abrirá la ventana Swing con las siguientes opciones:

- Gestión de Pacientes.

- Gestión de Planes Nutricionales.

- Registro de Controles.

- Reportes de Evolución.

---

## 📸 Capturas de pantalla
![Gestión de busquedas](screenshots/busquedas.PNG)
![Gestión de comidas](screenshots/comidas.PNG)
![Gestion de consulta](screenshots/consulta.PNG)
![Registro de control](screenshots/control.PNG)
![Registro de dieta](screenshots/dieta.PNG)
![Gestión de paciente](screenshots/paciente.PNG)

---

## 👨‍💻 Autor
Grupo 4
- Brizuela Pablo
- Lencina Rocío
- Moreno Iván
- Zader Javier

---

## 🙏 Agradecimientos
- A la Universidad de San Luis por el marco académico.

- A la comunidad de Java por las librerías y soporte.

- A todos los integrantes del Grupo 4 que colaboraron en el desarrollo.

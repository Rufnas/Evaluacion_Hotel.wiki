# **Wiki: Guía de Instalación Local**  

## 🛠 **Requisitos Previos**  
Antes de ejecutar el proyecto, asegúrate de tener instalado:  
- **Java JDK 8+** ([Descargar aquí](https://www.oracle.com/java/technologies/javase-downloads.html))  
- **Apache Tomcat 9.x+** ([Descargar aquí](https://tomcat.apache.org/download-90.cgi))  
- **Eclipse IDE for Enterprise Java Developers** ([Descargar aquí](https://www.eclipse.org/downloads/packages/))  
- **MySQL (u otro gestor de bases de datos)** ([MySQL Community Server](https://dev.mysql.com/downloads/mysql/))  

---

## 📥 **Pasos para Instalar y Ejecutar el Proyecto**  

### **1. Importar el Proyecto en Eclipse**  
1. Abre **Eclipse** y selecciona:  
   - `File → Import → WAR file` (si ya tienes el `.WAR` generado).  
   - O bien, importa el proyecto como **"Dynamic Web Project"** si tienes los fuentes.  

2. Si usas el `.WAR`:  
   - Selecciona el archivo y haz clic en **Finish**.  
   - Eclipse lo desplegará automáticamente en el servidor Tomcat integrado.  

---

### **2. Configurar la Base de Datos**  
El proyecto incluye un script SQL (`/database/hotel_db.sql`) para crear las tablas necesarias.  

#### **Pasos para MySQL:**  
1. Ejecuta MySQL (o tu gestor de bases de datos).  
2. Crea una base de datos:  
   ```sql
   CREATE DATABASE hotel_db;
   USE hotel_db;
   ```  
3. Importa el script SQL:  
   - Método 1: Ejecútalo directamente en tu cliente MySQL (como MySQL Workbench).  
   - Método 2: Usa la línea de comandos:  
     ```bash
     mysql -u [usuario] -p hotel_db < /ruta/hotel_db.sql
     ```  

#### **Configurar Conexión en el Proyecto**  
- Asegúrate de que el archivo I_Constantes tiene los datos correctos de la Base de datos. Por Ejemplo:
  ```
        String BD = "jsp_hotel_richi";
	String DRIVER = "com.mysql.cj.jdbc.Driver";
	String CONEXION = "jdbc:mysql://localhost:3306/"+BD;
	String USUARIO = "root";
	String PASS = "1234";
  ```  
- Si usas otro gestor (PostgreSQL, Oracle), modifica el *JDBC driver* en `/WEB-INF/lib/`.  

---

### **3. Arrancar el Servidor Tomcat desde Eclipse**  
1. Ve a la pestaña **Servers** en Eclipse.  
2. Haz clic derecho → **New → Server** → Selecciona *Apache Tomcat*.  
3. Configura la ruta donde instalaste Tomcat.  
4. Arrastra tu proyecto al servidor creado.  
5. Inicia el servidor con el botón **Start** (▶️).  

---

## 📌 **Notas Adicionales**  
- Si usas **Maven/Gradle**, actualiza las dependencias en `pom.xml` o `build.gradle`.  

---  
**Autor**: Ricardo Castellanos  
**Última actualización**: 10/06/2025
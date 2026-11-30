# 🎓 Proyecto Semestral — Trivias UTP (TriviasMvp)
Fecha: 30/11/2026  
Asignatura: Herramienta de Programación Aplicada III (1199) · Grupo 1IL133 · II Semestre 2026

## 📚 Contenido del Repositorio
En este proyecto semestral se desarrolló una aplicación web en **ASP.NET Core MVC (.NET 8)** conectada a **MySQL (`trivias_mvp`)**, utilizando programación orientada a objetos, arquitectura en capas (Controladores, Servicios con Interfaces, Capa de Datos, Modelos y ViewModels), control de sesiones y roles.

La aplicación consiste en una plataforma gamificada de **Trivias UTP** con progresión por temas y niveles, códigos QR, ranking, premios, avatares con foto personalizable, música de fondo durante el quiz, canción de victoria o derrota mediante **Web Audio API**, e imágenes animadas de resultado.

## 📌 Módulos incluidos
- 🔐 **Autenticación y Roles** (`admin`, `operativo`, `jugador`)
- 🎮 **Juego de Trivias** (una pregunta a la vez, cronómetro y validación en servidor)
- 🎵 **Música y Sonidos** (música de fondo en el quiz, efectos de acierto/error y canción de victoria o derrota)
- 🖼️ **Imágenes de Resultado y Premios** (imágenes animadas según el porcentaje obtenido)
- 🧑‍🎨 **Gestión de Avatares** (galería predefinida y subida/edición de foto propia)
- 📱 **Sets QR** (códigos QR imprimibles para jugar desde el celular)
- 📊 **Dashboard y Reportes** (métricas generales, evaluaciones y exportación a Excel `.xlsx`)

## 🛠️ Tecnologías Utilizadas
- 💻 **Lenguaje:** C#, JavaScript, HTML5, CSS3, SQL
- 🧩 **Framework:** ASP.NET Core MVC (.NET 8) & Bootstrap 5
- 🗄️ **Base de Datos:** MySQL 8 (`trivias_mvp` con `MySql.Data`)
- 🔊 **Audio:** Web Audio API (`sonidos.js`)
- 📊 **Librerías:** ClosedXML, DataTables, qrcodejs
- 🖥️ **IDE:** Visual Studio
- 📦 **Control de versiones:** Git & GitHub

## 📸 Capturas de Pantalla y Módulos

### 📖 Módulo 1: Conexión a MySQL y Arquitectura en Capas
En este módulo se conecta la aplicación a la base de datos `trivias_mvp` mediante `ConexionDB.cs` y `appsettings.json`, utilizando consultas parametrizadas y la vista `v_progreso_nivel` para el cálculo de avance.

📸 Captura de pantalla:  
`Conexión a MySQL y Login`

### 📖 Módulo 2: Juego Interactivo y Música de Fondo
El jugador elige un tema y nivel desbloqueado (`Novato` → `Principiante` → `Experto`). Mientras responde las preguntas se reproduce una canción de fondo en bucle con `sonidos.js`, además de efectos al acertar o fallar.

📸 Captura de pantalla:  
`Pantalla de Juego y Música de Fondo`

### 📖 Módulo 3: Resultados, Canción de Victoria/Derrota e Imágenes
Al finalizar el quiz, la vista de resultado muestra la imagen animada correspondiente al porcentaje obtenido (desde la tabla `imagenes_resultado`), reproduce la canción de victoria o derrota, entrega premios con puntos de bono y permite evaluar la experiencia.

📸 Captura de pantalla:  
`Pantalla de Resultado (Victoria / Derrota)`

### 📖 Módulo 4: Cambio de Foto de Avatar
El usuario puede seleccionar un avatar de la galería o subir su propia imagen (`JPG`, `PNG`, `GIF` o `WEBP`) con vista previa antes de guardar, editarla o activarla/desactivarla sin eliminar registros.

📸 Captura de pantalla:  
`Gestión de Mi Avatar`

### 📖 Módulo 5: Gestión Administrativa, Códigos QR y Reportes
Los roles `admin` y `operativo` administran usuarios, temas, niveles, preguntas, premios y sets QR, y pueden consultar el dashboard y descargar el reporte de jugadores en Excel (`.xlsx`).

📸 Captura de pantalla:  
`Dashboard Administrativo y Reporte Excel`

## ⚙️ Instalación Rápida
1. Importar `Database/trivias_mvp.sql` en MySQL 8.
2. Colocar la contraseña de MySQL en `appsettings.json` (`Pwd=...`).
3. Ejecutar `dotnet restore` y `dotnet run` (o presionar **F5** en Visual Studio).

## 📁 Estructura de Carpetas o Directorios
```text
├── Controllers/
├── Data/
├── Database/
├── Documentacion/
├── Helpers/
├── Models/
├── Services/
├── ViewModels/
├── Views/
├── wwwroot/
├── appsettings.json
├── Program.cs
├── TriviasMvp.csproj
└── README.md
```

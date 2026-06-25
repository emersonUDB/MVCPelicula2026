# MVCPelicula

Aplicación web ASP.NET Core MVC para gestión de películas, construida con .NET 10.

## 📋 Descripción

MVCPelicula es una aplicación web que permite administrar un catálogo de películas. Incluye funcionalidades para gestionar información como título, fecha de lanzamiento, género y precio.

## 🛠️ Tecnologías

- .NET 10.0
- ASP.NET Core MVC
- Entity Framework Core 10.0.9
- Bootstrap 5
- jQuery

## 📦 Prerequisitos

Antes de ejecutar el proyecto, asegúrate de tener instalado:

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) o superior

Para verificar tu instalación de .NET, ejecuta:

```bash
dotnet --version
```

## 🚀 Cómo ejecutar el proyecto

### En Windows

1. **Clonar o descargar el proyecto** (si aún no lo has hecho)

2. **Abrir una terminal** (PowerShell, CMD o Terminal de Windows)

3. **Navegar al directorio del proyecto:**
   ```powershell
   cd ruta\al\proyecto\MVCPelicula
   ```

   Por ejemplo: `cd C:\Proyectos\MVCPelicula`

4. **Restaurar las dependencias:**
   ```powershell
   dotnet restore
   ```

5. **Compilar el proyecto:**
   ```powershell
   dotnet build
   ```

6. **Ejecutar el proyecto:**
   ```powershell
   dotnet run --project MVCPelicula
   ```

7. **Abrir en el navegador:**
   - La aplicación estará disponible en: `https://localhost:7292` o `http://localhost:5080`
   - La URL exacta se mostrará en la terminal después de ejecutar

#### Usando Visual Studio (Windows)

1. Abrir el archivo `MVCPelicula.slnx` con Visual Studio 2026
2. Presionar `F5` o hacer clic en el botón "Iniciar" (▶️)
3. La aplicación se abrirá automáticamente en tu navegador predeterminado

### En macOS

1. **Abrir Terminal**

2. **Navegar al directorio del proyecto:**
   ```bash
   cd ruta/al/proyecto/MVCPelicula
   ```

   Por ejemplo: `cd ~/Proyectos/MVCPelicula`

3. **Restaurar las dependencias:**
   ```bash
   dotnet restore
   ```

4. **Compilar el proyecto:**
   ```bash
   dotnet build
   ```

5. **Ejecutar el proyecto:**
   ```bash
   dotnet run --project MVCPelicula
   ```

6. **Abrir en el navegador:**
   - La aplicación estará disponible en: `https://localhost:7292` o `http://localhost:5080`
   - Copia la URL que aparece en la terminal y pégala en tu navegador

#### Usando VS Code (macOS)

1. Instalar la extensión [C# Dev Kit](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csdevkit)
2. Abrir la carpeta del proyecto: `File > Open Folder...`
3. Abrir la paleta de comandos (`Cmd + Shift + P`) y ejecutar `.NET: Run`
4. La aplicación se abrirá automáticamente en tu navegador predeterminado

#### Usando Rider (macOS)

1. Abrir el archivo `MVCPelicula.slnx` con Rider
2. Hacer clic en el botón "Run" o presionar `Ctrl + R`
3. La aplicación se abrirá automáticamente en tu navegador predeterminado

## 🔧 Configuración

Para cambiar el puerto de ejecución, edita el archivo `Properties/launchSettings.json` o ejecuta:

```bash
dotnet run --project MVCPelicula --urls "https://localhost:7292;http://localhost:5080"
```

## 📁 Estructura del proyecto

```
MVCPelicula/
├── Controllers/          # Controladores MVC
│   └── HomeController.cs
├── Models/              # Modelos de datos
│   └── ErrorViewModel.cs
├── Views/               # Vistas Razor
│   ├── Home/
│   └── Shared/
├── wwwroot/            # Archivos estáticos (CSS, JS, imágenes)
├── appsettings.json    # Configuración de la aplicación
└── Program.cs          # Punto de entrada de la aplicación
```

## 🎯 Características

- ✅ Interfaz responsive con Bootstrap
- ✅ Arquitectura MVC

## 🐛 Solución de problemas

### Error de certificado HTTPS en desarrollo

**Windows:**
```powershell
dotnet dev-certs https --trust
```

**macOS:**
```bash
dotnet dev-certs https --trust
```

### Error de puerto en uso

Si el puerto está siendo utilizado por otra aplicación, especifica un puerto diferente:

```bash
dotnet run --project MVCPelicula --urls "http://localhost:5002"
```

### Problemas con dependencias

Limpia y restaura los paquetes NuGet:

```bash
dotnet clean
dotnet restore
dotnet build
```

## 📝 Licencia

Este proyecto es de código abierto y está disponible para fines educativos.

## 👤 Autor

Desarrollado como proyecto de aprendizaje de ASP.NET Core MVC.

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor, crea un Pull Request con tus mejoras.

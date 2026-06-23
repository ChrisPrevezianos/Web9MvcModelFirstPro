# Web9MvcModelFirstPro

A server-rendered ASP.NET Core Razor Pages web application developed in C# using a Model-First approach.

This project was created for educational purposes and focuses on building web applications with Razor Pages, structured models, and server-side rendering using .NET 10.

---

## Tech Stack

* C#
* .NET 10 (`net10.0`)
* ASP.NET Core Razor Pages
* Razor View Engine
* HTML
* CSS

---

## Features

* Server-side rendered web application
* Razor Pages architecture
* Model-First development approach
* Page-based routing
* Structured separation between UI and application models
* Configuration through `appsettings.json`

---

## Architecture

The project follows the Razor Pages application structure:

```text
Pages (UI + PageModels)
      ↓
Models (Application Data)
      ↓
Configuration & Services
```

---

## Project Structure

```text
Web9MvcModelFirstPro
│
├── Pages/
│   ├── *.cshtml
│   └── *.cshtml.cs
│
├── Models/
│
├── wwwroot/
│
├── appsettings.json
├── Program.cs
└── Web9MvcModelFirstPro.csproj
```

Folder responsibilities:

* **Pages/** → Razor Pages and their PageModel classes
* **Models/** → Application models
* **wwwroot/** → Static files (CSS, JavaScript, images)
* **Program.cs** → Application startup and configuration
* **appsettings.json** → Environment and application settings

---

## Prerequisites

Before running the project, install:

* .NET 10 SDK
* Visual Studio 2026 (recommended)

Verify installation:

```bash
dotnet --info
```

---

## Run Locally

Restore dependencies:

```bash
dotnet restore
```

Build the application:

```bash
dotnet build
```

Run the application:

```bash
dotnet run
```

After startup, open the generated local URL in your browser.

---

## Configuration

Application configuration is managed through:

```text
appsettings.json
```

Modify configuration values if required before running.

---

## Educational Purpose

This project was created for practice and learning in:

* ASP.NET Core Razor Pages
* Server-side web development
* Model-First application design
* Project organization and application structure
* C# web application development
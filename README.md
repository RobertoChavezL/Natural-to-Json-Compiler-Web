<h1 align="center">🌐 Natural to JSON Compiler Web</h1>

<p align="center">
Un compilador completo que traduce lenguaje natural a formato JSON,<br>
implementando análisis semántico, generación de código intermedio,<br>
código final y optimización.
</p>

---

## 📘 Información del Curso

- **Materia:** Compiladores 2  
- **Institución:** Universidad Autónoma de Tamaulipas  
- **Semestre:** Noveno semestre  
- **Profesor:** Dr. Dante Adolfo Muñoz Quintero  

---

## 👥 Integrantes del Equipo

- Carlos Verastegui Cruz  
- Roberto Chavez Lopez  

---

## 📂 Estructura del Proyecto

El proyecto sigue la siguiente estructura de directorios:
src/ → Código fuente del proyecto (Next.js + lógica del compilador)
docs/ → Documentación técnica y de usuario
examples/ → Ejemplos de entrada y salida
├── valid/ → Casos válidos
├── invalid/ → Casos con errores
└── expected/ → Resultados esperados en JSON
tests/ → Pruebas unitarias y de integración
lib/ → Librerías externas
Makefile → Script de construcción y automatización

---

## 🧩 Requisitos y Dependencias

- **Node.js:** v18 o superior  
- **NPM:** Gestor de paquetes  
- **Java:** Solo si se requiere regenerar la gramática ANTLR  

---

## ⚙️ Instrucciones de Compilación y Ejecución

### ✔️ Usando Makefile (Recomendado)

#### 1️⃣ Instalar dependencias
```bash
make install
make build
npm run dev

---

crear objeto usuario con nombre:"Juan", edad:25
{
  "usuario": {
    "nombre": "Juan",
    "edad": 25
  }
}

---

<p align="center">
Para más detalles, consulte el <a href="#">Manual de Usuario</a>.
</p>



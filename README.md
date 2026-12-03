<p align="center">
  <img src="https://raw.githubusercontent.com/isocpp/logos/master/cpp_logo.png" alt="Logo C++" width="110"/>
</p>

<h1 align="center">Manejo de Archivos en C++</h1>

<p align="center">
  <img src="https://img.shields.io/badge/LENGUAJE-C%2B%2B-00599C?style=for-the-badge" alt="Lenguaje C++"/>
  <img src="https://img.shields.io/badge/ASIGNATURA-PROGRAMACI%C3%93N%20AVANZADA-6F42C1?style=for-the-badge" alt="Programación Avanzada"/>
  <img src="https://img.shields.io/badge/REPOSITORIO-14__ARCHIVOS-0969DA?style=for-the-badge" alt="Repositorio 14_ARCHIVOS"/>
</p>

<p align="center">
  Persistencia de datos en almacenamiento secundario, flujos de entrada/salida (<code>&lt;fstream&gt;</code>), archivos de texto y binarios, modos de apertura y acceso aleatorio en C++.
</p>

---

## 📖 Descripción Conceptual

Durante la ejecución de un programa, los datos en memoria RAM son volátiles y se pierden al cerrar la aplicación. El manejo de archivos permite guardar y recuperar información de forma **persistente** en disco mediante flujos (`streams`) estandarizados en `<fstream>`.

## 📊 Diagrama de Jerarquía y Flujos en C++

```mermaid
classDiagram
    class ios_base {
        +good() bool
        +eof() bool
        +fail() bool
        +bad() bool
        +clear() void
    }
    class ios {
        +rdstate()
        +operator!()
    }
    class istream {
        +operator>>()
        +getline()
        +read()
        +seekg()
        +tellg()
    }
    class ostream {
        +operator<<()
        +write()
        +seekp()
        +tellp()
    }
    class iostream
    class ifstream {
        +open()
        +close()
    }
    class ofstream {
        +open()
        +close()
    }
    class fstream {
        +open()
        +close()
    }

    ios_base <|-- ios
    ios <|-- istream
    ios <|-- ostream
    istream <|-- iostream
    ostream <|-- iostream
    istream <|-- ifstream
    ostream <|-- ofstream
    iostream <|-- fstream
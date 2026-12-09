# Document Editor – Low-Level System Design

A simple **C++ Document Editor** project demonstrating Object-Oriented Programming (OOP) concepts and SOLID design principles through a modular, extensible document editing system.

The project allows users to create documents containing different elements, render them into a single string, and save the output using different persistence mechanisms.

## Features

- Add text to a document.
- Insert images using image paths.
- Add new lines and tab spaces.
- Render all document elements into a single document.
- Save the rendered document to a text file.
- Support multiple storage implementations through an abstraction.

## System Architecture

The project is divided into three major responsibilities:

### 1. Document Elements

`DocumentElement` is an abstract base class that defines the common interface for rendering document elements.

Implementations:

- `TextElement` – Represents text.
- `ImageElement` – Represents an image path.
- `NewLineElement` – Represents a line break.
- `TabSpaceElement` – Represents a tab space.

Each element implements the `render()` method according to its functionality.

### 2. Document Management

The `Document` class maintains a collection of document elements using a vector of pointers.

Responsibilities:

- Add elements to the document.
- Render all elements.
- Combine individual rendering outputs into a single string.

### 3. Persistence Layer

`Persistence` is an abstract class that defines the `save()` interface.

Implementations:

- `FileStorage` – Saves the rendered document to `document.txt`.
- `DBStorage` – Placeholder for future database integration.

This abstraction allows new storage mechanisms to be introduced without changing the document editor's core logic.

## OOP and SOLID Principles

The project demonstrates the following concepts:

| Concept                               | Implementation                                                                                 |
| ------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Abstraction                           | `DocumentElement`, `Persistence`                                                               |
| Encapsulation                         | Private data members                                                                           |
| Inheritance                           | Concrete element and storage classes                                                           |
| Runtime Polymorphism                  | Overriding `render()` and `save()`                                                             |
| Single Responsibility Principle (SRP) | Separate classes for document elements, document management and persistence                    |
| Open/Closed Principle (OCP)           | New document elements and storage implementations can be added through existing abstractions   |
| Dependency Inversion Principle (DIP)  | `DocumentEditor` depends on the `Persistence` abstraction rather than a concrete storage class |

## Project Structure

```text
Google Doc/
│
├── Good_Design.cpp
├── document.txt
├── README.md
│
├── .vscode/          (Not included in Git)
└── main.exe          (Not included in Git)
```

## Technologies Used

- **Language:** C++
- **Concepts:** OOP, SOLID Principles, Inheritance, Abstraction, Polymorphism
- **Libraries:** iostream, vector, string, fstream

## How to Run

### 1. Clone the repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to the project directory

```bash
cd "Google Doc"
```

### 3. Compile the program

Using GCC:

```bash
g++ -std=c++17 Good_Design.cpp -o main
```

### 4. Execute

On Windows:

```bash
.\main.exe
```

On Linux:

```bash
./main
```

## Sample Output

```text
Hello, world!
This is a real-world document editor example.
    Indented text after a tab space.
Image: [picture.jpg]

Document saved to document.txt
```

The rendered document is also saved in `document.txt`.

## Future Improvements

- Implement actual database persistence.
- Add support for additional document elements.
- Introduce smart pointers for safer memory management.
- Improve document formatting and editing capabilities.
- Implement document loading functionality.

## Learning Objective

The primary objective of this project is to understand how to design maintainable and extensible C++ applications using OOP and SOLID principles, rather than writing all functionality inside a single class.

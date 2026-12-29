# cpp04

42 Bangkok C++98 Module 04 — subtype polymorphism, deep copies, abstract classes, and pure virtual interfaces.

## Exercises

| Exercise | Binary | Focus |
| :--- | :--- | :--- |
| `ex00/` | `test` | Virtual dispatch (`Animal`/`Dog`/`Cat`) vs. non-virtual (`WrongAnimal`) |
| `ex01/` | `test` | Deep copy semantics with heap-allocated `Brain` |
| `ex02/` | `test` | Abstract base class (`AAnimal`) preventing direct instantiation |
| `ex03/` | `test` | Interfaces (`ICharacter`, `IMateriaSource`) and `AMateria` factory |

## Build

```bash
cd ex03 && make && ./test
```

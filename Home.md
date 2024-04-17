Proiect-Metode-de-Dezvoltare-Software-MDS 

<br>

## User Stories

1. Ca jucator, vreau sa imi pot salva scorul pe care l-am obtinut si sa am acces la un istoric al scorurilor obtinute de-a lungul timpului.
2. Ca jucator, vreau sa pot personaliza layout-ul nivelurilor intr-o maniera usoara.
3. Ca jucator, vreau sa pot personaliza aspectul caracterului pe care il controlez.
4. Ca designer de nivel, vreau sa pot crea usor o modificatie asupra layout-ului, pe care ulterior sa o incarc in joc.
5. Ca jucator, vreau sa pot seta dificultatea unei runde, acest lucru afectand atat performanta inamicilor, cat si scorul final ce poate fi obtinut.
6. Ca designer, vreau sa pot adauga texturi/animatii noi si sa le pot modifica pe cele existente.
7. Ca jucator, vreau sa primesc feedback sub forma de animatii din partea jocului in urma actiunilor mele.
8. Ca jucator, vreau sa pot lua decizii ce afecteaza in mod direct desfasurarea jocului.
9. Ca jucator, vreau sa pot colecta pickup-uri care sa imi dea abilitati suplimentare in timpul nivelului.
10. Ca jucator, vreau ca progresul din cadrul nivelului sa ramana salvat la inchiderea aplicatiei sau la revenirea in meniul principal.
11. Ca jucator, vreau sa am acces la un tutorial pentru a invata mecanicile și controalele jocului.
12. Ca jucator, vreau să pot personaliza setările de control.
13. Ca jucator, vreau sa existe un sistem de salvare automata si salvare manuala.

## Backlog
[Link](https://github.com/users/Razvan48/projects/2)

### EPIC - Functionalitati generale
- Sistem de istoric
- Sistem de scor
- Setare dificultate
- Responsiveness sub forma de animatii
- Influenta directa a jucatorului asupra desfasurarii jocului
- Pickup-uri ce ofera jucatorului abilitati
- Sistem de pauza joc
- Tutorial controale si mecanici joc
- Sistem salvare manuala
- Sistem salvare automata

### EPIC - Functionalitati design
- Sistem design layout nivel
- Design skin jucator
- Modificare layout nivel
- Sistem adauga si modificare resurse: animatii si texturi.
- Personalizare keybindings

### EPIC - Game Engine
- Window Manager
  - Setup GLFW
  - Setup GLAD
- Resource Manager
  - Texture
  - Shader
  - Font
  - Flipbook
- Rendering
  - Sprite Renderer
  - Text Renderer
- Input
  - Input Handler
  - Input Component
  - config/input.ini -> custom key bindings
- Collision Manager
- Camera
- Global Clock
- Game

### EPIC - Entity
- Entity Class
- Collidable Entity Class
- Texturable Entity Class
- Animated Entity Class
- A.I. Entity Class
- Health Armor Class
- Wall Class
- Bullet Class
- Weapon Class
- Button Class
- Floor Class
- Explosion Class
- Human Class
- Door Class
- Player Class
- Enemy Class


### EPIC - Teste automate
- Integrare Microsoft Unit Testing Framework for C++
- Testare incarcare texturi
- Testare incarcare shaders
- Testare incarcare fonts **TODO**
- Testare incarcare flipbook **TODO**

### EPIC - Configurare mediu de lucru
- Configurare GIT Repository
  - Creare fisier .gitignore
    - **TODO**
  - Creare submodule in Github
    - glfw
    - glm
    - freetype
  - Creare git hooks
    - post-checkout
    - post-merge
  - Creare pull_request_template.md
  - Creare Labels pentru diferite tiprui de ISSUES
    - crash
    - visual-bug
    - crash
  - Creare ISSUE_TEMPLATE
    - template pentru crash
    - template pentru dev-bug
    - template pentru visual-bug
  - Creare Github Workflow
    - Configure CI/CD pipeline using Windows GitHub-hosted runners
    - Clone Git Repository
    - Add MSBuild to PATH
    - Add VSTest.console.exe to PATH
    - Install 7zip
    - Setup project
    - Build project
    - Install Mesa to simulate OpenGL on CPU
    - Run Unit Tests
    - Publish Test Results
    - Move artifacts to Release Folder
    - Set Tag Name
    - Add tag to folder name
    - Archive Release
    - Release latest stable version
- Configurare Build System
  - Configurare Premake
    - Creare workspace
    - Creare configuratii: Debug + Release
    - Creare librarie statica GLFW
    - Creare librarie statica glad
    - Creare librarie statica freetype
    - Creare executabil principal
    - Creare librarie dinamica pentru unit tests
- Script automat pentru a genera local configuratia proiectului
  - instalare git hooks
    - post-checkout hook
    - post-merge hook
    - pre-commit hook *** TODO ***
  - rularea fisierului .lua folosind premake5

## Diagrame
### Sequence Diagram
![Sequence Diagram](https://github.com/Razvan48/Proiect-Metode-de-Dezvoltare-Software-MDS/blob/main/Diagrams/SequenceDiagram.svg)

### Class Diagram
![Class Diagram](https://github.com/Razvan48/Proiect-Metode-de-Dezvoltare-Software-MDS/blob/main/Diagrams/ClassDiagram.svg)
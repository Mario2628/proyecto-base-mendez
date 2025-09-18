Escenario: Desarrollo de una calculadora en Python de manera colaborativa

Trabajo en parejas. Cada persona será ANFITRIÓN y COLABORADOR en momentos distintos.
Se requiere programar dos operaciones avanzadas:
- Potencia
- Raíz cuadrada

Reglas:
- El ANFITRIÓN crea el repo base y SOLO implementa "potencia".
- El COLABORADOR implementa "raíz cuadrada" mediante un Pull Request al repo del ANFITRIÓN.

REQUISITOS
- Python 3.9+ instalado
- Git instalado
- Cuenta de GitHub

ESTRUCTURA
proyecto-base-tu_nombre/
  ├─ README.txt
  ├─ main.py
  └─ clases/
     └─ avanzadas.py

INSTRUCCIONES (ROL ANFITRIÓN)
1) Crear repo en GitHub: proyecto-base-tu_nombre
2) Clonar y entrar:
   git clone https://github.com/TU_USUARIO/proyecto-base-tu_nombre.git
   cd proyecto-base-tu_nombre
3) Crear rama principal si aplica:
   git branch -M main   (o master si usas ese nombre)
4) Añadir y subir base:
   git add .
   git commit -m "Base del proyecto con potencia implementada"
   git push -u origin main
5) Invitar a tu pareja a colaborar (o pedirle que haga fork)
6) Crear Issue: "Implementar raíz cuadrada"
7) Esperar Pull Request del colaborador y hacer el Merge
8) Actualizar local:
   git pull origin main

INSTRUCCIONES (ROL COLABORADOR)
1) Fork del repo del anfitrión
2) Clonar tu fork:
   git clone https://github.com/TU_USUARIO/PROYECTO_FORK.git
   cd PROYECTO_FORK
3) Crear rama de trabajo:
   git switch -c feature/raiz-cuadrada
4) Implementar raíz cuadrada en clases/avanzadas.py
5) Probar:
   python main.py
6) Commit y push:
   git add .
   git commit -m "Implementa raíz cuadrada"
   git push -u origin feature/raiz-cuadrada
7) Crear Pull Request hacia el repositorio del anfitrión:
   base: main (repo del anfitrión)  ← compare: feature/raiz-cuadrada (tu fork)
8) Avisar al anfitrión para revisión y Merge

CÓMO EJECUTAR
python main.py

EVIDENCIAS QUE SE PIDEN (tomar capturas):
- Pantalla del Fork creado en tu cuenta
- git log --oneline mostrando tu commit
- Pull Request creado
- Merge realizado
- Enlace a tu fork con la funcionalidad implementada
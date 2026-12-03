```python
from pathlib import Path

# Dossier racine
root = Path("tests-logs-python")

# Dossiers à créer
directories = [
    root / "app",
    root / "tests",
]

# Fichiers à créer
files = [
    root / "app" / "__init__.py",
    root / "app" / "calculator.py",
    root / "app" / "sensor.py",
    root / "tests" / "test_calculator.py",
    root / "tests" / "test_sensor.py",
    root / "requirements.txt",
    root / "README.md",
]

# Création des dossiers
for directory in directories:
    directory.mkdir(parents=True, exist_ok=True)

# Création des fichiers
for file in files:
    file.touch(exist_ok=True)

print(f"Arborescence créée dans : {root.resolve()}")

```

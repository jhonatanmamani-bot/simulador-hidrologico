# Simulador Hidrológico y Gestión de Riego (NiceGUI + SQLModel)

Aplicación web reactiva en Python para simular eventos de lluvia, estimar caudales pico mediante el Método Racional modificado, evaluar riesgos de desborde en quebradas/canales y gestionar derivaciones para riego agrícola.

## Requisitos
- Python 3.10 o superior

## Instalación y Ejecución
```bash
python -m venv .venv
# En Windows: .venv\Scripts\activate
# En Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
python main.py
```

Abrir en el navegador: `http://localhost:8080`

## Con Docker
```bash
docker compose up --build
```
Abrir `http://localhost:8080`. La base de datos se guarda en un volumen y no se pierde al reiniciar.

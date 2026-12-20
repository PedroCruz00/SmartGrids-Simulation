# SmartGrids Simulation

Simulador de demanda eléctrica para redes inteligentes. Permite armar una red con hogares, comercios e industrias, simular su consumo hora a hora y comparar tres formas de gestionarla:

- **Consumo fijo:** la demanda sigue su patrón normal, sin ningún ajuste.
- **Respuesta a la demanda:** el precio cambia según la carga y los consumidores ajustan su consumo.
- **Red inteligente:** además del precio, la red usa energía renovable y almacenamiento para recortar los picos.

El resultado se ve en un panel web: curva de demanda con intervalos de confianza, demanda pico y promedio, emisiones evitadas, ahorro y un mapa interactivo de la red con cada consumidor.

## Cómo funciona la simulación

- **Cadenas de Markov:** cada consumidor pasa entre cinco niveles de demanda (de muy bajo a pico) con probabilidades que cambian según la hora del día y si es día hábil o fin de semana.
- **Monte Carlo:** la simulación se repite varias veces con semillas distintas y se reportan el promedio, la desviación y el intervalo de confianza del 95 %.
- **Dinámica de sistemas:** el precio, la adopción de renovables y la capacidad de almacenamiento se retroalimentan entre sí a lo largo de la simulación.
- **Eventos discretos (SimPy):** el tiempo avanza por horas.

## Estructura

```
smart-grids-back/        API en Python (FastAPI): modelos y motor de simulación
smart-grids-dashboard/   Panel web en React: formulario, gráficas (Recharts) y red (D3)
```

Cada carpeta tiene su propio README con más detalle.

## Cómo correrlo

Se necesitan Python 3.10 o superior y Node.js 18 o superior.

**1. API** (queda en http://localhost:8000, con documentación en `/docs`):

```bash
cd smart-grids-back
pip install -r requirements.txt
python -m uvicorn main:app --reload
```

**2. Panel web** (queda en http://localhost:3000):

```bash
cd smart-grids-dashboard
npm install
npm start
```

El panel busca la API en `http://localhost:8000`. Para usar otra dirección, define `REACT_APP_API_URL`.

## Ejemplo de uso de la API

```bash
curl -X POST http://localhost:8000/simulate \
  -H "Content-Type: application/json" \
  -d '{"homes": 50, "businesses": 20, "industries": 10, "simulation_hours": 24, "monte_carlo_samples": 10, "strategy": "smart_grid"}'
```

## Autores

Proyecto académico de la Universidad Pedagógica y Tecnológica de Colombia (UPTC), hecho por Pedro Cruz, Jhon Castro, Daniel Arévalo y Daniel Benavides.

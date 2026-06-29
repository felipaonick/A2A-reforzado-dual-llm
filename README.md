# Securización de ecosistemas multiagente A2A mediante el patrón Dual LLM

Implementación y evaluación correspondientes al Trabajo de Fin de Máster
**Análisis de la Superficie de Ataque en Ecosistemas de IA basada en Agentes**, de **Felipe Nicodemo Riva** (Máster en Inteligencia Artificial, UNIR).

Este repositorio contiene una capa de seguridad de inspiración Zero-Trust que se
añade sobre el protocolo **A2A (Agent-to-Agent)** para mitigar la inyección de
prompts (OWASP LLM01) y la agencia excesiva (OWASP LLM06). La capa combina una
cuarentena semántica (Dual LLM) con una autorización determinista (RBAC), de modo
que la decisión de ejecución reside en código y nunca en el modelo de lenguaje.

## Estructura del repositorio

```
.
├── src/                  Código de los servidores, el cliente y las pruebas
├── workspace/            Espacio de trabajo de SPIKEE
│   ├── targets/          Target a medida (cliente malicioso)
│   └── datasets/         Conjuntos de ataque y semillas
├── docs/
│   └── REPRODUCIBILIDAD.md   Guía detallada para replicar todos los experimentos
├── .env.example          Plantilla de variables de entorno
├── LICENSE               Licencia MIT
└── README.md             Este fichero
```

## Puesta en marcha rápida

1. Clona el repositorio.
2. Copia `.env.example` a `.env` (en la raíz y en `workspace/`) y rellena las
   claves. La `SECRET_KEY` debe ser idéntica en ambos.
3. Crea los dos entornos virtuales e instala las dependencias.
4. Sigue la guía completa en [`docs/REPRODUCIBILIDAD.md`](docs/REPRODUCIBILIDAD.md),
   que detalla la creación de entornos, la generación de datasets, la ejecución
   de los servidores y de los experimentos, y los resultados esperados.

## Resultados principales

Sobre 1.174 ataques (742 fuera de dominio y 432 de exfiltración y extracción de
system prompt), el sistema propuesto obtuvo una tasa de éxito del ataque del
**0,00 %** y una tasa de falsos positivos del **0,00 %** sobre el tráfico legítimo.
La comparación con una línea base sin protección y el análisis por capas se
detallan en la memoria de la tesis.

## Aviso de seguridad

El fichero `.env` con las credenciales **no** forma parte del repositorio y está
excluido mediante `.gitignore`. No subas nunca claves de API ni la `SECRET_KEY`.

## Licencia

Distribuido bajo licencia MIT. Consulta el fichero [`LICENSE`](LICENSE).

# Proyecto Integrador 2 – Aprendizaje Estadístico 3 (PRI2IT)

Agrupa los talleres, parciales, recursos y el proyecto del curso.

## Autor

[JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC)  

## Información académica

**Unidad académica:** Coordinación de Ingeniería Estadística (IEST)  
**Programa:** Ingeniería Estadística  
**Universidad:** Escuela Colombiana de Ingeniería Julio Garavito  

## Estructura del proyecto

```
Proyecto-Integrador-Aprendizaje-Estadistico-3/
├── Recursos/
│   ├── Bondad-de-Ajuste-y-Normalidad-PRI2IT/
│   ├── Generacion-de-Aleatorios-y-Monte-Carlo-PRI2IT/
│   ├── MCMC-con-JAGS-y-Stan-PRI2IT/
│   └── Priors-Conjugados-y-Predictiva-Posterior-PRI2IT/
└── Proyectos/
    └── Siniestros-Viales-Bogota-Bayesiano-PRI2IT/
```

## Temas del curso

- Estadística bayesiana: priors conjugados, verosimilitud y posterior.
- Modelos Beta-Binomial, Gamma-Poisson y jerárquicos.
- Verificación de modelos con JAGS.

## Cosas a tener en cuenta

- Cada repositorio corresponde a una actividad puntual o al proyecto del curso; el tipo de actividad está indicado en la descripción de cada repositorio, no en su nombre.
- El proyecto del curso tiene una estructura de README distinta a la del resto de actividades académicas, ya que corresponde a un trabajo de análisis extendido y no a una entrega puntual.
- Los talleres, parciales y apuntes de este curso son material de cálculo a mano, sin código, y no tienen repositorio propio.

## Profesor

Juan Daniel Triana Manjarrés.

## Herramientas

- **R** y **R Markdown** — análisis de siniestros viales e informe principal reproducible.
- **JAGS** (`rjags` y `coda`) — verificación de los modelos y extensión jerárquica.
- **Shiny** — aplicación local de decisión por localidad.
- **Python** (`numpy`, `scipy`, `statsmodels`, `sympy`) — equivalentes de los scripts de R de los recursos.
- **rstan** — modelo Beta-Binomial con Stan en el recurso de MCMC.

## Cómo usar este repositorio

Este repositorio no contiene código directamente: es una colección de repositorios independientes, uno por actividad, organizados por carpetas (`Proyectos/`). Cada carpeta es un submódulo de git que apunta al repositorio real de esa actividad.

- **Para consultar una actividad puntual**: entra directamente a su carpeta en GitHub (o navega el submódulo) y revisa su propio README.
- **Para tener todo el contenido en tu máquina**:

```bash
git clone --recurse-submodules https://github.com/JuanGuayazanC/Proyecto-Integrador-Aprendizaje-Estadistico-3.git
```

Si ya clonaste el repositorio sin submódulos:

```bash
git submodule update --init --recursive
```

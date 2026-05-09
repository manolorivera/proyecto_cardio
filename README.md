# Pipeline de Análisis — Heart Disease Dataset

Análisis exploratorio del dataset cardiovascular de la UCI.
El pipeline carga, limpia y analiza 303 registros clínicos
para explorar patrones asociados a enfermedades cardíacas.

## Autor

MANUEL ESTEBAN RIVERA HUAPAYA
Instituto de Analítica y Negocios — Lima, Perú
Curso 1: Git & GitHub para Data Science

## Instalación

```
pip install ucimlrepo pandas matplotlib seaborn
```

## Ejecución

Abrir y ejecutar el notebook main.ipynb en orden.
Los datos se descargan automáticamente en la primera celda.

## Estructura del proyecto

    data/           Datos generados por el notebook (ignorados por Git)
    outputs/        Figuras y resúmenes generados (ignorados por Git)
    main.ipynb      Notebook principal del pipeline
    README.md       Descripción del proyecto
    .gitignore      Archivos excluidos del control de versiones

## Historial de la Fase 1
0d6a31c (HEAD -> main) feat: analisis exploratorio con tres visualizaciones
d1817d3 feat: limpieza de valores invalidos y duplicados
e4c7f40 feat: inspeccion inicial del dataset
21b0dfe feat: cargar dataset cardiovascular desde UCI
3c6fa61 chore: agregar notebook principal del pipeline
08a8294 chore: inicializar estructura del proyecto
## Resultado clave
El 45.9% de los pacientes del dataset presenta enfermedad cardíaca.

## Decisiones del historial
En la Fase 2 se usó `git reset HEAD~1` para deshacer un commit
cuyo mensaje no era descriptivo ("cambios"). Los archivos
modificados se conservaron y se volvieron a commitear con
un mensaje que explica claramente qué cambió y por qué.

Esta práctica es útil antes de hacer push al remoto, cuando
aún es posible reescribir el historial local sin afectar
a otros colaboradores.

    - Rama visualizaciones: boxplot de colesterol agregado.
    - Rama estadisticas: resumen por grupo de edad agregado.

## Historial final del proyecto
PS E:\Cursos\GitGitHubDataSciense\ProyectoGIT\proyecto_cardio> git log --oneline --graph                                
*   d22e366 (HEAD -> main) merge: integrar visualizaciones y estadisticas en main
|\  
| * f4324b1 (feature/estadisticas) docs: registrar cambio en README rama estadisticas
| * 82e44da feat: agregar resumen estadistico por grupo de edad
* | 2bbc59f (feature/visualizaciones) docs: registrar cambio en README rama visualizaciones
* | 5f04f9f feat: agregar boxplot de colesterol por condicion
|/  
* f241986 docs: documentar correccion de historial en README
* d9efdd5 docs: agregar resultado clave del EDA en README
* 96aec52 docs: registrar historial de fase 1 en README
* 0d6a31c feat: analisis exploratorio con tres visualizaciones
* d1817d3 feat: limpieza de valores invalidos y duplicados
* e4c7f40 feat: inspeccion inicial del dataset
* 21b0dfe feat: cargar dataset cardiovascular desde UCI
* 3c6fa61 chore: agregar notebook principal del pipeline
* 08a8294 chore: inicializar estructura del proyecto
# Bioinformática Avanzada — resoluciones

Trabajos prácticos de la materia **Bioinformática Avanzada (FCEN, UBA — 2026)**, resueltos en Python.
El recorrido va del manejo de secuencias crudas al análisis de datos de secuenciación masiva y de expresión génica,
pasando por estructuras 3D y dinámica molecular.

> El trabajo práctico final todavía no está publicado acá.

Autora: [@VaninaCavallin](https://github.com/VaninaCavallin)

---

## Qué hay acá

Un notebook autocontenido por trabajo práctico. Cada uno incluye la introducción al problema, el código comentado,
los resultados y bloques de **interpretación** separados de lo que se calculó.

| Notebook | Tema | Qué se implementó | Herramientas |
|---|---|---|---|
| [TP1](TP1_Analisis_de_secuencias.ipynb) | Secuencias y modelos nulos | Generador de secuencias al azar con frecuencias controladas; detector de ORFs en los 6 marcos de lectura con probabilidad de ser codificante, con controles positivo y negativo | Biopython, numpy |
| [TP2](TP2_Alineamiento_de_a_pares.ipynb) | Alineamiento de a pares | Dot-plot, filtros por ventana, búsqueda del mejor camino y conversión del camino a alineamiento — todo desde cero, contrastado contra BLAST | numpy, Biopython |
| [TP3](TP3_Arboles_y_alineamiento_multiple.ipynb) | Árboles y MSA | BLAST todos contra todos, matriz de distancias, árbol guía tipo UPGMA y alineamiento múltiple progresivo | Biopython (`Blast`, `Phylo`) |
| [TP4 · parte 1](TP4_parte1_HMM_globinas.ipynb) | Perfiles HMM | Construcción y búsqueda de perfiles HMM sobre 35.786 secuencias de globinas; comparación `hmmalign` vs. MAFFT | MAFFT, HMMER, Biopython |
| [TP4 · parte 2](TP4_parte2_islas_CpG.ipynb) | Markov y Viterbi | Cadenas de Markov con suavizado de Laplace, clasificador por log-verosimilitud, scanner de ventana deslizante y HMM de dos estados resuelto con Viterbi | numpy, pandas |
| [TP5](TP5_Estructuras.ipynb) | Estructuras 3D | Parseo PDB/mmCIF, geometría del sitio activo, SASA, mapas de contacto y superposición de homólogas | `Bio.PDB`, py3Dmol |
| [TP5B](TP5B_Dinamica_molecular.ipynb) | Dinámica molecular | Simulación del plegado de una proteína con un modelo de Gō; coordenada de reacción Q y temperatura de plegado | OpenMM, MDTraj, PDBFixer |
| [TP6](TP6_NGS_mapeo_y_variantes.ipynb) | NGS y llamado de variantes | Lectura del SAM a mano, perfil de profundidad y un llamador de variantes propio que escribe un VCF, validado contra GATK | Python puro, pandas |
| [TP7](TP7_Anotacion_de_variantes.ipynb) | Anotación de variantes | 78.047 variantes en pandas: clasificación por consecuencia, cruce con gnomAD y con ClinVar vía API | pandas, requests, BeautifulSoup |
| [TP8](TP8_Transcriptomica_GSEA.ipynb) | Transcriptómica | 54.675 sondas de microarray: DEGs, volcano plot, PCA, clustering jerárquico y análisis funcional por PEA y GSEA, con replicación en un segundo dataset | scikit-learn, gseapy, seaborn |

---

## Algunos resultados

- **Algoritmos clásicos escritos a mano.** El alineador del TP2, el UPGMA y el MSA progresivo del TP3, el Viterbi
  del TP4 y el llamador de variantes del TP6 están implementados desde cero, sin usar la librería que resuelve
  el problema, y contrastados contra la herramienta estándar de cada caso.
- **El llamador de variantes propio coincide con GATK.** Partiendo del archivo SAM y apilando las lecturas a mano,
  el TP6 recupera exactamente las dos variantes que GATK reporta en la región analizada, con las mismas
  profundidades y los mismos genotipos.
- **Replicación independiente en transcriptómica.** Los resultados de expresión diferencial del TP8 se repitieron
  sobre un segundo dataset del mismo tipo de tumor: el **97,4 %** de los genes significativos mantuvo el sentido
  del cambio.

---

## Cómo correrlos

```bash
pip install -r requirements.txt
jupyter lab
```

Cada notebook descarga sus propios datos la primera vez (NCBI, UniProt, PDB) y los guarda en disco para releerlos
después, así que se reproducen sin depender de la red más de una vez. Las semillas aleatorias están fijadas y
declaradas: los números citados en el texto son los que salen al reejecutar.

Tres notebooks necesitan algo más que `pip`:

- **TP4 parte 1** — MAFFT y HMMER (programas de línea de comandos, Linux o WSL).
- **TP5B** — OpenMM, PDBFixer y MDTraj, que se instalan con conda/mamba. El cómputo es pesado.
- **TP6** — el archivo SAM de la cátedra, que no se distribuye acá.

---

## Nota sobre el contenido

Este repositorio contiene **solo las resoluciones**. Las consignas, las diapositivas, los videos y los datasets
de la materia son material de la cátedra y no se redistribuyen.

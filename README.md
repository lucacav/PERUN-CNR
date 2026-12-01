# CNR@PERUN

Welcome to the repository containing the main results obtained by the Institute of Applied Mathematics and Information Technologies [(IMATI)](https://www.imati.cnr.it/) and the Institute for High-Performance Computing and Networks [(ICAR)](https://www.icar.cnr.it) of the National Research Council of Italy [(CNR)](https://www.cnr.it). All the content has been prepared within the framework of Project PERUN and contain both software products and dissemination/scientific material.  


## Organization of the Repository

The repository is organized in folders grouping results. The software is synced daily from the respective repositories at 00:15 a.m. (Europe/Rome time). 

The repo contains: 

- *tools*: software prepared during the research and tweaked only with data and functionalities needed to implement the PERUN-STEGODETECTOR (for images and stealth network traffic) and the PERUN-GENERATOR (for deobfuscating code, and produce examples).

- *papers*: "official" repositories for the research papers developed within the project and documenting the scientific advancements. 

To clone the entire repository (including the various submodules):

```bash
git clone --recurse-submodules https://github.com/lucacav/PERUN-CNR.git
```

To clone only the tools: 

```bash
git clone https://github.com/lucacav/PERUN-CNR.git
cd PERUN-CNR
git submodule update --init --recursive -- tools/
```

The majority of papers containing codes or ideas that contributed to the various PERUN tools have an associated repository, which is reported as a link within the `[REPO]` tag. All the related repositories can be cloned as well from this repo with: 

```bash
git clone https://github.com/lucacav/PERUN-CNR.git
cd PERUN-CNR
git submodule update --init --recursive -- papers/
```
## Research Papers

G. Benedetti, L. Caviglione, C. Comito, A. Falcone, M. Guarascio, "Deobfuscation of JavaScript Code and Identification of Security Weaknesses Through Large Language Models", Future Generation Computer Systems, Vol. 179, June 2026. [[DOI](https://doi.org/10.1016/j.future.2025.108318)], [[OA PAPER](https://www.sciencedirect.com/science/article/pii/S0167739X25006120)], [[REPO](https://github.com/giacomobenedetti/LLM-for-js-deobf)].

A. Rullo, E. Cambiaso, M. Guarascio, "Detecting the Invisible Without Knowledge: Unsupervised Packet-based Real-time Detection of Slow DoS Attacks", Applied Soft Computing, Vol. 202, Part A, October 2026. [[DOI](https://doi.org/10.1016/j.asoc.2026.115796)], [[OA PAPER](https://www.sciencedirect.com/science/article/pii/S1568494626012445)].


L. Caviglione, M. Guarascio, A. Liguori, F. Scala, B. Valente, "A Semi-Supervised Few-Shot Framework for Detecting Stealth Malicious Network Traﬃc", Machine Learning, Vo. 115, No. 12, October 2026. [[DOI](https://doi.org/10.1007/s10994-026-07190-z)], [[PAPER](https://link.springer.com/article/10.1007/s10994-026-07190-z)], [[OA PAPER](https://zenodo.org/records/24081846)] [[REPO](https://github.com/Franco7Scala/StealthAttackDetection)].

F. Pasqualatto, L. Caviglione, M. Guarascio, A. Liguori, G. Manco, E. Ritacco, A. Rullo, "MalARN: an Adversarial Reconstruction Network for Improving Detection of Evolving Malware”, 28th International Symposium on Methodologies for Intelligent Systems (ISMIS), Lyon, France, July 2026, pp. 93 - 103. [[DOI](https://doi.org/10.1007/978-3-032-32643-0_9)], [[PAPER](https://link.springer.com/chapter/10.1007/978-3-032-32643-0_9)], [[OA PAPER](https://zenodo.org/records/23213274)], [[REPO](https://github.com/0x13enny/MalConv)].

G. Benedetti, L. Caviglione, M. Choraś, M. Guarascio, A. Liguori, G. Manco, A. Rullo, “Days of Future Past: Towards Robust Detection of Malware Variants via LLM-based Embedding Generation”, Workshop on the use of Large Language Models for Cybersecurity (LLM4Sec), within the IEEE International Conference on Data Mining (ICDM), Washington DC, USA, November 2025, pp. 1230 - 1237. [[DOI](https://doi.org/10.1109/ICDMW69685.2025.00145)], [[PAPER](https://ieeexplore.ieee.org/abstract/document/11416119/)], [[OA PAPER](https://zenodo.org/records/23214081)], [[REPO](https://github.com/Angielica/LLM4MalGen)].

B. Valente, S. L. Sanna, L. Caviglione, M. Guarascio, "Data-Eﬃcient Detection of Stegomalware in Real and AI-Generated Fake News", 2nd International Workshop on Sustainable Artificial Intelligence for addressing Online Information Disorder (SAI4OID), within the European Conference on Machine Learning and Principles and Practice of Knowledge Discovery in Databases (ECML PKDD 2026), Naples, Italy, September 2026. [**TO APPEAR**], [[REPO](https://github.com/bernardo9830/StegoDetector
)].

S. L. Sanna, B. Valente, M. Choraś, L. Caviglione, M. Guarascio, "Stegomalware Detection in the Deepfake Era", Workshop on Emerging Problems in Disinformation Analysis (DisA), within the IEEE International Conference on Big Data, Phoenix, Arizona, USA, December 2026. [**TO APPEAR**]. 


## Copyrights and Contacts

The code and the research papers belong to their respective authors. Please, feel free to contact the members of CNR participating in PERUN:

- Luca Caviglione (luca.caviglione[AT]ge.imati.cnr.it)
- Massimo Guarascio (massimo.guarascio[AT]icar.cnr.it)
- Silvia Lucia Sanna (silvialuciasanna[AT]cnr.it)

## Funding

All the work grouped in this repository has been supported by Project [PERUN](https://perun.technology) — Protecting Sensitive Cyber Ecosystems from Upcoming Next Generation and AI-generated Malware Threats, funded by the European Union under the Horizon Europe Programme (Grant Agreement N. 101225653).

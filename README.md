<div align="center">

# Quantifying the Effect of Levodopa on Inertial Time Series of Parkinson’s Disease Patients

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Scikit-Learn](https://img.shields.io/badge/scikit--learn-Classical%20ML-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)

*Análise comparativa entre métodos clássicos e modernos de aprendizado de máquina para discriminação dos estados terapêuticos da levodopa e estimação contínua da severidade motora na Doença de Parkinson.*

</div>

---

Trabalho realizado para a disciplina de "Aprendizado de Máquina para Séries Temporais" do Programa de ["Pós-Graduação em Ciência da Computação e Matemática Computacional do ICMC/USP"](https://www.icmc.usp.br/pos-graduacao/ppgccmc), ministrada pelo "Prof. Dr. Diego Furtado Silva".

## 👥 Integrantes
- Manuele S. Christófalo
- Ricardo T. Fares

## 📋 Visão Geral

Este repositório contém o código-fonte, os pipelines de pré-processamento e os experimentos desenvolvidos como trabalho final da disciplina de **Aprendizado de Máquina para Séries Temporais**. O trabalho investiga a quantificação da resposta motora à levodopa a partir de sinais inerciais coletados no punho de pacientes, e a estimação e análise da severidade dos sintomas motores (_e.g._, tremores, bradicinesia e discinesia) por meio de regressão extrinseca.

## 🎯 Perguntas de Pesquisa

* **RQ1 (Discriminação de Estados Terapêuticos):** É possível discriminar os estados **ON** e **OFF** da L-Dopa a partir de sinais inerciais de punho em pacientes não vistos durante o treinamento? Como métodos clássicos baseados em extração de características se comparam a modelos modernos sob o mesmo protocolo de avaliação?
* **RQ2 (Severidade Contínua dos Sintomas):** Os sinais inerciais permitem estimar de forma contínua a severidade dos sintomas motores (*tremor*, *bradicinesia* e *discinesia*) por meio de regressão extrínseca, controlando o efeito da atividade e do tempo pós-dose?

## 🚀 Como Executar

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/ManuChristofalo/Levodopa-Motor-Response-v1.git
   cd Levodopa-Motor-Response-v1
   ```

2. **Crie um ambiente virtual:**
   ```bash
   python -m venv venv
   source venv/bin/activate
   ```

3. **Execute os experimentos:**
   Consulte o *notebook* na pasta `scripts/`.

---

<div align="center">
Desenvolvido como trabalho final da disciplina de <b>Aprendizado de Máquina para Séries Temporais</b>.
</div>

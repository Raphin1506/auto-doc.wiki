# 🗺️ Roadmap e Arquitetura: Auto-doc V3 (Web SaaS)

A versão 3.0 do Auto-doc marca a transição do projeto de um aplicativo Desktop (Standalone) para uma arquitetura moderna baseada na Web (SaaS - Software as a Service), separando completamente as responsabilidades de Interface (Frontend) e Processamento (Backend).



## 🎯 Os 4 Pilares da Versão 3.0

### 1. Interface Web Desacoplada (Vue.js + FastAPI)
A interface gráfica em CustomTkinter será descontinuada em favor de uma aplicação Web responsiva e rápida construída com Vue.js.

* **Frontend:** Responsável apenas por renderizar a tela e capturar os dados do usuário.
* **Backend:** Uma API construída em FastAPI (Python) que servirá como o motor invisível, processando requisições, rodando a Inteligência Artificial e manipulando os arquivos Word.

### 2. Formulários Dinâmicos (Data-Driven UI)
O sistema não terá mais "campos fixos" (como Nome, CPF, RG) embutidos no código.

* **Como vai funcionar:** O Python lerá o modelo `.docx` selecionado e extrairá todas as variáveis dinâmicas (ex: `{{ placa_carro }}`, `{{ setor }}`). O Frontend (Vue.js) receberá essa lista via API e "desenhará" as caixas de texto na tela em tempo real, adaptando-se a qualquer documento novo que a empresa criar.

### 3. I.A. Multi-Domínio (Especialização)
Para evitar "alucinações" e conflitos de contexto (ex: a palavra "Exame" significa coisas diferentes para o RH e para a TI), o motor do `spaCy` será modularizado.

* **Como vai funcionar:** O sistema abrigará múltiplos modelos treinados separadamente (`modelo_ti`, `modelo_rh`, `modelo_juridico`). O usuário selecionará seu departamento na tela, e a API carregará o cérebro (I.A.) especialista adequado para analisar o chamado, sem sobrecarregar um único modelo com vocabulários misturados.

### 4. Active Learning (Loop de Feedback da I.A.)
A I.A. passará a aprender com os erros reais dos usuários.

* **Como vai funcionar:** Se a extração automática errar algum dado e o usuário corrigir o campo manualmente na tela antes de gerar o Word, o Frontend enviará um aviso silencioso para a API. Esses dados corrigidos serão salvos em um banco de dados temporário para retreinamento contínuo (Fine-Tuning), tornando os modelos cada vez mais precisos com o uso.

## 🛠️ Stack Tecnológica Planejada (V3)

* **Frontend:** HTML5, CSS3, JavaScript (Framework: **Vue.js**)
* **Backend / API:** Python 3 + **FastAPI** + Uvicorn
* **Processamento de Word:** `docxtpl`
* **Inteligência Artificial:** `spaCy` (NER Customizado) + RegEx
* **Integração:** RESTful API (JSON)
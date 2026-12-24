# InsightLens

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-4285F4?style=flat&logo=google&logoColor=white)

Aplicação web interativa para **Análise Exploratória de Dados (EDA) automatizada**, combinando processamento local em **Pandas** com **agentes sequenciais de IA Generativa** via API do Google Gemini (`google-genai`).

O objetivo do projeto é acelerar a etapa inicial de exploração de arquivos CSV (como datasets do Kaggle) e traduzir achados técnicos em recomendações claras de negócio, tudo em uma interface simples feita em **Streamlit**.

---

## Funcionalidades

- **Upload de arquivos CSV** diretamente pela interface, com processamento local via Pandas (sem necessidade de backend tradicional).
- **Configuração segura da API:** campo na barra lateral para inserir a `GEMINI_API_KEY` em tempo de execução, evitando expor credenciais no código.
- **Visualização automática de gráficos** para apoiar a leitura inicial dos dados.
- **Pipeline com dois agentes sequenciais:**
  1. **Data Analyst:** realiza o diagnóstico técnico da base (estrutura, variáveis, padrões e pontos de atenção).
  2. **Business Advisor:** interpreta os achados técnicos e gera insights estratégicos voltados à tomada de decisão.
- **Abas dedicadas por relatório**, separando a visão técnica da visão de negócio para facilitar a leitura.

---

## Arquitetura e Fluxo

```text
Upload do CSV (barra lateral)
        │
        ▼
Processamento local com Pandas + Gráficos automáticos
        │
        ▼
Agente 1: Data Analyst (Google Gemini / google-genai)
        │  └─ Diagnóstico técnico dos dados
        ▼
Agente 2: Business Advisor (Google Gemini / google-genai)
        │  └─ Tradução dos achados em insights estratégicos
        ▼
Exibição organizada em abas no Streamlit
```

A separação em dois agentes sequenciais ajuda a evitar respostas genéricas: primeiro o modelo estrutura o raciocínio sobre os números, depois assume uma perspectiva orientada a negócio em cima desse diagnóstico.

---

## Tecnologias Utilizadas

- **Python** — linguagem principal do projeto
- **Streamlit** — interface web interativa e exibição dos relatórios em abas
- **Pandas** — leitura, manipulação e análise exploratória local dos arquivos CSV
- **Google Gemini API (`google-genai`)** — orquestração dos agentes sequenciais de IA Generativa

---

## Estrutura do Repositório

```text
insight-lens/
├── app.py              # Aplicação principal em Streamlit e fluxo dos agentes
├── requirements.txt    # Dependências do projeto
└── README.md           # Documentação
```

---

## Como Executar Localmente

### Pré-requisitos
- Python instalado na máquina
- Uma chave de API do Google Gemini (`GEMINI_API_KEY`), obtida gratuitamente no **Google AI Studio**

### Passo a passo

1. **Clone o repositório:**
   ```bash
   git clone [https://github.com/raphaelaandrade/insight-lens.git](https://github.com/raphaelaandrade/insight-lens.git)
   cd insight-lens
   ```

2. **Crie e ative um ambiente virtual:**
   - **Windows (PowerShell):**
     ```powershell
     python -m venv .venv
     .venv\Scripts\Activate.ps1
     ```
   - **Linux / macOS:**
     ```bash
     python3 -m venv .venv
     source .venv/bin/activate
     ```

3. **Instale as dependências:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Execute a aplicação:**
   ```bash
   streamlit run app.py
   ```

5. **Use a ferramenta:**
   No navegador que abrir automaticamente, insira sua `GEMINI_API_KEY` na barra lateral e faça o upload de um arquivo `.csv`.

---

## Deploy

O projeto pode ser publicado diretamente no **Streamlit Community Cloud**:
1. Conecte este repositório do GitHub à plataforma e aponte o arquivo principal como `app.py`.
2. Nas configurações da aplicação (**Settings → Secrets**), cadastre a chave `GEMINI_API_KEY` para manter a autenticação protegida fora do código-fonte.

---

## Aprendizados do Projeto

- Orquestração sequencial de prompts especializados via SDK `google-genai`, separando análise técnica de recomendação estratégica.
- Construção de aplicações de dados interativas com Streamlit sem depender de arquitetura complexa de backend.
- Cuidados básicos de segurança ao lidar com chaves de API em projetos públicos de portfólio.

---

## Próximos Passos

- [ ] Adicionar capturas de tela ou GIF demonstrando o fluxo completo com um dataset de exemplo.
- [ ] Publicar versão online no Streamlit Community Cloud com link de demonstração.
- [ ] Integrar automação opcional via **n8n** (webhooks) para envio automático de relatórios por e-mail.

---

## Autora

**Raphaela Andrade**  
Estudante de Bacharelado em Ciência de Dados (Univesp) | Técnica em Administração (Senac)

- GitHub: [@raphaelaandrade](https://github.com/raphaelaandrade)
- E-mail: raphaelaandrade2026@gmail.com

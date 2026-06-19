# Previsão de Inadimplência em Cartões de Crédito — Machine Learning & IA

Projeto desenvolvido como parte da **Capacitação em Ciência de Dados** da Asimov Jr, empresa júnior dedicada a formar estudantes em ciência de dados através de projetos práticos e mentoria semanal. Este trabalho corresponde à Semana 6 da capacitação, com foco em Machine Learning, Deep Learning e Inteligência Artificial aplicada.

O projeto tem como objetivo prever a inadimplência de clientes de cartão de crédito no mês seguinte, comparando diferentes abordagens de modelagem: algoritmos clássicos de Machine Learning, uma rede neural artificial (MLP) e um agente inteligente baseado em LLM capaz de responder perguntas sobre os resultados obtidos.

## Equipe

- Mazzer
- Rodrigo
- João Inacio

## Base de Dados

O projeto utiliza o **UCI Credit Card Default Dataset**, contendo informações de 30.000 clientes de cartão de crédito em Taiwan, com 24 variáveis preditoras e uma variável alvo binária.

| Categoria | Variáveis | Descrição |
|---|---|---|
| Identificação | `ID` | Identificador do cliente (removido na modelagem) |
| Perfil | `LIMIT_BAL`, `SEX`, `EDUCATION`, `MARRIAGE`, `AGE` | Limite de crédito, sexo, escolaridade, estado civil e idade |
| Histórico de pagamento | `PAY_0` a `PAY_6` | Status de pagamento dos últimos 6 meses |
| Faturas | `BILL_AMT1` a `BILL_AMT6` | Valor das faturas dos últimos 6 meses |
| Pagamentos | `PAY_AMT1` a `PAY_AMT6` | Valores efetivamente pagos nos últimos 6 meses |
| Alvo | `default.payment.next.month` | 1 = inadimplente no mês seguinte, 0 = não inadimplente |

## Estrutura do Notebook

O notebook (`coding.ipynb`) está organizado em quatro seções principais.

### 1. Preparação dos Dados

Carregamento e limpeza da base, verificação de duplicatas e valores nulos, análise exploratória com gráficos adaptativos (pizza, barras ou histograma, dependendo da variável) e separação dos dados em treino e teste com normalização via `StandardScaler`.

### 2. Machine Learning Clássico

Treinamento e comparação de dois algoritmos: Árvore de Decisão e Random Forest. Inclui matrizes de confusão, métricas de acurácia e F1-score, e análise de importância das variáveis (feature importance).

### 3. Deep Learning — Rede Neural MLP

Implementação de uma rede neural Multilayer Perceptron (MLP) utilizando `scikit-learn`, com duas arquiteturas testadas variando a função de ativação (ReLU e Tanh). Inclui curvas de aprendizado por época e avaliação comparativa no conjunto de teste.

### 4. Agente Inteligente com LLM

Agente conversacional construído com a API do **Google Gemini**, capaz de responder perguntas em linguagem natural sobre o dataset e os resultados obtidos pelos modelos treinados. O agente recebe como contexto as métricas reais geradas durante a execução do notebook, garantindo respostas atualizadas e fundamentadas nos dados do próprio projeto.

## Instalação

### Pré-requisitos

- Python 3.10 ou superior (recomenda-se evitar versões muito recentes como 3.14 para bibliotecas de Deep Learning, embora este projeto utilize apenas `scikit-learn`, compatível com versões atuais)
- Conta Google para geração da chave de API do Gemini (gratuita, sem necessidade de cartão de crédito)

### Passo 1 — Clonar o repositório

```bash
git clone https://github.com/joao-ncr/data_neurais.git
cd data_neurais/neurais
```

### Passo 2 — Instalar as dependências

```bash
pip install pandas numpy matplotlib seaborn scikit-learn google-genai python-dotenv
```

### Passo 3 — Posicionar a base de dados

Certifique-se de que o arquivo `UCI_Credit_Card.csv` está na mesma pasta do notebook `coding.ipynb`.

### Passo 4 — Configurar a chave de API do Gemini

1. Acesse [aistudio.google.com/apikey](https://aistudio.google.com/apikey)
2. Faça login com uma conta Google
3. Clique em **Create API key** e copie a chave gerada
4. Crie um arquivo chamado `.env` na mesma pasta do notebook, com o seguinte conteúdo:

```
GEMINI_API_KEY=sua_chave_aqui
```

> **Importante:** o arquivo `.env` nunca deve ser enviado ao repositório. Ele já está listado no `.gitignore` do projeto por motivos de segurança — chaves de API expostas publicamente podem ser utilizadas por terceiros e gerar cobranças ou bloqueios na conta.

### Passo 5 — Executar o notebook

Abra o Jupyter Notebook ou JupyterLab a partir da pasta do projeto e execute as células em ordem, de cima para baixo.

```bash
jupyter notebook coding.ipynb
```

## Interagindo com o Agente LLM

A Seção 4 do notebook contém duas formas de interação com o agente:

**Perguntas pré-definidas** — uma lista de perguntas de exemplo é enviada automaticamente ao agente, demonstrando seu funcionamento com perguntas como desempenho dos modelos, variáveis mais relevantes e balanceamento da base.

**Modo interativo** — edite a variável `pergunta_livre` na célula correspondente com qualquer pergunta sobre o projeto e execute a célula novamente. O agente mantém memória das perguntas anteriores dentro da mesma sessão, permitindo perguntas de continuação.

Exemplos de perguntas que podem ser feitas ao agente:

- Qual foi o modelo com melhor desempenho e por quê?
- Quais variáveis mais influenciam a inadimplência?
- O dataset é balanceado? Isso afeta os modelos?
- Como poderia melhorar o desempenho dos modelos?

O agente utiliza o modelo `gemini-2.5-flash`, disponível gratuitamente através do tier free do Google AI Studio, sem custos para o uso demonstrado neste projeto.

## Resultados

Os resultados comparativos de todos os modelos treinados (Árvore de Decisão, Random Forest, MLP com ReLU e MLP com Tanh) são consolidados na tabela `results_all`, gerada ao final da Seção 3 e utilizada como base de conhecimento do agente inteligente na Seção 4.

## Aviso de Segurança

Este projeto utiliza variáveis de ambiente para proteger credenciais sensíveis. Nunca compartilhe sua chave de API em repositórios públicos, mensagens ou capturas de tela. Caso uma chave seja exposta acidentalmente, revogue-a imediatamente em [aistudio.google.com/apikey](https://aistudio.google.com/apikey) e gere uma nova.

---

**Asimov Jr — Capacitação em Ciência de Dados, Semana 6: Machine Learning & IA**

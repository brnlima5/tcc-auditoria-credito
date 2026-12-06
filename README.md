Auditoria de Viés em Algoritmos de Crédito: Uma Análise de Variáveis Proxy

Trabalho de Conclusão de Curso — Sistemas de Informação
Orientador: Prof. Eduardo Augusto Ferreira da Silva

Pergunta de pesquisa: Como a utilização de variáveis geográficas e socioeconômicas atua como proxy racial em modelos preditivos de análise de crédito?

Abordagem: auditoria de caixa-preta de um modelo de risco de crédito. A variável raça **não entra no modelo**; é usada apenas na etapa de auditoria.

Estrutura:


tcc-auditoria-credito
 analise       -> análises
 dados
      brutos   -> MORADOR.txt e CONDICOES_VIDA.txt da POF (NÃO versionados)
      tratados -> bases geradas (NÃO versionadas)
 imagens/         # gráficos exportados para a monografia
 requirements.txt
 requirements-lock.txt
 README.md


Dados

Microdados da Pesquisa de Orçamentos Familiares (POF) 2017-2018, do IBGE, disponíveis publicamente na página da POF no site do IBGE (seção de microdados). Os arquivos não estão no repositório. Para reproduzir:

1. Baixe os microdados da POF 2017-2018 no site do IBGE.
2. Copie `MORADOR.txt` e `CONDICOES_VIDA.txt` para `dados/brutos/`.

Como reproduzir (Windows)

Requisitos: Python 3.12 (ambiente testado com 3.12.10) e VS Code com as extensões Python e Jupyter.

powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python -m pip install --upgrade pip
.\.venv\Scripts\python -m pip install -r requirements.txt
```

Para instalar exatamente as versões usadas no trabalho, troque `requirements.txt` por `requirements-lock.txt` no último comando.

Abra a pasta no VS Code, escolha o kernel `.venv` e execute as análises de `analise/`.

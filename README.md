# Python com dados de segurança pública

Material introdutório de Python para quem nunca programou, com dados reais e abertos de segurança pública do estado do Rio de Janeiro, publicados pelo Instituto de Segurança Pública (ISP-RJ).

Os simuladores abrem direto no navegador, sem instalar nada; os notebooks abrem no Google Colab. Em cada problema, você monta o algoritmo em português, escolhe a linha de cada passo (em Python ou em português estruturado), executa linha a linha e confere a resposta.

## Conteúdo

| Material | O que faz | Abrir |
|---|---|---|
| S0 – Painel da CISP | Escolha uma área de delegacia e um indicador e veja os gráficos de 2025, a comparação com as outras áreas da mesma AISP e a taxa por 100 mil habitantes | [Abrir](https://carloscarlim.github.io/intro-python/simuladores/s0_painel_cisp.html) |
| S0c – Conceitos de Python | 17 conceitos (variáveis, tipos, operadores, texto e conversão), cada um com um problema curto | [Abrir](https://carloscarlim.github.io/intro-python/simuladores/s0c_conceitos_python.html) |
| S0b – Monte a lógica | Seis problemas com dados reais que juntam os conceitos do S0c | [Abrir](https://carloscarlim.github.io/intro-python/simuladores/s0b_monte_a_logica.html) |
| B2 – Lógica de programação: variáveis, operadores e decisão | Nove exercícios simples em português estruturado, com as regras do Python e as palavras em português: variáveis e tipos, operadores e decisão (se, senão se, senão) | [Abrir](https://carloscarlim.github.io/intro-python/simuladores/b2_algoritmos.html) |
| B3a – Repetição e listas | Treze exercícios em português estruturado: repetição (enquanto, para), contador e acumulador, listas e lista de listas | [Abrir](https://carloscarlim.github.io/intro-python/simuladores/b3_repeticao.html) |
| B4a – Tuplas e dicionários | Sete exercícios em português estruturado: tuplas, listas de tuplas e dicionários (ler, alterar, incluir, contar e somar por categoria) | [Abrir](https://carloscarlim.github.io/intro-python/simuladores/b4_tuplas_dicionarios.html) |
| NB04 – Do português estruturado ao Python | Notebook para o Colab: o primeiro contato com o Colab, a troca de palavras do português estruturado para o Python e seis exercícios com teste | [Abrir no Colab](https://colab.research.google.com/github/carloscarlim/intro-python/blob/main/notebooks/NB04_do_portugues_ao_python.ipynb) · [Gabarito](https://colab.research.google.com/github/carloscarlim/intro-python/blob/main/gabaritos/NB04_do_portugues_ao_python_GABARITO.ipynb) |
| NB05 – Funções | Notebook para o Colab: def, parâmetros, return, print e return, assert e erros comuns, com seis exercícios com teste, sem dados | [Abrir no Colab](https://colab.research.google.com/github/carloscarlim/intro-python/blob/main/notebooks/NB05_funcoes.ipynb) · [Gabarito](https://colab.research.google.com/github/carloscarlim/intro-python/blob/main/gabaritos/NB05_funcoes_GABARITO.ipynb) |
| NB05B – Programação com IA | Notebook para o Colab: dez exercícios em que o código é pedido a um assistente de IA e conferido; cinco sem dados e cinco com a série mensal por CISP do ISP-RJ | [Abrir no Colab](https://colab.research.google.com/github/carloscarlim/intro-python/blob/main/notebooks/NB05B_programacao_com_ia.ipynb) · [Gabarito](https://colab.research.google.com/github/carloscarlim/intro-python/blob/main/gabaritos/NB05B_programacao_com_ia_GABARITO.ipynb) |
| NB06 – Bibliotecas de dados | Notebook para o Colab: pandas (tabelas, filtro, soma por grupo), NumPy (contas com todos os valores) e matplotlib (gráficos de barras e de linhas), com onze exercícios com conferência e a série mensal por CISP do ISP-RJ | [Abrir no Colab](https://colab.research.google.com/github/carloscarlim/intro-python/blob/main/notebooks/NB06_bibliotecas.ipynb) · [Gabarito](https://colab.research.google.com/github/carloscarlim/intro-python/blob/main/gabaritos/NB06_bibliotecas_GABARITO.ipynb) |

Novos materiais entram aos poucos.

## Dados
Fontes, datas de extração e condições de uso em [`dados/README.md`](dados/README.md). Nenhuma base tem dado pessoal ou identificável: as séries são agregadas por área e mês, e o recorte de microdados não tem número de registro de ocorrência, identificação de pessoas nem informações sobre vítimas.

## Licença
Código e textos: licença MIT, Copyright (c) 2026 Carlos Carlim. Ver [`LICENSE`](LICENSE). Os dados têm condições de uso próprias, indicadas em [`dados/README.md`](dados/README.md).

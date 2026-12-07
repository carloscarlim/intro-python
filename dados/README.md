# Dados

Todas as bases são reais e públicas, do Instituto de Segurança Pública do Estado do Rio de Janeiro (ISP-RJ). Nenhuma tem dado pessoal ou identificável.

Citação: "Fonte: Instituto de Segurança Pública do Estado do Rio de Janeiro (ISP-RJ), extração em 03/12/2026."

## `isp_microdados_recorte.zip`

Recorte do **ISP Microdados** (`https://ispconecta.rj.gov.br/microdados/`), extraído pelo autor em 03/12/2026.

| Item | Valor |
|---|---|
| Filtros da extração | Títulos de roubo e de furto; município do Rio de Janeiro; tipo de contagem "casos e vítimas" (as colunas sobre vítimas foram retiradas, ver abaixo) |
| Período | Comunicações de 01/01/2025 a 31/12/2025 |
| Tamanho | 183.890 linhas × 19 colunas; CSV dentro do .zip |
| Leitura | `pd.read_csv("isp_microdados_recorte.zip", sep=";", encoding="latin1")` (o pandas lê o .zip direto) |
| O que foi retirado | Todas as colunas com informações sobre vítimas e a localização em células de 200 m × 200 m. Nenhum valor foi alterado: os defeitos da base original foram mantidos de propósito, para o trabalho de limpeza |
| O que a base original não traz | Número do registro de ocorrência e identificação nominal ou documental de autores e vítimas |

**Condições de uso.** O acesso ao ISP Microdados é feito por formulário e aceite de um Termo de Responsabilidade do ISP. Quem usar este recorte deve citar a fonte e respeitar o uso adequado das informações. A plataforma não indica uma licença aberta para os microdados.

O ISP pode revisar os dados depois da data de extração: os números deste recorte são os de 03/12/2026.

## `BaseDPEvolucaoMensalCisp.csv`

Série histórica mensal por área de delegacia (CISP), de 01/2003 a 10/2026, baixada sem alteração de `https://www.ispdados.rj.gov.br/Arquivos/BaseDPEvolucaoMensalCisp.csv` em 03/12/2026. Leitura: `pd.read_csv(arquivo, sep=";", encoding="latin1")`. O mês e o ano são os da comunicação da ocorrência; a CISP é a circunscrição onde o fato ocorreu. Dicionário de variáveis em `https://www.ispdados.rj.gov.br/Notas.html`.

## `PopulacaoEvolucaoAnualCisp.csv`

População anual por CISP, de 2000 a 2022 (colunas `circ`, `ano`, `pop`), baixada sem alteração da página "População" do ISP (`https://www.ispdados.rj.gov.br/Populacao.html`) em 03/12/2026. A coluna `pop` vem com números inteiros até 2019 e com vírgula decimal de 2020 a 2022; por isso, o pandas a lê como texto.

**Licenças:** a série mensal por CISP está no conjunto "isp-estatisticas-de-seguranca-publica" do portal `dadosabertos.rj.gov.br`, com a licença Open Data Commons Public Domain Dedication and License (PDDL). O arquivo de população é publicado no site do ISP sem indicação de licença específica; ao usá-lo, cite a fonte.

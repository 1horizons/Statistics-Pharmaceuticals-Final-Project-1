# Projeto 1 — Testes de Hipóteses em Saúde: Segurança de Fármacos

## Sobre o projeto

Este projeto tem como objetivo aplicar técnicas de estatística inferencial para investigar a segurança de um medicamento por meio da análise de dados de um estudo clínico.

A análise compara dois grupos de participantes:
- **Drug:** participantes que receberam o medicamento.
- **Placebo:** participantes que receberam placebo.

O foco é investigar possíveis diferenças na ocorrência de efeitos adversos e nas características dos participantes entre os grupos.

## Base de dados

O projeto utiliza o arquivo `drug_safety.csv`, derivado da base `safety.rda`, disponibilizada pelo Departamento de Bioestatística da Vanderbilt University.

O conjunto de dados contém informações demográficas, clínicas e laboratoriais dos participantes, incluindo:

| Variável | Descrição |
|---|---|
| `age` | Idade dos participantes |
| `sex` | Sexo dos participantes |
| `trx` | Grupo de tratamento (Drug ou Placebo) |
| `week` | Semana de acompanhamento |
| `wbc` | Contagem de glóbulos brancos |
| `rbc` | Contagem de glóbulos vermelhos |
| `adverse_effects` | Indicação de ocorrência de efeitos adversos |
| `num_effects` | Quantidade de efeitos adversos |

## Objetivos e análises estatísticas

Foram realizadas três análises principais, utilizando testes de hipóteses com nível de significância de 5% (α = 0,05).

### 1. Comparação da proporção de efeitos adversos

**Teste utilizado:** Z para duas proporções.

Objetivo: verificar se a proporção de participantes que apresentaram efeitos adversos difere entre os grupos Drug e Placebo.

**Resultados:**
- Proporção no grupo Drug: aproximadamente 9,55%.
- Proporção no grupo Placebo: aproximadamente 9,52%.
- p-value: 0,9639.

**Conclusão:** não foram encontradas evidências estatísticas suficientes para afirmar que existe diferença entre as proporções de efeitos adversos dos dois grupos.

### 2. Associação entre efeitos adversos e grupos de tratamento

**Teste utilizado:** Qui-quadrado de independência.

Objetivo: verificar se a quantidade de efeitos adversos está associada ao grupo de tratamento.

Para atender às condições de aplicação do teste, as categorias de 2 e 3 efeitos adversos foram agrupadas em uma única categoria: 2 ou mais efeitos adversos.

**Resultados:**
- Estatística qui-quadrado: 1,4514.
- Graus de liberdade: 2.
- p-value: 0,4840.

**Conclusão:** não foram encontradas evidências estatísticas suficientes para afirmar que existe associação entre a quantidade de efeitos adversos e o grupo de tratamento.

### 3. Comparação das idades entre os grupos

**Teste utilizado:** Teste t de Welch.

Objetivo: verificar se existe diferença significativa entre as idades médias dos participantes dos grupos Drug e Placebo.

**Resultados:**
- Média de idade no grupo Drug: 64,19 anos.
- Média de idade no grupo Placebo: 63,97 anos.
- Estatística t: 1,4747.
- p-value: 0,1403.

**Conclusão:** não foram encontradas evidências estatísticas suficientes para afirmar que existe diferença significativa entre as idades médias dos participantes dos dois grupos.

## Tecnologias e bibliotecas

O projeto foi desenvolvido em Python, utilizando Jupyter Notebook para implementação e documentação das análises.

Bibliotecas utilizadas:

- **Pandas:** manipulação e análise dos dados.
- **SciPy:** aplicação dos testes estatísticos.
- **NumPy** Operações numéricas com arrays.
- **Statsmodels:** teste Z para comparação de proporções.

## Considerações finais

Com base nos testes estatísticos realizados, não foram encontradas evidências suficientes para identificar diferenças significativas entre os grupos Drug e Placebo quanto a proporção de participantes com efeitos adversos, à quantidade de efeitos adversos ou a idade média dos participantes.



---
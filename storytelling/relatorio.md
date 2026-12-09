# Storytelling com dados — Grupo XX  *(rascunho do checkpoint 2)*

## 1. Identificação
- Membros: Karen Juliana Báez González (22551695), Lucas Eduardo Siqueira dos Santos (22251137), Luna Veiga Horta Braga (22551154), Samuel Davi Silva de Lima Chagas (22352935)
- Tema da base: relação entre o orçamento de produção de filmes e sua recepção (bilheteria, nota do público e da crítica). Base `cinema_orcamento_recepcao` (TMDB + OMDb + Letterboxd).
- Houve ampliação da base? Não.
- Link do vídeo (não listado): *a definir*

## 2. Pergunta, persona e Big Idea
- Pergunta norteadora: com o que se sabe antes da estreia (orçamento, duração, gênero, idioma e data), dá para prever quanto um filme fatura e se ele vai ser bem avaliado? O orçamento ajuda mais em qual das duas?
- Persona: Carla, 38 anos, dona de uma pequena produtora audiovisual em Manaus, decidindo quanto investir no primeiro longa. Entende de cinema e orçamento, não de programação.
- Big Idea (uma frase): dinheiro compra bilheteria, não aplauso. Entre os grandes sucessos, o orçamento é a principal pista para o faturamento e quase nenhuma para a nota.
- ABT:
    - E os estúdios apostam orçamentos cada vez maiores, esperando bilheteria e aplauso,
    - MAS entre os ~1.000 filmes de maior faturamento, os mais baratos são os mais bem avaliados (68% contra 45–54%),
    - PORTANTO faturamento e aclamação são dois problemas diferentes, e o orçamento só resolve o primeiro.

## 3. Storyboard
| # | Tempo | Ato | O que é dito (resumo) | Gráfico | Origem |
|---|---|---|---|---|---|
| 1 | 0:00–0:30 | Gancho | Avatar: O Caminho da Água × Toy Story: custo e nota | — (slide 1) | data/processed/base_modelagem.csv |
| 2 | 0:30–0:50 | Contexto | A Carla e a pergunta | — (slide 2) | — |
| 3 | 0:50–1:20 | Contexto | O recorte: ~1.000 sucessos, 72% abaixo de US$ 500 mi | figures/h1_distribuicao_faturamento.png (slide 5) | 02_modelagem.ipynb, seção 11 |
| 4 | 1:20–2:00 | Contexto | Os mais caros faturam 2,4× mais | figures/v1_orcamento_faturamento.png (slide 6) | 02_modelagem.ipynb, seção 11 |
| 5 | 2:00–2:45 | Tensão | 68% dos baratos são bem avaliados, contra 54% dos mais caros | figures/v2_orcamento_aclamacao.png (slide 7) | 02_modelagem.ipynb, seção 11 |
| 6 | 2:45–3:05 | Resolução | Dois modelos com dados de antes da estreia | — (slide 8) | 02_modelagem.ipynb, seções 1 e 6 |
| 7 | 3:05–3:35 | Resolução | O orçamento pesa 67% no faturamento e 6% na nota | figures/v3_peso_orcamento.png (slide 9) | 02_modelagem.ipynb, seção 11 |
| 8 | 3:35–4:10 | Resolução | Erro de 37% (US$ 94 mi contra 131 mi); acerta 7 em 10 | figures/v4_previsto_real.png ou figures/h2_erro_faturamento.png (slide 10) | 02_modelagem.ipynb, seção 11 |
| 9 | 4:10–4:25 | Resolução | Big Idea e ABT | — (slide 3) | 01_eda.ipynb, seção 1 |
| 10 | 4:25–4:55 | Desfecho | Recomendação e duas limitações | — (slide 11) | 02_modelagem.ipynb, seção 10 |
| 11 | 4:55–5:05 | Encerramento | Créditos do grupo | — (slide 12) | — |

## 4. Resultado e limitações
- Modelo que foi para o vídeo e por quê: os dois Random Forests (faturamento e aclamação). São os melhores nas duas perguntas e, lado a lado, mostram que o orçamento pesa num caso e não no outro.
- Resultado em linguagem leiga: o modelo de faturamento erra em média uns 37% (US$ 94 mi no erro mediano, contra US$ 131 mi sem modelo; R² 0,33). O de aclamação acerta 69% dos filmes (AUC 0,73), contra 54% do chute.
- Limitações: a base só tem filmes que faturaram mais de US$ 200 mi (viés de sobrevivência); importância é associação, não causa; valores do TMDB sem correção pela inflação e com erros pontuais.

## 5. Contribuições individuais
| Membro | O que fez |
|---|---|
| Karen | *a preencher* |
| Lucas | *a preencher* |
| Luna | *a preencher* |
| Samuel | *a preencher* |

Narração do vídeo: *a definir*

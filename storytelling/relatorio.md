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

## 3. Storyboard (rascunho)
| # | Tempo | Ato | O que é dito (resumo) | Gráfico | Origem |
|---|---|---|---|---|---|
| 1 | 0:00–0:30 | Gancho | "Avatar custou US$ 460 milhões e faturou US$ 2,3 bilhões. Toy Story custou US$ 30 milhões e é mais bem avaliado. Carla, quanto vale gastar?" | — (título + pôsteres) | — |
| 2 | 0:30–1:15 | Contexto | Quem são os 1.000 filmes da base e o recorte (só sucessos acima de US$ 200 mi) | Histograma de faturamento em log | 01_eda.ipynb, seção 5.1 |
| 3 | 1:15–2:00 | Contexto | Quanto mais caro, mais o filme fatura: 2,4× entre a faixa mais cara e a mais barata | `figures/v1_orcamento_faturamento.png` | 02_modelagem.ipynb, seção 9 |
| 4 | 2:00–2:45 | Tensão | Mas gastar mais não compra aplauso: 68% dos filmes baratos são bem avaliados | `figures/v2_orcamento_aclamacao.png` | 02_modelagem.ipynb, seção 9 |
| 5 | 2:45–3:30 | Resolução | Dois modelos com as mesmas informações: o orçamento pesa 67% para prever faturamento e 6% para prever a nota | `figures/v3_peso_orcamento.png` | 02_modelagem.ipynb, seção 9 |
| 6 | 3:30–4:15 | Resolução | Quanto confiar: erra ~37% no faturamento; acerta 7 em 10 na aclamação (chute acerta 5) | `figures/v4_previsto_real.png` | 02_modelagem.ipynb, seção 9 |
| 7 | 4:15–5:00 | Desfecho | Recomendação: o orçamento define o teto de bilheteria; a nota depende de duração e gênero (animação e drama). Limitações: só sucessos, associação ≠ causa | — (texto) | 02_modelagem.ipynb, seção 7 |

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

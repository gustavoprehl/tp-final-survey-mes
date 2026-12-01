# Roteiro da defesa (26/11/2026)

Dashboard: **https://tp-final-survey-mes.streamlit.app/** (privado: entrar com a conta convidada). Plano B: rodar local com `.venv\Scripts\streamlit run dashboard/app.py`. Plano C: capturas de cada página.

## Resultados em uma frase cada

| | Resultado (n = 47 válidas, margem ± 14,3 p.p.) — exportação de 30/11/2026 |
|---|---|
| Amostra | 52 respostas brutas, 47 válidas: 3 falharam na pergunta de atenção e 2 estavam fora da população. Abaixo do mínimo de 50 (desvio declarado). 5 respostas válidas com área "Outra" ainda aguardam a decisão dos dois codificadores |
| QP1 | Qualidade dos dados é a mais citada (51,1%), mas **empata** dentro da margem com tempo de entrega (48,9%), uso (44,7%), retrabalho (38,3%) e impacto no negócio (38,3%). As menos citadas são atualização no prazo (27,7%) e tempo/custo economizado (29,8%). Só 1 pessoa (2,1%) não acompanha nenhuma métrica |
| QP2 | Sem evidência de diferença de utilidade percebida entre as áreas (Kruskal-Wallis, p ajustado = 0,36, ε² = 0,14). Medianas de UT em torno de 4 em todas as áreas |
| QP3 | Sem evidência de menos retrabalho em quem mede a qualidade (Mann-Whitney unilateral, p ajustado = 0,36, r = −0,18). Mesma mediana de retrabalho nos dois grupos; 30 "mede" × 10 "não mede" (7 "Não sei" fora do teste) |
| QP4 | **Associação positiva** entre maturidade de medição e experiência (Spearman ρ = 0,37, p ajustado = 0,029, efeito moderado). Correlação, não causalidade |
| Confiabilidade | UT: α = 0,67; MM: α = 0,68. Ambos ≥ 0,60, então os escores usam os 4 itens (família principal de 3 testes) |

## Demo de 10 minutos

| Tempo | Página | Quem | O que mostrar |
|---|---|---|---|
| 0–1 | — | Gustavo | Tema, objetivo GQM e as 4 QPs |
| 1–3 | Perfil da amostra | Gustavo | Recebidas × válidas × descartes por motivo; respostas por dia; perfil |
| 3–4 | Itens Likert | Gustavo | Barras divergentes; aplicar um filtro ao vivo |
| 4–7 | Questões de pesquisa | Diogo | Tabela da família principal (Holm); uma aba por QP com teste, p, efeito e margem |
| 7–8 | Confiabilidade | Diogo | Alfa, regra da seção 5 e por que, com n = 47, UT e MM mantêm os 4 itens |
| 8–10 | Metodologia e desvios | Arthur | Pré-registro (tag antes da 1ª resposta), desvios, limitações, evidências da coleta |

## Prováveis mudanças de cenário

| Se o professor propuser… | O que mudaria |
|---|---|
| Aplicar só em uma empresa, com carta de anuência | População finita e conhecida: mínimo de 30, margem com correção para população finita, possibilidade de sorteio a partir da lista de funcionários. Conclusões valem só para a empresa. Cresce o risco de desejabilidade social (medo de identificação), então reforçar anonimato e agregação mínima |
| Amostragem probabilística | Precisa de um cadastro (lista de membros de uma comunidade ou associação) e sorteio aleatório simples ou estratificado por área. Só então a margem de erro mede de fato o erro amostral |
| n = 200 | Margem de ± 6,9 p.p.; mais poder; os subgrupos da QP2 deixariam de ser agrupados em "Outras"; o Dunn ficaria mais informativo |
| QP3 com 3 grupos (automatizada, manual, não mede) | Kruskal-Wallis com ε² e pós-teste de Dunn com Holm, no lugar do Mann-Whitney |
| Nova QP relacionando duas variáveis nominais (ex.: M2 × setor) | Qui-quadrado de independência com V de Cramér; Fisher exato se frequências esperadas < 5 |
| Medir retrabalho em horas (razão) | Descritiva com média e desvio-padrão; teste t ou Welch se a distribuição permitir, senão Mann-Whitney; Pearson só com relação linear e normalidade |
| Medir antes e depois de adotar métricas | Desenho pareado: Wilcoxon de postos sinalizados (ordinal) ou t pareado (razão normal) |
| Alfa ≥ 0,70 nos dois construtos | Escores com 4 itens e QP4 com um único Spearman: família principal de 3 testes |

## Arguição: todos precisam saber explicar

- Por que GQM e como cada QP chega a itens e métricas (matriz de rastreabilidade)
- A fórmula da margem de erro, por que p = 0,5 e por que ela não cobre o viés de seleção
- Por que testes não paramétricos (Likert é ordinal; amostra pequena) e por que nunca a média de um item isolado
- Holm: o que controla, como funciona e por que é menos conservador que Bonferroni
- A regra do alfa de Cronbach e por que a decisão mudou entre n = 26 (UT sem UT4, MM item a item) e n = 47 (4 itens nos dois)
- Por que "não rejeitar H0" não prova igualdade, e o papel do tamanho de efeito
- Cada desvio de `docs/DESVIOS.md` e por que foi aceito
- Como o pré-registro foi comprovado (tag `protocolo-v1` antes da 1ª resposta)

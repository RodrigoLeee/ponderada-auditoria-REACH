# Auditoria de Realidade DesignOps: O Framework REACH sob a Lente Humana

**Rodrigo Lee** | Módulo 10 | T13 — G03 | Inteli  
**Data de entrega:** Sprint 4

---

## Sumário

1. [Parte 1 — Triangulação de Eficiência e Habilidade (Efficiency & Ability)](#parte-1--triangulação-de-eficiência-e-habilidade-efficiency--ability)
2. [Parte 2 — Clareza e Resultados (Clarity & Results)](#parte-2--clareza-e-resultados-clarity--results)
3. [Parte 3 — A Lente Humana e a Saúde do Time (Health)](#parte-3--a-lente-humana-e-a-saúde-do-time-health)
4. [Referências](#referências)

---

## Parte 1 — Triangulação de Eficiência e Habilidade (Efficiency & Ability)

### O processo auditado

O processo que escolhi auditar é a **integração da stack de observabilidade com a esteira CI/CD** — mais especificamente o fluxo da Seção 5 do `DESIGN_OPS.md` do grupo, que estabelece que toda mudança de design ou token aprovada precisa ser validada automaticamente na esteira, e que o time deve saber em tempo real se ela afetou a experiência do usuário final.

No contexto do time, atuei como **Frontend Developer**, responsável pelo dashboard React + TypeScript que consome os tokens publicados. Fui eu quem abriu e mergeou o MR !21, que concentrou a maior parte da integração entre a stack de observabilidade local e a esteira GitLab CI — e é essa concentração que está no centro desta análise.

**Efficiency**, conforme Kaplan (NN/g, 2019) [1], pergunta se o processo é repetível e escalável, e se os integrantes conseguem focar em trabalho de valor ou ficam presos em operacional não planejado. **Ability** pergunta se o time tem as competências para executar o processo estabelecido e onde estão as lacunas técnicas.

---

### A evidência: MR !21 — dockerização, dados reais, Prometheus e Grafana

**Evidência 1 — Print do MR !21 no GitLab (`Graduacao / 2026-1B / T13 / G03 / Merge requests / !21`):**

![MR !21 — feat: dockerizado, dados reais, implementação prometheus, e integração com grafana](img/grafana_prometheus_pushgateway_integrado_.png)

O MR !21 (`feat/prometheus-dashboard-observability`, merged em `develop`) concentrou **20 changes num único commit**: dockerização completa da stack, migração de dados mock para dados reais de produção, emissores de métricas nos testes SITL via `conftest.py`, modificação da esteira CI via `ci_push_stage.ps1`, e provisionamento completo do Grafana com as três abas de dashboard. A própria descrição do MR resume bem o escopo:

> *"Adiciona stack de monitoring com Pushgateway, Prometheus e Grafana via Docker. Migra dashboards das 3 abas de mock (simpod-json) para PromQL real. Implementa emissores de métricas nos testes SITL (conftest.py) e na esteira GitLab CI (ci_push_stage.ps1)."*

Um pipeline bem estruturado — como o descrito na Seção 5 do plano, com estágios separados de lint, build, test, deploy-preview e observe — não produz MRs com esse perfil. Quando tudo vai junto num commit só, é sinal de que o processo incremental não estava acontecendo na prática: estava sendo compensado por esforço concentrado de uma pessoa no fim da sprint.

**Evidência 2 — Estado do dashboard após migração para AWS (`pipeline-dash.png`, Sprint 4):**

![Dashboard "Aba B — Esteira CI/CD" — estado em produção após migração para AWS](img/pipeline-dash.png)

O dashboard "Jacthor Engineering › Aba B — Esteira CI/CD", capturado na Sprint 4, mostra dois estados ao mesmo tempo, o que é problemático:

- Stat panels `Pipelines executados`, `Stages OK`, `Duração média pipeline` e `Duração máx pipeline` → **"No data"**
- Gráfico de série temporal G2 com dados históricos reais de `demo_001`, `pipe_101`–`pipe_105`, cobrindo Sprint 3 e 4.

Esses dois estados juntos no mesmo painel deixam claro o que aconteceu: o Prometheus retém os dados de antes da migração para AWS, mas nenhuma métrica nova chegou depois dela. O sistema de observabilidade que deveria monitorar a esteira estava, ele próprio, parado — sem alertar ninguém.

A análise estática de `./src/firmware/monitoring` mostrou a causa raiz:

| Arquivo | Endpoint | Problema identificado |
|---|---|---|
| `grafana/provisioning/datasources/datasource.yml` | `url: http://prometheus:9090` | Hardcoded — não lê variável de ambiente |
| `.env.example` | `PUSHGATEWAY_URL=http://localhost:9091` | Default localhost; inutilizável em AWS |
| `docker-compose.yml` | `GF_SERVER_ROOT_URL=http://localhost:3000` | Hardcoded — não parametrizável via `.env` |
| `tools/ci_push_stage.ps1` | `$env:PUSHGATEWAY_URL` | Env-based sem fallback — falha silenciosa |

O `datasource.yml` é o elo quebrado: o Grafana Provisioning não substitui variáveis de ambiente nesse arquivo. Quando a esteira migrou de local para AWS, a conexão Prometheus → Grafana quebrou sem nenhum aviso. Recriar o `.env` com os endpoints AWS não resolvia — a portabilidade exigiria `envsubst` no entrypoint ou parametrização via `GF_DATASOURCE_*` no compose, e nenhum dos dois foi implementado no MR.

---

### Análise crítica: onde Efficiency e Ability falharam

**A falha de Ability foi técnica e rastreável.** Fui eu quem implementou o MR !21 e fui eu quem não conhecia a limitação do Grafana Provisioning com variáveis de ambiente em `datasource.yml`. Essa limitação está documentada na ferramenta, mas só aparece quando o ambiente muda. O gap não é genérico: é específico, e não pegou no code review porque o revisor rodava no mesmo ambiente local que eu.

**A falha de Efficiency foi estrutural.** O plano de DesignOps descrevia na Seção 5 um pipeline com múltiplos estágios e quality gates que bloqueiam merge em caso de falha. O que o plano não previu foi o que acontece quando a pessoa responsável por configurar esse pipeline está fazendo ao mesmo tempo dockerização, migração de dados, modificação de CI e provisionamento de três dashboards — porque a Larissa, a DevOps Engineer do grupo, estava com carga máxima em outras frentes naquela sprint. O processo documentado assumia capacidade disponível que simplesmente não existia.

A pergunta de Efficiency da NN/g — *"Os integrantes conseguem focar em trabalho de valor, ou estão presos em tarefas operacionais não planejadas?"* — tem resposta direta aqui: a sprint seguinte ao MR !21 foi consumida tentando entender por que o dashboard estava quebrado em AWS, reconfigurando endpoints e verificando o que tinha sido afetado pela migração. Tempo que deveria ir para features do firmware foi para debug de infraestrutura de observabilidade.

O plano estabelecia na Seção 7.4 o critério: *"Algum token quebrou o build?"* — mas não tinha o equivalente para infraestrutura de observabilidade. Essa lacuna estava no processo, não na ferramenta ou nas pessoas.

---

## Parte 2 — Clareza e Resultados (Clarity & Results)

### A decisão auditada

A decisão foi **migrar os dashboards de mock (`simpod-json`) para PromQL real com dados de produção** — o núcleo do MR !21 — e disponibilizar o resultado como o artefato de observabilidade operacional para a parceira Jacthor Drones. O nome do dashboard — **"Jacthor Engineering › Aba B — Esteira CI/CD"** — já indica que foi construído como entregável para a parceira, não como protótipo interno.

O plano de DesignOps (Seção 6) vinculava explicitamente as métricas do pipeline ao framework REACH e à Definition of Done do projeto. A Seção 5.4 detalhava coleta de Core Web Vitals via RUM, alerta de Oncall se CLS > 0,1, e rollback automático via Feature Flag. O dashboard deveria ser o instrumento pelo qual a Jacthor Drones — Thamires, Vinícius e Roosevelt — pudessem verificar o estado da esteira sem precisar do time técnico.

**Clarity**, conforme a NN/g [1], pergunta se os parceiros externos entendem o que a equipe faz e como se engajar com ela. **Results** pergunta se a experiência ou o produto melhorou de forma concreta e verificável.

---

### O que o artefato entregue mostra sobre Clarity e Results

**Evidência — Dashboard em produção, Sprint 4:**

![Dashboard "Aba B — Esteira CI/CD" — o que a Jacthor vê ao abrir o painel](img/pipeline-dash.png)

O `pipeline-dash.png` mostra o estado real do artefato. O que a Jacthor Drones encontra ao acessar o dashboard "Aba B — Esteira CI/CD":

- **Quatro stat panels em "No data"** — os indicadores mais imediatos e visíveis, que a Thamires veria primeiro ao abrir a página
- **Um gráfico de série temporal (G2) com dados históricos** — que existem porque o Prometheus não foi reiniciado desde antes da migração para AWS, não porque o sistema está operando agora

O dashboard foi construído com cuidado real de Clarity: tem guia "Como ler" embutido no topo, painéis nomeados em português, segmentação por stages (`smoke → lint → security → quality → integration`). Dá pra ver que o time pensou no usuário externo. Mas a Clarity prometida pelo plano — *"saibamos em tempo real se a mudança impactou a experiência do usuário final"* — não chegou à parceira. O que chegou foi uma estrutura visual correta com os indicadores principais vazios.

---

### Análise crítica: a armadilha da validação por aparência

O plano previa que as validações com a Jacthor seriam baseadas em evidências concretas: cycle time de pipeline, taxa de sucesso por stage, throughput de builds. Essa foi a promessa de **Results** da Seção 6. Na prática, qualquer validação sobre o dashboard dependeu do gráfico G2 com dados históricos — não de métricas em tempo real. Os stat panels, que são os indicadores mais imediatos de saúde da esteira, estavam em "No data".

Isso é exatamente a armadilha do enunciado: **a validação caiu na opinião visual e subjetiva**. Com os dados principais ausentes, a avaliação do dashboard por alguém externo só poderia ser sobre estrutura — "os painéis estão bem nomeados", "o guia de leitura ajuda", "os stages fazem sentido" — nunca sobre resultado concreto: "a esteira está saudável", "o pipeline de security passou em 100% dos runs desta semana", "o cycle time médio caiu 18% em relação à sprint anterior".

Essa diferença é o que separa Clarity de sua ausência no sentido da NN/g. Não é ter um dashboard bem estruturado — é ter um dashboard que permite ao parceiro externo tomar uma decisão com base no que ele vê. Com os indicadores principais vazios, o parceiro não consegue tomar decisão nenhuma. A mudança técnica foi executada. A evidência de que ela funcionou nunca chegou a quem deveria validá-la. Esse não é um problema de comunicação isolado — é uma consequência direta das falhas de Ability e Efficiency da Parte 1 chegando ao elo de Clarity.

---

## Parte 3 — A Lente Humana e a Saúde do Time (Health)

### O ritual insustentável: o pipeline de produção completo

O diagrama da Seção 5 documenta um fluxo de quinze etapas — do push do designer ao rollback via Feature Flag em produção — passando por lint, build, testes de acessibilidade, regressão visual via Chromatic, deploy preview, code review duplo, merge, deploy em produção via npm + CDN, observabilidade RUM com Core Web Vitals, alerta de Oncall e rollback com post-mortem. É um pipeline de referência para uma equipe de produto consolidada, com papéis dedicados para cada estágio.

Para sete estudantes em sprints de uma semana, com outras três disciplinas simultâneas e entregas paralelas em firmware, backend e dados, esse pipeline representava um compromisso operacional que nenhum integrante podia sustentar por dez semanas seguidas. O plano não perguntou isso em nenhum momento. A Seção 7.6 listava "open questions" — incluindo *"Os testes de regressão visual serão viáveis dentro do tempo da sprint?"* — mas colocar como pergunta aberta não é o mesmo que tomar uma decisão. A pergunta ficou aberta. O pipeline ficou documentado como se fosse executável. Quando a sprint chegou, o processo foi simplificado informalmente, sem registro, porque não havia alternativa.

**Health**, conforme a NN/g [1], pergunta se os membros do time estão satisfeitos, acham o trabalho gratificante e sentem que estão entregando seu melhor valor.

A resposta mais honesta está no próprio MR !21: quando um integrante comprime dockerização, dados reais, modificação de CI e provisionamento de três dashboards num commit único, não é porque o processo foi seguido de forma acelerada. É porque o processo não estava sendo seguido, e alguém precisava entregar antes do fechamento da sprint. Esse é o padrão de Health comprometida que a NN/g descreve — não como insatisfação declarada, mas como comportamento que revela que o processo não se encaixa na capacidade real do time.

---

### Como as práticas de mercado afetaram a carga real

O plano documentou na Seção 5 um stage `observe:rum` que dispara coleta de Core Web Vitals após cada deploy em tag. A Seção 5.4 descrevia LCP, CLS e FID com metas numéricas e alertas de Oncall. A Seção 5.3 descrevia rollback com releases imutáveis, Feature Flags por versão e post-mortem obrigatório a cada rollback.

Nenhuma dessas práticas foi executada. O RUM nunca foi configurado. As Feature Flags de tokens nunca existiram. O post-mortem template nunca foi preenchido — porque nenhum rollback aconteceu pelo processo formal; o que aconteceu foi debug manual de endpoints hardcoded em arquivos YAML, como mostrado na Parte 1.

O custo ficou distribuído de forma invisível: cada integrante que abria o `DESIGN_OPS.md` e via o pipeline de quinze etapas precisava decidir sozinho o que era obrigatório e o que era aspiracional. Essa decisão acontecia individualmente, sem consenso e geralmente sob pressão de prazo. O resultado foi que diferentes partes do pipeline eram executadas por diferentes integrantes em diferentes sprints, sem que o grupo tivesse clareza sobre o que o processo realmente exigia de cada um.

Esse tipo de incerteza é desgastante de um jeito específico: não é a carga de executar as etapas, é a carga de não saber exatamente quais etapas são sua responsabilidade. Um processo com quinze etapas onde todos sabem que não vão cumprir as quinze gera uma sensação constante de dívida operacional. Um processo com cinco etapas que o time de fato cumpre gera o oposto. O DesignOps acadêmico eficaz não é uma versão reduzida do DesignOps de mercado — é um processo desenhado para a capacidade real disponível.

---

### O que deveria ter sido cortado

**O stage `observe:rum` inteiro.** RUM com Core Web Vitals faz sentido para uma equipe com usuários reais em produção contínua. Para um projeto acadêmico de dez semanas cujo dashboard foi acessado principalmente pelo time e pela Jacthor em apresentações, o custo de configurar e manter a instrumentação excedia em muito o valor que ela produziria. A pergunta de Health relevante para o nosso contexto era: *o dashboard estava funcionando na última apresentação para a Jacthor?* — e essa pergunta não precisa de GA4 para ser respondida.

**O mecanismo de Feature Flag por versão de token.** Feature Flags de tokens (`tokens@1.1.0` como fallback para `tokens@1.2.0`) requerem infraestrutura de gestão de flags, integração com o runtime do dashboard e capacidade de monitorar qual versão está ativa. Para o nosso pipeline, onde o "deploy em produção" era o ambiente AWS do grupo, esse mecanismo adicionava complexidade sem adicionar segurança real — o rollback disponível era simplesmente reverter o merge no GitLab.

**O Chromatic como gate bloqueante universal.** Chromatic como gate obrigatório para todo MR de componente pressupõe que o Ryan está disponível para aprovar diffs visuais em tempo hábil para não travar a sprint. Em semanas em que ele estava redesenhando telas e atualizando tokens ao mesmo tempo — que foi a maioria das sprints produtivas do módulo — esse gate criava a escolha entre travar o pipeline ou fazer bypass sem documentação. A versão sustentável seria Chromatic como gate bloqueante para tokens globais e aliases, e como alerta não-bloqueante para tokens de escopo único.

**O post-mortem obrigatório a cada rollback.** O template documentado na Seção 5.3 é a prática correta para times de engenharia em produção. Para um time universitário em sprint de uma semana, um post-mortem formal a cada incidente troca tempo de desenvolvimento por processo de documentação num contexto em que o volume de incidentes é alto e a capacidade do time é limitada. O equivalente funcional para o nosso contexto seria um comentário de três linhas na issue de correção: o que quebrou, por que quebrou, o que foi feito para não repetir.

---

### O princípio que o plano não aplicou a si mesmo

A Seção 7.5 documentou três critérios para avaliar se uma prática deve ser mantida, automatizada ou abandonada: frequência de uso, custo de manutenção e impacto na entrega. São critérios corretos. O problema é que eles nunca foram aplicados às próprias práticas do plano antes de documentá-las.

Se tivessem sido aplicados ao RUM, à Feature Flag de tokens e ao post-mortem obrigatório, a resposta seria clara: frequência de uso baixa, custo de manutenção alto, impacto na entrega incerto para o contexto acadêmico. As três práticas seriam cortadas ou simplificadas antes de entrar no documento.

O time operou com um processo que não conseguia de fato cumprir, em vez de um processo calibrado para o que era possível. Isso é o que precisava ser corrigido desde o planejamento, não descoberto durante a execução.

---

## Referências

[1] Kaplan, K. (2019). *Measuring DesignOps with the REACH Metrics Framework*. Nielsen Norman Group. https://www.nngroup.com/articles/measuring-designops-reach/

[2] Kaplan, K. (2019). *DesignOps 101*. Nielsen Norman Group. https://www.nngroup.com/articles/design-operations-101/

[3] Malouf, D. (2017). *What is Design Operations and why should you care?*. Designer Hangout. https://medium.com/designer-hangout/what-is-design-operations-and-why-should-you-care-b72f02b47761

---

*Evidências primárias desta auditoria:*
- *MR !21 — `Graduacao / 2026-1B / T13 / G03 / Merge requests / !21` (print: `img/grafana_prometheus_pushgateway_integrado_.png`)*
- *Dashboard em produção — `img/pipeline-dash.png`, Sprint 4*
- *Análise estática — diretório `./src/firmware/monitoring`, Sprint 4*
- *`DESIGN_OPS.md` 

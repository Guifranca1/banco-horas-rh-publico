# Banco de Horas: painel de gestão de jornada, pontualidade e absenteísmo

> Case de **analytics aplicado a gestão de pessoas**: da API do sistema de ponto a um painel de decisão com atualização automática, regras de negócio explícitas e acesso controlado.

![Dados fictícios](https://img.shields.io/badge/dados-fict%C3%ADcios-informational)
![Python](https://img.shields.io/badge/Python-pandas%20%C2%B7%20scikit--learn-blue)
![Google Cloud](https://img.shields.io/badge/Google%20Cloud-Cloud%20Run%20%C2%B7%20Scheduler-4285F4)
![Apps Script](https://img.shields.io/badge/Google%20Apps%20Script-painel%20web-34A853)

![Visão geral do painel](img/painel-visao-geral.png)

> **Sobre esta página.** O projeto foi construído em contexto profissional real. Esta página é uma versão **generalizada**: não cita a organização, não traz números reais e todas as imagens usam **dados fictícios gerados por um simulador** (nomes como "Profissional 029", cargos "A a D", unidades "A" e "B"). O código-fonte fica em repositório privado; posso demonstrar o painel e explicar as decisões em uma conversa.

---

## Sumário

1. [Resumo executivo](#resumo-executivo)
2. [O problema de negócio](#o-problema-de-negócio)
3. [Solução e perguntas que o painel responde](#solução-e-perguntas-que-o-painel-responde)
4. [Conheça o painel](#conheça-o-painel)
5. [Como a informação flui](#como-a-informação-flui)
6. [Regras de negócio](#regras-de-negócio)
7. [Decisões de arquitetura e alternativas consideradas](#decisões-de-arquitetura-e-alternativas-consideradas)
8. [Governança, segurança e LGPD](#governança-segurança-e-lgpd)
9. [Qualidade e confiabilidade](#qualidade-e-confiabilidade)
10. [Resultados e impacto](#resultados-e-impacto)
11. [Limitações e próximos passos](#limitações-e-próximos-passos)
12. [Tecnologias](#tecnologias)
13. [Competências demonstradas](#competências-demonstradas)
14. [Contato](#contato)

---

## Resumo executivo

| | |
|---|---|
| **Desafio** | Acompanhar banco de horas, pontualidade e absenteísmo de equipes em turnos dependia de extrações manuais e planilhas, com informação defasada e sem critério único. |
| **Solução** | Um pipeline automatizado lê o sistema de ponto, aplica regras de negócio padronizadas, calcula indicadores e perfis de comportamento e alimenta um painel web de acesso restrito. |
| **Para quem** | Gestão de pessoas, RH e lideranças operacionais. |
| **Como roda** | Atualização automática quatro vezes ao dia, sem intervenção. A única atividade manual recorrente é manter o cadastro de cargos e centros de custo. |
| **Entrega** | 5 telas analíticas, exportação para Excel e PDF, controle de acesso por lista de e-mails e testes automatizados das regras. |

## O problema de negócio

O banco de horas é um **passivo que cresce em silêncio**: horas a favor do colaborador viram obrigação futura, horas em débito viram risco de desconto e conflito. Quando a leitura depende de relatórios soltos, surgem quatro dificuldades:

- **Defasagem:** o gestor descobre o desvio semanas depois, quando já virou saldo alto.
- **Critérios diferentes:** cada relatório trata atraso, falta e justificativa de um jeito, e os números não conversam.
- **Falta de comparação:** é difícil saber se um saldo é "normal" para aquele cargo e turno ou se é um ponto fora da curva.
- **Esforço manual:** cada rodada de relatório consumia horas de uma pessoa de análise.

## Solução e perguntas que o painel responde

O painel organiza o assunto em perguntas de gestão, e não em tabelas:

| Tela | Pergunta que responde |
|---|---|
| **Visão geral** | Qual é o saldo hoje, quantas pessoas estão a favor ou em débito, quem saiu da faixa normal nos últimos dias? |
| **Pontos** | Em um dia ou período: quem chegou atrasado, esqueceu de marcar, faltou ou está com marcação incompleta? |
| **Cargos e turnos** | Onde o absenteísmo e a operação estão mais frágeis? Como cada cargo e turno se compara? |
| **Analytics** | O fluxo de horas é estável ao longo do ano? Que perfis de comportamento existem? Houve efeito depois de uma mudança de processo? |
| **Funcionário** | Como o banco de uma pessoa evoluiu, como ela se compara ao cargo e que PDF posso levar para uma conversa? |

## Conheça o painel

> Todas as imagens abaixo usam dados fictícios.

### Pontos: o dia da equipe em uma tela

Filtros por turno, cargo e horário previsto, e atalhos para o que exige atenção (faltas, atrasos, marcações incompletas, correções manuais).

![Tela de pontos](img/painel-pontos.png)

### Cargos e turnos: absenteísmo e operação

Índice de absenteísmo, horas previstas, entregues e de ausência, no período escolhido, com comparação por cargo ou por turno e exportação em PDF da página.

![Cargos e turnos](img/painel-cargos-turnos.png)

### Analytics: pontos fora da faixa e perfis de comportamento

Cada ponto é uma pessoa em um mês. A faixa usa média e dois desvios padrão e sinaliza casos para investigar. Ao lado, um agrupamento estatístico identifica **quatro perfis**: estáveis, crédito recorrente, débito crônico e oscilantes.

![Pontos fora da faixa](img/painel-analytics.png)
![Perfis de comportamento](img/painel-perfis.png)

### Funcionário: ficha individual com PDF

Saldo, pontualidade, absenteísmo, trajetória do banco e calendário de lançamentos de uma pessoa, com posição em relação ao cargo.

![Ficha do funcionário](img/painel-funcionario.png)

### Tema claro e escuro, e uso no celular

O painel respeita o tema do aparelho e tem layout responsivo. O PDF sempre sai na paleta clara, própria para impressão.

![Tema escuro](img/painel-escuro.png)

## Como a informação flui

![Arquitetura e fluxo de dados](img/arquitetura.png)

Todo o processamento e a entrega acontecem no **ambiente Google** da organização: o **Google Cloud** executa e agenda o pipeline, e o **Google Workspace** guarda os dados e serve o painel. A única peça externa é a API do sistema de ponto.

| # | Etapa | O que acontece | Ferramenta |
|---|---|---|---|
| 1 | **Agendamento** | Dispara a atualização quatro vezes ao dia (00h, 08h, 14h e 20h) | Google Cloud Scheduler |
| 2 | **Execução do pipeline** | Coleta, regras de ponto, indicadores, perfis K-Means e barreira de qualidade, empacotados em contêiner | Cloud Run Jobs, Docker, Python (pandas, NumPy, scikit-learn, requests) |
| | **Segredos** | Guarda e-mail e senha da integração fora do código | Secret Manager |
| | **Cache do histórico** | Permite carga incremental; uma carga completa a cada 28 dias corrige defasagens | Cloud Storage |
| | **Acesso e build** | Contas de serviço com menor privilégio e construção da imagem do contêiner | IAM, Cloud Build |
| 3 | **Camada analítica** | Recebe as abas analíticas; o RH mantém ali o cadastro de cargo, centro de custo e unidade | Google Sheets |
| 4 | **Servidor do painel** | Valida a Conta Google na lista de acessos e entrega os dados ao painel | Google Apps Script |
| 5 | **Painel web** | Cinco telas, filtros, gráficos interativos, exportação para Excel e PDF | HTML, JavaScript, Plotly |
| 6 | **Consumo** | RH e gestores consultam pelo navegador | Conta Google da organização |

**Pontos de atenção do fluxo**

- O sistema de ponto fornece marcações, escalas previstas, justificativas e saldo. O cadastro de cargo e centro de custo não existe nele, por isso vem da planilha, mantida pelo RH.
- A coleta respeita o limite de chamadas da API, repete chamadas que falham e renova o token quando necessário.
- A **barreira de qualidade impede a publicação** de dado claramente quebrado: nesse caso o painel continua mostrando o dado anterior.

## Regras de negócio

Boa parte do valor do projeto está em **tornar explícito o que antes era implícito**. As regras principais:

**Classificação de cada dia de trabalho**

```mermaid
flowchart TD
  A(["Dia de um profissional"]) --> B{"Há escala prevista?"}
  B -- não --> F["Folga, feriado ou marcação em folga"]
  B -- sim --> C{"Há justificativa lançada?"}
  C -- sim --> J["Classifica o motivo<br/>(tabela abaixo)"]
  C -- não --> D{"Há marcações?"}
  D -- não --> D1{"O turno já terminou?"}
  D1 -- sim --> K["Falta"]
  D1 -- não --> K2["Turno não iniciado"]
  D -- sim --> E{"Turno ainda em curso?"}
  E -- sim --> E1["Em andamento<br/>(não é falta nem atraso final)"]
  E -- não --> G["Encaixa cada marcação no horário<br/>previsto mais próximo"]
  G --> H{"Quatro marcações?"}
  H -- não --> H1["Marcação incompleta"]
  H -- sim --> I{"Atraso + intervalo extra + saída antecipada<br/>acima da tolerância do dia?"}
  I -- não --> I1["No horário"]
  I -- sim --> I2["Atrasado ou saída antecipada"]
```

**Tratamento das justificativas**

| Tipo de justificativa | Entra nas horas previstas? | Conta como absenteísmo? |
|---|---|---|
| Férias, folga de escala, feriado | Não | Não |
| Banco de horas, troca de plantão (ausência combinada) | Sim | Não |
| Atestado, afastamento, abono, processo e outros | Sim | **Sim** |
| Home office, curso, sem acesso ao ponto | Sim | Não (conta como horas entregues) |
| Falta sem justificativa | Sim | **Sim** |

**Absenteísmo** = horas de ausência ÷ horas previstas de trabalho × 100. Dias ainda não concluídos ficam fora do cálculo.

**Outras regras que evitam leitura errada**

- **Tolerância diária única:** atraso na entrada, intervalo maior e saída antecipada são somados e comparados com um limite por dia, em vez de multar cada marcação isolada.
- **Turno em andamento:** quem ainda está trabalhando não aparece como falta ou saída antecipada. As marcações entram na ordem de chegada e o encaixe definitivo só ocorre quando o turno acaba.
- **Turnos noturnos:** o cálculo trata corretamente a virada do dia.
- **Perfis de comportamento:** agrupamento K-Means (4 grupos) sobre média de lançamento, volatilidade, quantidade de lançamentos, proporção de créditos e saldo atual. Os grupos recebem nomes de negócio pelas características do centro de cada um.
- **Faixa de atenção:** média e dois desvios padrão, apresentada como **sinal para investigar**, nunca como prova de problema.

## Decisões de arquitetura e alternativas consideradas

| Decisão | Por quê | Alternativas e limite |
|---|---|---|
| **Planilha Google Sheets como camada analítica** | O RH já trabalha em planilhas, a edição do cadastro é direta, o custo é baixo e não há servidor para operar. | Banco de dados relacional ou data warehouse seriam melhores com volume maior. O limite de 10 milhões de células da planilha é monitorado pelo pipeline. |
| **Apps Script como servidor do painel** | Autenticação pela conta Google da organização, lista de acessos em uma aba, publicação sem infraestrutura. | Um serviço web próprio daria mais controle, com custo de manutenção muito maior para este porte. |
| **Job agendado, não servidor ligado** | O trabalho é em lote, quatro vezes ao dia. Paga-se só pela execução. | Servidor sempre ligado ou orquestrador de fluxos (excesso para o tamanho do problema). |
| **Carga incremental com cache** | A API tem limite de chamadas. Refazer todo o histórico a cada rodada seria lento e desnecessário. Uma carga completa a cada 28 dias corrige defasagens. | Carga sempre completa (simples, porém lenta). |
| **Barreira de qualidade e trava de execução** | Dado quebrado não pode sobrescrever a visão que o gestor usa. Duas execuções simultâneas não podem se atropelar. | Publicar sempre e corrigir depois. |
| **Painel em uma única página HTML e JavaScript** | Cabe nas restrições do Apps Script, não exige etapa de build e permite controlar o visual e as exportações (Excel e PDF). | Ferramenta de BI dedicada: mais recursos prontos, mas com licença, curva de adoção e menos controle sobre regras e visual. |

## Governança, segurança e LGPD

- **Acesso restrito por e-mail:** só quem está na lista de acessos abre o painel, e a validação ocorre no servidor, a cada chamada de dados.
- **Credenciais fora do código:** a senha da integração fica em cofre de segredos; o código nunca a contém.
- **Menor privilégio:** a conta que executa o pipeline só acessa a planilha, o cache e os segredos de que precisa.
- **Dado sensível:** justificativas como atestado podem ser dado pessoal sensível. O painel mostra o **motivo agrupado** e as horas, e a lista de acessos deve ficar restrita a quem precisa.
- **Dados fictícios nesta página:** nenhuma imagem ou número aqui vem de pessoas reais.

## Qualidade e confiabilidade

- **15 testes automatizados** das regras: leitura de escala (inclusive virada de dia), classificação de justificativas, encaixe das marcações, turno em andamento, cálculo de horas de absenteísmo e a barreira de publicação. Executados e aprovados.
- **Teste de equivalência:** uma execução incremental produz **exatamente o mesmo resultado** de uma carga completa para a mesma data. Validado em dados sintéticos, nas cinco abas analíticas.
- **Simulador de dados:** o pipeline roda de ponta a ponta sem credenciais, o que permite demonstrar e testar sem tocar em dado real.
- **Idempotência e segurança de execução:** trava contra duas execuções simultâneas, escrita atômica do cache e abortar quando alguma chamada falha, em vez de publicar dado parcial.

## Resultados e impacto

Para ser transparente sobre o que é fato e o que é potencial:

| Tipo | O que posso afirmar |
|---|---|
| **Observado** | A atualização deixou de ser manual e passou a rodar sozinha quatro vezes ao dia. A carga incremental leva minutos, e a completa, algumas horas. As regras de ponto, antes dispersas em planilhas, agora estão em um único lugar, versionadas e testadas. |
| **Demonstrativo** | Os gráficos e indicadores desta página, com dados fictícios, mostram o tipo de leitura que o painel oferece. Eles **não representam resultados reais**. |
| **Benefício potencial** | Antecipar ação sobre saldos extremos, comparar cargos e turnos com o mesmo critério, apoiar o planejamento de férias e de escalas, reduzir o tempo de preparo de relatórios. |
| **Como medir** | Tempo de preparo mensal do relatório antes e depois; defasagem entre um desvio e a ação do RH; número de pessoas fora da faixa mês a mês; tempo para responder a uma pergunta da diretoria. |

## Limitações e próximos passos

**Limitações conhecidas**

- A planilha tem teto de células; para volumes muito maiores, o caminho é migrar a camada analítica para um banco de dados.
- O cadastro de cargo, centro de custo e unidade depende de manutenção manual do RH.
- Regras de classificação de justificativas dependem do vocabulário usado pela organização e podem exigir ajuste em outro contexto.

**Roadmap**

- Meta de banco de horas por pessoa (faixa de referência) e alerta quando sair dela.
- Acompanhamento mensal de quem está fora da faixa, para ver se o desvio persiste.
- Seção de férias: vencimentos e planejamento.
- Alerta automático de falha da execução agendada.
- Versão replicável para outras organizações, com adaptador por sistema de ponto.

## Tecnologias

| Camada | Ferramentas |
|---|---|
| Dados e regras | Python, pandas, NumPy, scikit-learn (K-Means), requests |
| Automação | Google Cloud (Cloud Run Jobs, Cloud Scheduler, Secret Manager, Cloud Storage, IAM, Cloud Build), Docker |
| Camada analítica | Google Sheets |
| Painel | Google Apps Script, HTML, CSS e JavaScript, Plotly |
| Qualidade | pytest, simulador de dados determinístico |

## Competências demonstradas

- **Diagnóstico de negócio:** transformar um incômodo operacional em perguntas de gestão e indicadores.
- **Estruturação de regras:** converter critérios implícitos em regras explícitas, testáveis e documentadas.
- **Engenharia de dados:** coleta com limite de chamadas, carga incremental, cache, validação antes de publicar.
- **Automação de ponta a ponta:** do agendamento à entrega, com segredos, contas de serviço e operação diária.
- **Análise estatística aplicada:** faixas de controle e agrupamento em perfis, sempre com leitura prudente.
- **Produto e comunicação:** painel pensado para quem decide, com PDF e Excel para levar a uma reunião.
- **Governança:** controle de acesso, menor privilégio e cuidado com dados pessoais.

## Contato

**[SEU NOME]** · [Seu cargo ou título profissional]
LinkedIn: [link do seu perfil] · E-mail: [seu e-mail profissional]

Quer ver o painel funcionando ou conversar sobre a abordagem? Fale comigo.

---

<sub>Projeto realizado em contexto profissional, com autorização para esta divulgação generalizada. Marcas, nomes, números e dados reais foram removidos; as imagens usam dados fictícios.</sub>

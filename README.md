# Vitor Eduardo

**Engenharia Elétrica e Ciência da Computação**

Boa parte do que eu programo nasce de alguma coisa que vejo dar trabalho no dia a dia. Na minha igreja, por exemplo, organizar uma escala envolve gente, horários, funções e vagas. Foi daí que nasceu a Torre. Comecei com um site de inscrição ligado a uma planilha. Hoje, meu trabalho é fazer o site e o quadro da equipe mostrarem a mesma escala sem ninguém precisar digitar tudo duas vezes.

## Projetos

| Projeto | O que construí |
| :-- | :-- |
| [Torre 24/7](https://github.com/vitor-eduardo-dev/Torre) | O código público da primeira versão liga as inscrições ao Google Sheets. Na versão atual, em piloto, a inscrição é confirmada quando há vaga, e o quadro da equipe se atualiza sozinho. |
| [Discipline](https://github.com/vitor-eduardo-dev/discipline) | API em Python para acompanhar hábitos, histórico e sequências. O código está aberto sob licença MIT. |
| Sistema de Cantina | Uma aplicação web que funciona offline para registrar vendas e organizar caixa. O ponto do projeto é não depender de internet para continuar atendendo. |
| Gerenciador de EBD | Ferramenta para organizar turmas, registrar presença e acompanhar visitantes na Escola Bíblica Dominical. |
| AdvogaIA | Protótipo que usa documentos e jurisprudência como base para montar minutas de parecer. O fluxo de geração foi testado com respostas simuladas; a qualidade do modelo real ainda está em avaliação. |

## Por dentro da Torre

O banco é a referência da escala. O Google Sheets virou o quadro de trabalho da equipe, não um segundo lugar para controlar vagas. No piloto, testei o ciclo completo: inscrição, reenvio sem duplicar, cancelamento com justificativa e devolução da vaga.

```mermaid
flowchart LR
    SITE["Site de inscrição"] -->|"Inscrição ou consulta"| API["API"]
    API -->|"Confirma e grava a vaga na mesma transação"| DB[("PostgreSQL")]
    SCRIPT["Apps Script"] -->|"Busca a versão atual da escala"| API
    SCRIPT -->|"Atualiza sem perder a formatação"| QUADRO["Quadro no Google Sheets"]
```

## Como meu trabalho mudou em 2026

![Primeira Torre com planilha; API do Discipline; sistemas para cantina e EBD; piloto integrado da Torre e geração estruturada no AdvogaIA.](assets/evolucao-2026.svg)

**Python** é onde mais desenvolvo APIs, automações e protótipos de IA. **TypeScript e JavaScript** são minha base nas interfaces e integrações. Na Torre, também uso **SQL/PostgreSQL** para trabalhar com vagas e inscrições e **Apps Script** para atualizar o quadro.

## Atividade em 2026

![Calendário de commits no histórico público de Torre e Discipline, em que os dias com mais commits têm verde mais forte.](assets/atividade-publica-2026.svg)

![Torre: 10 commits; Discipline: 5 commits.](assets/projetos-publicos-2026.svg)

Os gráficos acima mostram commits nos repositórios públicos **Torre** e **Discipline**, não horas de trabalho nem todo o meu GitHub. Parte do trabalho do ano ficou em branches, repositórios privados ou no meu computador. O [gráfico oficial do perfil](https://github.com/vitor-eduardo-dev?tab=overview&from=2026-12-01&to=2026-12-31) segue outra contagem.

**Contato:** [vitoreduardo03@hotmail.com](mailto:vitoreduardo03@hotmail.com)

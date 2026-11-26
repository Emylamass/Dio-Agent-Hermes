# DIO Agent — Mentor de Cibersegurança e Análise de Vulnerabilidades

Este projeto evolui o **DIO Agent** (baseado no repositório [digitalinnovationone/dio-agent](https://github.com/digitalinnovationone/dio-agent)) executado no **Hermes Agent**, transformando-o em um mentor voltado para **Cibersegurança, AppSec e Análise de Vulnerabilidades**.

Em vez de treinar um modelo ou entregar respostas prontas sem contexto, a especialização atua por meio de instruções estruturadas em arquivos Markdown (`SKILL.md`, base de conhecimento, persona e roteamento em `AGENTS.md`), guiando o agente a levantar o contexto antes de sugerir comandos, avaliar **impacto, probabilidade e severidade** e orientar correções defensivas.

---

## Por que essa especialização?

Em cenários reais de segurança e desenvolvimento, responder sem entender o ambiente pode gerar correções inadequadas, comandos arriscados ou falsas prioridades. A proposta desta adaptação é fazer o agente agir como um mentor técnico:

- **Perguntar antes de agir:** entender exposição, ativos envolvidos, permissões e ambiente antes de propor comandos.
- **Analisar de forma estruturada:** identificar falhas, vetor de exploração, mapeamento de referência (como MITRE ATT&CK / CWE), avaliação de risco e caminhos de mitigação.
- **Ensinar com segurança:** manter foco defensivo e educacional, utilizando exclusivamente ambientes e códigos de laboratório.

---

## Estrutura do Projeto e Arquivos Criados/Alterados

> Ajuste a árvore abaixo conforme os arquivos finais do seu repositório.

```text
dio-agent/
├── AGENTS.md                           # Tabela de skills e regras de ativação do agente
├── app.py                              # Script de laboratório (versão vulnerável e corrigida)
├── README.md                           # Documentação deste projeto
├── agent/
│   ├── persona.md                      # Persona de mentor em cibersegurança e AppSec
│   └── knowledge/
│       └── security-basics.md          # Conceitos base: vulnerabilidade, ameaça, risco, CIA e boas práticas
└── skills/
    └── vulnerability-analysis/
        ├── SKILL.md                    # Roteiro operacional seguido pelo agente (com name e description)
        └── README.md                   # Explicação da skill para leitura humana

🛡️ DIO Agent — Especialização em Cibersegurança (Análise de Vulnerabilidades)


Sobre o projeto

Este projeto é uma evolução do repositório oficial DIO Agent, desenvolvida como desafio prático do curso de Cibersegurança. O objetivo foi transformar um agente de estudos generalista em um mentor especializado em Segurança da Informação, capaz de conduzir análises técnicas de forma estruturada, investigativa e defensiva — sem alterar ou treinar pesos de modelos, utilizando apenas engenharia de contexto baseada em arquivos Markdown.
Diferente de um chatbot comum que entrega respostas prontas ou comandos imediatos, o agente foi instruído a atuar como um profissional de AppSec/Segurança: ele primeiro coleta o contexto do ambiente, avalia impacto, probabilidade e severidade, mapeia ameaças e orienta a remediação de forma educativa.

Objetivos

• Especializar o comportamento de um agente de IA utilizando arquitetura baseada em arquivos (AGENTS.md, persona.md, knowledge/ e skills/).
• Criar uma base de conhecimento fundamental em segurança (security-basics.md) cobrindo a tríade CID (Confidencialidade, Integridade e Disponibilidade), vulnerabilidade, ameaça e risco.
• Desenvolver uma nova habilidade (vulnerability-analysis) com regras estritas de postura defensiva e análise guiada.
• Validar o comportamento do agente na prática por meio de testes de AppSec (SQL Injection) e cenários de infraestrutura exposta.
• Documentar todo o fluxo de execução e evolução no GitHub como portfólio técnico.

Arquitetura e arquivos criados/alterados

Para ensinar a nova especialização ao agente sem comprometer suas funções originais de mentoria, a seguinte estrutura foi implementada no repositório:
text
dio-agent/
├── AGENTS.md                              # [Alterado] Inclusão da skill na tabela de roteamento principal
├── agent/
│   ├── persona.md                         # [Alterado] Adição de postura investigativa, ética e defensiva
│   └── knowledge/
│       └── security-basics.md             # [Criado] Base teórica: Tríade CID, Risco, Ameaça e Boas Práticas
└── skills/
    └── vulnerability-analysis/
        ├── SKILL.md                       # [Criado] Roteiro passo a passo que o agente segue na análise
        └── README.md                      # [Criado] Documentação humana explicando o propósito da skill
Use o código com cuidado.

Resumo das modificações


Arquivo	Ação	Descrição técnica
skills/vulnerability-analysis/SKILL.md
	Criado	Define o fluxo obrigatório da skill (metadados name e description, coleta de contexto antes de agir, matriz de impacto/probabilidade/severidade e regras anti-exploração).
skills/vulnerability-analysis/README.md
	Criado	Documentação voltada para humanos detalhando quando e como a habilidade é acionada.
agent/knowledge/security-basics.md
	Criado	Consolida conceitos essenciais de Cibersegurança (Tríade CID, Vulnerabilidade vs. Ameaça vs. Risco, Princípio do Menor Privilégio) para embasar as respostas.
agent/persona.md
	Alterado	Ajusta o tom do mentor para priorizar perguntas de diagnóstico e pensamento crítico antes de sugerir comandos ou correções.
AGENTS.md
	Alterado	Registra a skill vulnerability-analysis na tabela global para que o harness identifique o gatilho automaticamente.

Resumo das modificaçõesExportar para Sheets

Como executar o agente no Harness

O projeto foi testado utilizando o Hermes via terminal integrado, mas é compatível com qualquer harness que suporte o padrão AGENTS.md (como Google Antigravity, Claude Code ou OpenCode).

1. Clonar o repositório

bash
git clone https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git
cd dio-agent
Use o código com cuidado.
Atenção: É fundamental abrir o terminal dentro da pasta raiz do projeto (dio-agent/), onde está localizado o arquivo AGENTS.md. Caso contrário, o harness não carregará a persona, o conhecimento e as skills personalizadas.

2. Iniciar o agente no Hermes

Com o Hermes devidamente instalado e configurado:
bash
hermes
Use o código com cuidado.

3. Exemplos de prompts para acionar a skill

• Análise de código (AppSec):"Atue como especialista em AppSec. Analise este trecho de código de login em Python (app.py), identifique possíveis falhas, explique o risco e me ajude a corrigir."
• Cenário de infraestrutura:"Tenho um servidor Ubuntu de laboratório exposto na internet com acesso SSH aberto. Como devo avaliar os riscos desse ambiente?"

Testes práticos e validação

Durante o desenvolvimento, o agente foi submetido a dois cenários principais de validação em ambiente controlado:

1. Revisão de Código Seguro (SQL Injection)

• Cenário: Criação de um script app.py contendo uma consulta SQL construída via concatenação direta de strings com entradas do usuário.
• Comportamento do Agente: O agente identificou a vulnerabilidade de SQL Injection, classificou a severidade como crítica, mapeou a técnica correspondente no framework MITRE ATT&CK (Exploit Public-Facing Application) e orientou a refatoração para consultas parametrizadas (Prepared Statements).
• Revalidação: Após aplicar a correção no código, uma nova varredura foi solicitada ao agente, confirmando a mitigação efetiva da falha.

2. Avaliação de Infraestrutura (Contexto antes da Ação)

• Cenário: Simulação de dúvida sobre um servidor Ubuntu de laboratório exposto.
• Comportamento do Agente: Em vez de listar comandos genéricos de firewall imediatamente, o agente aplicou as regras do SKILL.md e questionou o contexto (serviços ativos, política de chaves SSH, finalidade do servidor e exposição de portas) antes de recomendar o plano de hardening.

Melhoria implementada

Como evolução além do roteiro base do curso, foi implementada a padronização estruturada de triagem de risco dentro da skill vulnerability-analysis.
• Por que essa melhoria foi escolhida: Em ambientes reais de segurança, relatórios inconsistentes dificultam a priorização de correções.
• Como funciona: Toda análise conduzida pela skill segue um formato previsível contendo:
	1. Diagnóstico de Contexto (perguntas de triagem inicial);
	2. Classificação de Risco (avaliação explícita de Impacto, Probabilidade e Severidade);
	3. Relação com a Tríade CID (qual pilar está ameaçado);
	4. Plano de Remediação e Validação (orientação defensiva passo a passo).

Evidências do laboratório

<img width="1344" height="964" alt="image" src="https://github.com/user-attachments/assets/45ee5966-bf80-429d-a520-292e53e400be" />
<img width="1488" height="368" alt="image" src="https://github.com/user-attachments/assets/ac7a476b-ac1e-46d8-9d83-f4c7fc54aaa8" />


Aviso legal

Este projeto possui finalidade exclusivamente educacional. Todos os testes de vulnerabilidade e cenários de infraestrutura foram realizados em código próprio e ambiente de laboratório controlado. O agente foi projetado estritamente com diretrizes defensivas e éticas.

Considerações finais

Este desafio demonstrou na prática como a arquitetura de agentes modernos permite criar assistentes altamente especializados por meio de documentação clara, regras bem definidas e engenharia de contexto. Mais do que automatizar respostas, o foco foi construir um mentor que estimula o raciocínio analítico e as boas práticas de Segurança da Informação.
Projeto desenvolvido para fins de estudo e portfólio em Cibersegurança.

# Mylla Fernandes Nails
### Plataforma de agendamento e gestão comercial · Estudo de caso

**Autoria e condução do projeto:** Ana Carla Machado Alves  
**Metodologia:** desenvolvimento assistido por inteligência artificial de ponta a ponta  
**Status:** publicado em dezembro de 2026  
**Site público:** [Acessar a plataforma](https://mylla-public.studio-mylla.workers.dev)

## Visão geral

Plataforma web desenvolvida para atender uma necessidade real de um pequeno negócio: organizar a agenda de um estúdio de unhas, apresentar os serviços às clientes e centralizar a gestão comercial.

O projeto reúne uma interface pública responsiva e um painel administrativo separado, com regras de negócio para disponibilização de horários, precificação e gerenciamento de atendimentos.

> Este repositório público documenta o projeto como estudo de caso. O código-fonte comercial, as configurações internas e os dados da cliente permanecem privados.

## Desenvolvimento assistido por IA

A inteligência artificial foi utilizada **em todas as etapas do desenvolvimento**: concepção, análise de requisitos, planejamento, arquitetura, geração e revisão de código, interface, investigação de erros, testes, documentação, segurança e implantação.

Minha atuação foi conduzir o projeto a partir das necessidades da cliente, orientar as ferramentas de IA, definir requisitos e regras de negócio, selecionar alternativas, avaliar os resultados, identificar problemas durante os testes e validar as soluções propostas.

O objetivo foi desenvolver uma solução funcional para um negócio real, combinando pensamento matemático, análise crítica, experimentação e uso responsável de IA. O projeto não é apresentado como código integralmente escrito de forma manual nem como demonstração de domínio independente de todas as tecnologias utilizadas.

## Funcionalidades

| Área pública | Gestão administrativa |
| --- | --- |
| Catálogo de serviços e valores | Gestão de serviços, preços e duração |
| Consulta de disponibilidade por data e serviço | Configuração de períodos de trabalho |
| Agendamento com prevenção de conflitos | Gestão de agendamentos |
| Interface adaptada para dispositivos móveis | Consolidação de faturamento por período |
| Contato e informações de privacidade | Promoções por intervalo de datas |

## Tecnologias exploradas

| Camada | Tecnologias e conceitos |
| --- | --- |
| Interface | HTML5, CSS3, JavaScript |
| Back-end | JavaScript, API HTTP, Cloudflare Workers |
| Persistência | Cloudflare D1, SQLite, SQL |
| Autenticação e proteção | Cloudflare Access, JWT, Turnstile, Content Security Policy |
| Versionamento e publicação | Git, GitHub, implantação automatizada |
| Validação | Node.js Test Runner, SQLite em memória, testes automatizados e testes no navegador |

## Arquitetura conceitual

```mermaid
flowchart LR
    C[Cliente] --> P[Aplicação pública]
    P --> W[API pública]
    W --> V[Verificação anti-bot]
    W --> D[(Banco de dados)]
    A[Administradora] --> X[Autenticação]
    X --> G[Painel administrativo]
    G --> M[API administrativa]
    M --> D
```

As áreas pública e administrativa possuem funções e controles de acesso distintos. O servidor valida as operações antes de consultar ou alterar os registros.

## Modelagem matemática do agendamento

Um dos principais desafios foi representar os atendimentos como **intervalos de tempo** e verificar sua compatibilidade com a disponibilidade do estabelecimento.

Se um atendimento candidato ocupa o intervalo [s, e) e uma reserva existente ocupa [a, b), existe conflito quando:

```text
s < b  e  e > a
```

O uso de intervalos semiabertos permite que um novo atendimento comece exatamente no término do anterior, sem gerar sobreposição.

### Exemplo ilustrativo

| Atendimento | Início | Término | Situação |
| --- | --- | --- | --- |
| Reserva existente | 10:00 | 10:40 | Ocupado |
| Candidato A | 10:30 | 11:00 | Conflito |
| Candidato B | 10:40 | 11:10 | Compatível, se houver disponibilidade |

O sistema considera a duração do serviço, os períodos de trabalho disponíveis, os horários já reservados e possíveis encaixes. A checagem de disponibilidade no servidor também protege contra tentativas simultâneas de ocupar o mesmo período.

Essa aplicação de modelagem de intervalos é particularmente relevante para minha formação em Matemática e Engenharia Matemática.

## Segurança e privacidade

Medidas adotadas no projeto:

- Separação entre as áreas pública e administrativa, com autorização no servidor.
- Autenticação administrativa e validação de tokens assinados.
- Proteção contra automação abusiva no formulário de agendamento.
- Validação de entradas e restrição de operações públicas.
- Configuração de políticas de segurança do navegador.
- Minimização de dados pessoais e rotina de anonimização de identificadores.
- Prevenção de conflitos de reserva e consistência de valores monetários em centavos inteiros.

Essas medidas reduzem riscos, mas não constituem certificação de segurança nem garantia de conformidade legal absoluta.

## Testes e validação

**14 testes automatizados aprovados em ambiente local** na revisão de 30/12/2026: 13 testes da suíte de segurança e regras de negócio e um teste complementar de reserva simulada em banco isolado.

| Grupo de testes | Resultado |
| --- | --- |
| Autenticação e separação de rotas | Aprovado |
| Rejeição de tokens inválidos e e-mails não autorizados | Aprovado |
| Validação da proteção anti-bot em ambiente simulado | Aprovado |
| Migrações, histórico e regras de privacidade | Aprovado |
| Promoções, integridade de preços e disponibilidade | Aprovado |
| Criação de reserva simulada, bloqueio de conflito e encaixe | Aprovado |

Também foram realizadas verificações no site publicado: abertura do novo endereço, catálogo, formulário, consulta de disponibilidade, preços e durações, exibição do mecanismo anti-bot e redirecionamento para a autenticação administrativa.

A reserva completa com verificação humana no ambiente comercial e o primeiro acesso da cliente ao novo endereço ficaram como validações pós-entrega. Os testes simulados não alteraram dados reais.

## Aprendizados

- Traduzir requisitos comerciais em regras de negócio verificáveis.
- Aplicar modelagem matemática a uma situação prática.
- Utilizar IA de forma iterativa para desenvolver e depurar software.
- Avaliar criticamente resultados produzidos por ferramentas de IA.
- Incorporar segurança e privacidade desde a concepção.
- Compreender o fluxo entre interface, servidor, banco de dados e publicação.

## Sobre mim

Sou licenciada em Matemática pela UFRJ e estudante de Engenharia Matemática na mesma instituição, com interesse em inteligência artificial, automação, modelagem matemática e desenvolvimento de soluções tecnológicas.

## English summary

AI-assisted development of a full-stack scheduling and business-management platform for a real small business. The project explores serverless architecture, interval-based scheduling, access control, SQL persistence, privacy-aware design and automated testing. AI supported every development stage; my contribution focused on requirements, project direction, iterative validation and evaluation of the proposed solutions. This public repository is a case study, not the commercial application's source code.

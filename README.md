# Projeto Final IbmecJr x Visagio

## Intelligent Team: Copiloto de Operações de Campo

> Este repositório é um **fork** de [eliziarioo/EmpresaB-Inovacoes-Produtos](https://github.com/eliziarioo/EmpresaB-Inovacoes-Produtos), projeto em grupo do Processo Seletivo 26.2 da **Ibmec Jr Soluções**, em parceria com a **Visagio**. O histórico de commits e o crédito de cada pessoa foram mantidos.

Protótipo de um copiloto que recomenda equipes habilitadas para cada ordem de serviço e apoia o técnico em campo, com três perfis: **gestor**, **técnico** e **administrador**. Apresentado em 29/10/2026.

## Links

- Portfólio: https://jpedroferreira07.github.io/portfolio/
- Vídeo de apresentação: _(link em breve)_
- Repositório original da equipe: https://github.com/eliziarioo/EmpresaB-Inovacoes-Produtos

## Minha participação

Sou **João Pedro Ferreira** e fiquei com a **Parte A do front-end** e com a **integração das três partes**:

- **Conexão do front-end em React com a API** (Django e Django REST Framework): chamadas com token e volta automática ao login quando a sessão expira.
- **Login com perfis** ("Entrar como…") e **rotas protegidas** por perfil com React Router.
- **Painel de operações** do gestor e do administrador, com contadores, ordens de serviço, alertas e profissionais disponíveis, usando os dados da API.
- **Painel administrativo**: documentos, usuários, auditoria e envio de documento.
- **Tela de profissionais** e janela simulada de recuperação de senha.
- **Integração das três partes** do front-end em um só site: as telas do gestor (Parte B) dentro do layout e o app do técnico (Parte C) na rota do técnico, com o mesmo login e o mesmo token.
- A **aprovação da equipe** passou a chamar a API, no lugar de uma resposta simulada.
- Regras de acesso: a aba "Ordens de serviço" e o botão "Nova ordem de serviço" são só do gestor.

## Quem fez o quê

| Pessoa | Parte |
|---|---|
| João Pedro Ferreira | Parte A (base, login, rotas, painel, administrador) e integração |
| Pedro Albuquerque | Parte B (fluxo do gestor: leitura da ordem e equipe recomendada) |
| Bernardo Eliziario | Parte C (app do técnico, com modo offline) |
| Giovanna Perrone | API em Django |

## Tecnologias

React 19 · Vite · React Router · Django · Django REST Framework · oxlint

## Como rodar

Você precisa de **Node.js** e **Python 3**. Em dois terminais, a partir da raiz do repositório:

**1. API** (`http://127.0.0.1:8000`)

```bash
cd api
python -m venv .venv
.venv\Scripts\activate          # macOS / Linux: source .venv/bin/activate
pip install -r requirements.txt
python manage.py runserver
```

**2. Front-end** (`http://localhost:5173`)

```bash
cd front-end
npm install
npm run dev
```

As contas de teste (fictícias) estão na seção "Login e perfis" do [`api/README.md`](api/README.md). Para zerar os dados da demonstração, use `POST /demo/reiniciar` na API.

Mais detalhes: [`front-end/README.md`](front-end/README.md) e [`api/README.md`](api/README.md).

## Limites do protótipo

- A leitura da ordem de serviço pela IA é **simulada**; o protótipo mostra o fluxo, não um modelo real.
- Parte das telas do gestor usa dados de exemplo; a aprovação da equipe, o painel, os documentos, os usuários e a auditoria usam a API.

---

# README original da equipe

# Projeto Final IbmecJr x Visagio

## Copiloto de Operações de Campo

Repositório da equipe de código de Produtos e Inovações para o Projeto Final do Processo Seletivo 26.2 da IbmecJr, em parceria com a Visagio.

### Contexto

O Projeto Final consiste em criar, em conjunto com as demais áreas da empresa (Marketing, Vendas, Processos, Financeiro, Jurídico e Gestão de Pessoas), um produto baseado em IA a partir de um case fictício: uma empresa de médio porte que presta serviços técnicos e manutenção industrial para o setor de Óleo e Gás. A receita vem de contratos e os custos vêm de mão de obra especializada, equipamentos e execução dos serviços.

A apresentação final está marcada para 29/10/2026.

### O problema

Hoje as empresas montam as equipes de forma manual e o técnico não tem apoio imediato em campo. Isso gera:

- técnico sem a habilitação exigida pela OS (atraso, retrabalho e multa)
- equipe maior ou mais distante do que precisava (deslocamento e diárias)
- técnico parado sem OS compatível (mão de obra paga sem receita)
- certificação que vence sem aviso (perda de capacidade e risco de conformidade)
- dúvida de procedimento em campo (retrabalho e risco de segurança)

### A solução

Um copiloto que acompanha o serviço técnico do começo ao fim, em dois módulos que usam a mesma base de dados (ordens de serviço, técnicos e certificações, manuais e normas).

**Módulo 1: recomendação de equipes (antes do serviço)**
1. Lê a OS em texto livre e infere tipo de serviço, habilitações, tamanho da equipe e duração.
2. Cruza com a base: certificações vigentes, disponibilidade, localização e histórico de serviços parecidos.
3. Sugere a equipe com o motivo de cada escolha, e o gestor aprova ou ajusta.

**Módulo 2: assistente de procedimentos (durante o serviço)**
- O técnico pergunta em linguagem natural e o assistente responde só com base nos manuais, procedimentos e normas do cliente.
- Toda resposta cita o trecho e a fonte.
- Já conhece a OS, o equipamento e as habilitações de quem pergunta.
- Avisa que não substitui o procedimento oficial.
- No fim, o técnico registra a execução e o registro volta para a base, melhorando as estimativas do módulo 1.

Princípio do produto: a IA sugere, o gestor decide. O modelo que lê a OS e conversa não é retreinado, e o histórico alimenta só uma camada de previsão, sem usar informações sensíveis.

### Protótipo

O protótipo mostra um serviço em cinco telas:

1. Painel do gestor (fila de OS e capacidade das equipes)
2. OS entrando (texto livre ao lado dos requisitos que a IA identificou)
3. Equipe sugerida (nomes, justificativas e botões de aprovar ou ajustar)
4. Visão do técnico (agenda do dia e alertas de vencimento de certificação)
5. Chat do técnico (resposta com trecho do manual e fonte)

### Equipe

#### Equipe de código

- Bernardo Eliziario
- Giovanna Perrone
- João Pedro Ferreira
- Pedro Albuquerque

#### Equipe de forma geral

- Bernardo Eliziario
- Giovanna Coelho (Equipe de Design)
- Giovanna Perrone
- João Pedro Ferreira
- João Victor Braga (Equipe de Design)
- Pedro Albuquerque
- Yanne Joia (Equipe de Design)

## O que cada área entrega

A empresa tem sete setores, cada uma com entregas próprias, mas o resultado final tem que ser uma solução integrada.

- **Produtos e Inovações:** define e evolui o produto e o protótipo, e avisa as demais áreas quando algo muda.
- **Marketing:** benchmark, nome, identidade visual, estratégia de comunicação e quatro materiais, um deles em vídeo.
- **Vendas:** perfil de cliente, roteiro de diagnóstico, proposta comercial por módulo e simulação de reunião.
- **Processos:** processo atual como hipótese, gargalos e processo futuro com o produto, no Bizagi.
- **Financeiro:** DRE e fluxo de caixa do case, custos e receita do produto e cenários de viabilidade.
- **Jurídico:** mapa de riscos dos dois módulos, cláusulas-chave e requisitos de conformidade.
- **Gestão de Pessoas:** mapa de competências, plano de capacitação, análise de adoção e Post-Mortem.

### Entregas mínimas de Produtos e Inovações

Objetivo da área: definir a solução proposta e mostrar como o produto atende à oportunidade identificada, além de manter as outras áreas informadas sobre as definições do produto, avisando quando algo ainda for preliminar e quando houver mudança relevante.

- [x] Identificação do problema e da oportunidade de negócio
- [x] Definição da proposta de valor e do público inicialmente considerado
- [x] Descrição do escopo, das funcionalidades e da lógica de funcionamento do produto
- [x] Protótipo demonstrativo, utilizando recursos compatíveis com o nível de desenvolvimento esperado
- [x] Justificativa das principais decisões e dos diferenciais da solução

### Status do projeto

- [x] Exploração inicial
- [x] Definição da proposta-base
- [x] Desenvolvimento e validação
- [x] Consolidação final

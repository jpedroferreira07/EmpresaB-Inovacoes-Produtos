# Projeto Final IbmecJr x Visagio

## Intelligent Team: Copiloto de Operações de Campo

> Este repositório é um **fork** de [eliziarioo/EmpresaB-Inovacoes-Produtos](https://github.com/eliziarioo/EmpresaB-Inovacoes-Produtos), projeto em grupo do Processo Seletivo 26.2 da **Ibmec Jr Soluções**, em parceria com a **Visagio**. O histórico de commits e o crédito de cada pessoa foram mantidos.

Protótipo de um copiloto que recomenda equipes habilitadas para cada ordem de serviço e apoia o técnico em campo, com três perfis: **gestor**, **técnico** e **administrador**. Apresentado em 29/10/2026.

## Links

- Site de apresentação: https://jpedroferreira07.github.io/EmpresaB-Inovacoes-Produtos/
- Portfólio: https://jpedroferreira07.github.io/portfolio/
- Vídeo de apresentação: [assistir (32 s)](apresentacao/video-apresentacao.mp4)
- Repositório original da equipe: https://github.com/eliziarioo/EmpresaB-Inovacoes-Produtos

[![Vídeo de apresentação do Intelligent Team: clique para assistir](apresentacao/02-painel-gestor.jpg)](apresentacao/video-apresentacao.mp4)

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
| João Pedro Ferreira | Parte A (administrador): base, login, rotas, painel e integração da API com as três partes |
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

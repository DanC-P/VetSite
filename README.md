# VetSite

Catálogo online para pet shop, com vitrine pública, pedido pelo WhatsApp e painel para gerenciar produtos, categorias e dados da loja.

> **Situação do projeto:** peça de portfólio acadêmico, mantida para demonstração do código. Não atende uma loja real, os produtos são fictícios e não há pagamentos. Para ver o sistema funcionando, siga [Executar localmente](#executar-localmente).

![Página inicial do VetSite](docs/imagens/home.png)

## O que o sistema faz

**Vitrine**

- Mostra na página inicial os produtos em destaque, ativos e com estoque.
- Permite buscar por nome, filtrar por categoria, estoque e destaque, e ordenar por preço.
- Calcula o percentual de desconto quando há preço anterior.
- Abre o WhatsApp com uma mensagem que já inclui o nome do produto.
- Tem um formulário de contato que envia e-mail pelo Resend, desde que uma chave seja configurada.

**Painel**

- Resume o inventário: total de produtos, valor em estoque e itens com estoque baixo ou zerado.
- Cadastra, edita e exclui produtos, com imagem, e categorias, com ícone.
- Altera título, logo, WhatsApp, mensagem padrão e e-mail exibidos no site.

| Catálogo | Painel |
| --- | --- |
| ![Catálogo com filtros](docs/imagens/catalogo.png) | ![Resumo do painel](docs/imagens/painel.png) |

*Imagens feitas com produtos fictícios.*

## Tecnologias

| Camada | Tecnologia | Uso no projeto |
| --- | --- | --- |
| Interface | React 19 e React Router 7 | Páginas, componentes e navegação |
| Estilo | Tailwind CSS 3.4 e Lucide | Layout responsivo e ícones |
| API | Django 5.2 e Django REST Framework 3.17 | Regras, autenticação por sessão e endpoints |
| Banco | SQLite ou PostgreSQL | SQLite por padrão; PostgreSQL quando existe `DATABASE_URL` |
| Produção | Docker, Gunicorn e WhiteNoise | Build, servidor da aplicação e arquivos estáticos |

## Como funciona

O Django entrega a API e também o React já compilado. Por isso, em produção, a interface e a API ficam no mesmo endereço.

```mermaid
flowchart LR
    N[Navegador] -->|páginas| D[Django]
    D -->|build do React| N
    N -->|/api/| R[Django REST Framework]
    R --> B[(SQLite ou PostgreSQL)]
    R -->|formulário de contato| E[Resend]
    N -->|pedido| W[WhatsApp]
```

## Executar localmente

Requisitos: Git e Python 3.11, a mesma versão usada no Dockerfile. O Node.js só é necessário para alterar a interface.

```bash
git clone https://github.com/DanC-P/VetSite.git
cd VetSite
python -m venv venv
source venv/Scripts/activate   # Git Bash no Windows
# source venv/bin/activate     # Linux ou macOS
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Abra `http://127.0.0.1:8000`. O painel fica em `/login`, com o usuário criado acima. O banco começa vazio, então cadastre primeiro uma categoria e depois um produto.

Para enviar mensagens pelo formulário, crie um arquivo `.env` na raiz:

```env
RESEND_API_KEY=sua_chave
```

Depois de alterar o React, gere o build novamente:

```bash
cd frontend/vetsite_frontend
npm install --legacy-peer-deps
npm run build
```

## Estrutura

```text
VetSite/                     configurações e rotas principais do Django
VetSiteApp/                  modelos, serializers, views e rotas da API
frontend/vetsite_frontend/   aplicação React
Dockerfile, start.sh         build e inicialização em produção
```

## Desafios técnicos

- **CSRF e sessão entre React e Django.** Foi a parte mais difícil da publicação. A solução combina o cookie `csrftoken`, o cabeçalho `X-CSRFToken` e a origem de produção em `CSRF_TRUSTED_ORIGINS`.
- **Dados perdidos na hospedagem.** O SQLite ficava no disco temporário do serviço e se perdia nos reinícios. O projeto passou a usar o PostgreSQL do Railway em produção, sem deixar de funcionar com SQLite no computador local.
- **Identidade configurável.** Título e logo vêm do banco e chegam aos componentes por um contexto do React. Sem título cadastrado, a interface usa "VetSite".

## Limitações conhecidas

O projeto foi concluído como demonstração e não está pronto para uma loja real. Permissões, configurações de segurança e armazenamento de imagens ainda precisam de ajustes. A lista completa está na [documentação técnica](DOCUMENTACAO.md#7-limitações-e-próximos-passos).

## Autor

**Daniel S. Costa**, estudante de Ciência da Computação.
[GitHub](https://github.com/DanC-P) · [LinkedIn](https://linkedin.com/in/daniel-costa-0525482aa/)

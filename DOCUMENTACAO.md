# Documentação técnica do VetSite

Este documento explica como o VetSite funciona por dentro. Para uma apresentação rápida, veja o [README](README.md).

Ele descreve o commit `401499e`, de 4 de maio de 2026. O projeto é uma peça de portfólio, sem uso real; as seções sobre produção descrevem como a publicação foi preparada. O site não está mais no ar, segundo o autor.

Cada informação tem uma destas origens:

- **Confirmado:** está no código ou foi observado ao executar o projeto. É o padrão deste documento.
- **Relato do autor:** lembrado por Daniel e não comprovado só pelo código.
- **Em aberto:** ainda não foi esclarecido.

## 1. Arquitetura

O Django tem dois papéis: responde à API em `/api/` e entrega o React compilado para as páginas do site.

```mermaid
flowchart TD
    A[Requisição] --> B{VetSite/urls.py}
    B -->|/admin/| C[Admin do Django]
    B -->|/api/| D[VetSiteApp: API]
    B -->|/api-auth/| E[Login do DRF]
    B -->|/media/| F[Imagens enviadas]
    B -->|qualquer outro caminho| G[index.html do React]
    D --> H[(Banco)]
    G --> I[React Router escolhe a página]
```

A rota que entrega o React aceita qualquer caminho, por isso precisa ser a última. Se viesse antes, responderia no lugar da API.

**Por que assim?** Com interface e API no mesmo endereço, o navegador envia os cookies de sessão sem depender de CORS. O custo é que cada alteração no React exige um novo build.

| Caminho | Responsabilidade |
| --- | --- |
| `VetSite/settings.py` | Banco, segurança, arquivos estáticos e e-mail |
| `VetSite/urls.py` | Rotas principais |
| `VetSiteApp/models.py` | Tabelas do banco |
| `VetSiteApp/serializers.py` | Conversão e validação entre modelos e JSON |
| `VetSiteApp/views.py` | Endpoints e permissões |
| `frontend/vetsite_frontend/src/pages/` | Uma página por arquivo |
| `frontend/vetsite_frontend/src/components/` | Partes reutilizáveis da interface |
| `frontend/vetsite_frontend/src/context/` | Configuração compartilhada do site |

## 2. Dados

```mermaid
erDiagram
    CATEGORY ||--o{ PRODUCT : agrupa
    CATEGORY {
        string name
        slug slug
        string icon_name
    }
    PRODUCT {
        string title
        slug slug
        text description
        decimal price
        decimal old_price
        int stock_quantity
        image image
        datetime created_at
        bool is_active
        bool is_featured
    }
    CONFIGURATIONSITE {
        string title_site
        image logo
        string whatsapp_number
        string default_message
        email email_contact
    }
```

- **Excluir uma categoria exclui todos os produtos dela**, porque a relação usa `on_delete=CASCADE`.
- `price` e `old_price` vão até 9.999,99. A API aceita preço negativo no cadastro.
- `icon_name` guarda só o nome do ícone, como `Dog`. O React transforma o nome em componente e usa uma pata quando não o reconhece.
- `slug` existe nos modelos, mas a interface não o preenche nem o utiliza.
- Nada impede vários registros em `ConfigurationSite`. O React usa o primeiro da lista.

As migrações mostram a evolução: a categoria tinha uma imagem de capa, trocada por um ícone, e existia um modelo `Banner`, removido depois.

### Escolha do banco

O SQLite é o padrão. Quando existe a variável `DATABASE_URL`, o `dj-database-url` substitui a configuração. As migrações, o login, a leitura e a edição de produtos foram testados com SQLite. Com PostgreSQL 16, foram testados as migrações, o login e a leitura.

**Relato do autor:** o projeto começou com SQLite em produção, os dados se perdiam nos reinícios da hospedagem e isso motivou a troca pelo PostgreSQL do Railway. O relato é compatível com a documentação: o disco de um serviço no Railway é temporário, salvo quando há um volume [1], e o PostgreSQL da plataforma fornece `DATABASE_URL` [2].

## 3. API

| Rota | Métodos | Quem pode usar |
| --- | --- | --- |
| `/api/products/` | GET, POST | Leitura pública; escrita com login |
| `/api/products/{id}/` | GET, PUT, PATCH, DELETE | Leitura pública; escrita com login |
| `/api/categories/` e `/{id}/` | Os mesmos | Leitura pública; escrita com login |
| `/api/configuration/` e `/{id}/` | Os mesmos | Leitura pública; escrita com login |
| `/api/csrf_cookie/` | GET | Público |
| `/api/send_contact/` | POST | Público |
| `/api-auth/login/` | GET, POST | Público |

As três primeiras usam `ModelViewSet`, que já traz listar, consultar, criar, atualizar e excluir [3]. O `SimpleRouter` gera as URLs, o que evita escrever uma view para cada operação.

**Produtos na página inicial.** `/api/products/?home=true` devolve só os produtos em destaque, ativos e com estoque. O código verifica apenas se o parâmetro tem algum valor, então `?home=false` também ativa o filtro.

**Categoria do produto.** A resposta traz a categoria completa em `fr_group`. Para gravar, envia-se só o identificador em `fr_group_id`. Assim, a interface recebe o nome da categoria sem fazer outra requisição.

## 4. Autenticação e CSRF

O login usa a sessão do Django: depois de validar a senha, o servidor envia o cookie `sessionid`. Como o navegador anexa esse cookie automaticamente, outro site poderia tentar disparar uma ação em nome do usuário. O token CSRF impede isso, porque o outro site não consegue lê-lo.

```mermaid
sequenceDiagram
    participant R as React
    participant D as Django
    R->>D: GET /api-auth/login/
    D-->>R: cookie csrftoken
    R->>D: POST /api-auth/login/ com X-CSRFToken
    D-->>R: cookie sessionid e novo csrftoken
    R->>D: POST /api/products/ com sessão e X-CSRFToken
    D-->>R: 201 criado
```

1. `Login.jsx` acessa a página de login do DRF, que envia o cookie `csrftoken`.
2. O React lê esse cookie. Por isso `CSRF_COOKIE_HTTPONLY` é `False`.
3. O token volta no cabeçalho `X-CSRFToken`, como orienta o Django [4].
4. O Django também confere a origem, e por isso o endereço de produção está em `CSRF_TRUSTED_ORIGINS`.

O comentário de `Login.jsx` diz que o cookie vem de `/api/products/`. No teste, essa rota não o enviou: quem envia é `/api-auth/login/`. A rota `/api/csrf_cookie/` também funciona, mas a interface não a utiliza.

**Relato do autor:** o CSRF em produção foi a maior dificuldade do projeto. O histórico mostra vários ajustes nessas configurações entre 10 de março e 30 de abril de 2026.

### Permissões

A API usa `IsAuthenticatedOrReadOnly`: visitantes leem e **qualquer usuário autenticado escreve** [5]. O teste confirmou que uma conta sem perfil de administrador consegue criar categorias. O projeto não tem cadastro público de contas, então hoje isso depende de quem recebe um usuário.

No React, `PrivateRoute` confere apenas `isLoggedIn` no `localStorage`. Isso organiza a navegação, mas não é uma barreira de segurança, porque o visitante pode alterar esse valor. A proteção real está na API.

## 5. Interface

| Endereço | Página | Função |
| --- | --- | --- |
| `/` | `Home` | Destaques e categorias |
| `/produtos` | `Products` | Catálogo com filtros |
| `/sobre` | `AboutUs` | Sobre o desenvolvedor |
| `/contato` | `Contact` | WhatsApp, e-mail e formulário |
| `/login` | `Login` | Acesso ao painel |
| `/dashboard/overview` | `AdminOverview` | Resumo do inventário |
| `/dashboard/reg_produtos` | `AdminProduct` | Produtos |
| `/dashboard/reg_categorias` | `AdminCategory` | Categorias |
| `/dashboard/config_site` | `AdminConfigSite` | Dados da loja |

**Configuração compartilhada.** `ConfigContext` busca `/api/configuration/` ao abrir o site e repete a cada 60 segundos. Navbar, rodapé e páginas usam o mesmo resultado, sem repetir a requisição.

**Título padrão.** Quando `title_site` está vazio, a aba do navegador, a Navbar, o rodapé e a barra lateral do painel mostram "VetSite". A regra está no React, em expressões como `config?.title_site || "VetSite"`, e não no banco.

**Atualização dos dados.** Home e catálogo consultam a API a cada 30 segundos. Eles só trocam o estado quando a resposta muda, para evitar renderizações desnecessárias.

**Filtros.** O catálogo carrega todos os produtos e filtra no navegador. É simples e adequado para poucos itens. Com um catálogo grande, seria melhor filtrar e paginar na API.

**Pedido.** O botão monta um endereço do WhatsApp com a mensagem padrão e o nome do produto. O sistema não registra pedidos nem baixa o estoque.

**Contato.** A API exige nome, e-mail, assunto e mensagem, e envia o texto pelo Resend com o e-mail do visitante em `reply_to`.

## 6. Configuração e implantação

| Variável | Obrigatória? | Função |
| --- | --- | --- |
| `DATABASE_URL` | Não | Banco externo. Sem ela, usa SQLite |
| `RESEND_API_KEY` | Só para o formulário | Acesso ao Resend |
| `PORT` | Em produção | Porta usada pelo Gunicorn em `start.sh` |

O `Dockerfile` tem duas etapas:

1. O Node.js 20 instala as dependências e compila o React.
2. O Python 3.11 instala o backend e recebe o build pronto. O Node.js não vai para a imagem final.

Ao iniciar, `start.sh` aplica as migrações, reúne os arquivos estáticos e abre o Gunicorn. O Railway usa o `Dockerfile` automaticamente quando ele existe no repositório [1].

**Desenvolvimento do React.** As chamadas usam caminhos relativos, como `/api/products/`, e não há proxy configurado. Com `npm start`, na porta 3000, elas não chegam ao Django da porta 8000. No estado atual, o caminho que funciona é gerar o build e abrir o site pelo Django.

**Não testado:** a construção da imagem Docker, o envio real pelo Resend e a publicação no Railway, que está desativada. As etapas de build e o `start.sh` foram executados separadamente, sem Docker.

## 7. Limitações e próximos passos

### Corrigir antes de uma nova publicação: segurança

| Situação atual | Correção sugerida |
| --- | --- |
| `SECRET_KEY` fixa no `settings.py` | Gerar outra e ler de variável de ambiente [6] |
| `DEBUG = True` e `ALLOWED_HOSTS = ['*']` | Definir por ambiente, com `DEBUG` desligado em produção [6] |
| Cookies aceitos sem HTTPS | Ativar `CSRF_COOKIE_SECURE` e `SESSION_COOKIE_SECURE` em produção [6] |
| Qualquer conta autenticada altera dados | Exigir `is_staff` para escrita [5] |
| Erros do contato expõem detalhes internos | Registrar no servidor e devolver mensagem genérica |
| Formulário sem limite de envios | Aplicar limite de requisições |

**Atenção à ordem:** desligar `DEBUG` também desliga a rota `/media/`, que só existe no modo de depuração [7]. As imagens sumiriam. É preciso resolver o armazenamento delas antes.

### Imagens enviadas

As imagens ficam em `media/`, no disco do serviço. O PostgreSQL guarda apenas o caminho do arquivo. Portanto, a troca de banco não resolve a perda das imagens. As opções são um volume no Railway ou um armazenamento externo. O WhiteNoise não é adequado para arquivos enviados por usuários [8].

### Defeitos encontrados

| Defeito | Causa |
| --- | --- |
| Escolher "Todas" ou "Limpar Filtros" esvazia o catálogo | O filtro compara com `"todos"`, mas esses controles enviam `"Todos"` |
| Senha errada também abre o painel | O login inválido responde com status 200, que o React trata como sucesso. A API continua recusando gravações |
| Editar um produto pode trocar a imagem de outro | Ao escolher uma imagem e voltar para a lista sem salvar, `imageFile` continua guardado e é enviado na próxima edição |
| Contagem de produtos por categoria não aparece | `product_count` é calculado na view, mas falta no `CategorySerializer` |
| Título alterado demora até 60 segundos para aparecer | `AdminConfigSite` chama `fetchConfig`, que o contexto não fornece |
| E-mail do painel não muda o destino do formulário | O destinatário está fixo em `send_contact` |
| Alterações rápidas podem falhar sem aviso | `handleQuickUpdate` não verifica o status da resposta |
| Alerta de estoque não abre o produto escolhido | O link envia `?id=`, mas a página de produtos não lê esse valor |
| Configuração sem título (`NULL`) quebra a listagem no admin | `__str__` devolve `None` em vez de texto |
| Compressão do WhiteNoise não é aplicada | `STATICFILES_STORAGE` foi removida no Django 5.1 [9]. O formato atual é `STORAGES` [8] |
| O painel não tem opção de sair | Não há botão nem chamada de logout |
| O teste automatizado falha | `App.test.js` ainda é o exemplo do Create React App |

Ao corrigir o destinatário do e-mail, considere que o remetente de teste `resend.dev` só envia para o endereço da própria conta Resend. Outros destinos exigem um domínio verificado [10].

### Organização

- Remover importações e trechos não utilizados em `views.py` e `settings.py`.
- Reunir a função `getCookie`, hoje repetida em três páginas.
- Avaliar a migração do Create React App, descontinuado, para uma ferramenta como o Vite [11].
- Adicionar testes para login, permissões e filtros.

### Em aberto

- **`frontend/package.json`.** Declara React 18, mas não há código nessa pasta, e o Dockerfile não o utiliza. Parece sobra de uma tentativa de publicação. Confirmar antes de remover.
- **`Procfile` e `runtime.txt`.** O Dockerfile não os utiliza. O `runtime.txt` pede Python 3.14.3, enquanto a imagem usa 3.11.
- **Imagens em `category/` e `products/`, na raiz.** Nenhuma configuração atual aponta para elas, já que os envios vão para `media/`.

## 8. Fontes consultadas

Consultadas em 30 de dezembro de 2026.

1. [Railway: Services](https://docs.railway.com/services): disco temporário e uso automático do Dockerfile.
2. [Railway: PostgreSQL](https://docs.railway.com/databases/postgresql): variável `DATABASE_URL`.
3. [Django REST Framework: ViewSets](https://www.django-rest-framework.org/api-guide/viewsets/): ações do `ModelViewSet`.
4. [Django: proteção CSRF](https://docs.djangoproject.com/en/6.1/howto/csrf/): cookie e cabeçalho em requisições AJAX.
5. [Django REST Framework: Permissions](https://www.django-rest-framework.org/api-guide/permissions/): `IsAuthenticatedOrReadOnly` e `IsAdminUser`.
6. [Django: checklist de implantação](https://docs.djangoproject.com/en/6.1/howto/deployment/checklist/): chave, depuração, hosts e cookies.
7. [Django: arquivos estáticos e de mídia](https://docs.djangoproject.com/en/5.1/howto/static-files/): `static()` só funciona em depuração.
8. [WhiteNoise com Django](https://whitenoise.readthedocs.io/en/stable/django.html): `STORAGES` e arquivos de mídia.
9. [Notas da versão Django 5.1](https://docs.djangoproject.com/en/5.1/releases/5.1/): remoção de `STATICFILES_STORAGE`.
10. [Resend: erro 403 com resend.dev](https://resend.com/docs/knowledge-base/403-error-resend-dev-domain): limite do domínio de teste.
11. [React: fim do Create React App](https://react.dev/blog/2025/02/14/sunsetting-create-react-app): descontinuação e alternativas.

O projeto usa Django 5.2. As fontes 4 e 6 são da versão 6.1, e as fontes 7 e 9, da 5.1.

# Zynk

Rede social feita com **HTML, CSS e JavaScript puro** (sem frameworks), que consome uma API REST de posts, comentários e curtidas. Projeto da disciplina de Programação para Web 1 do IFSP, campus São Carlos.

<!-- Adicione um print do feed em docs/feed.png e descomente a linha abaixo -->
<!-- ![Feed do Zynk](docs/feed.png) -->

## Funcionalidades

**Conta**
- Cadastro de usuário com nome, e-mail, senha e foto de perfil (link)
- Login com autenticação por token JWT
- Sessão com validade de 5 minutos: ao expirar, o usuário é avisado e levado de volta ao login
- Sair da conta, com a sessão sincronizada entre abas abertas

**Feed**
- Posts do mais recente para o mais antigo, com foto e nome do autor
- Publicar post com texto e, opcionalmente, imagem por link
- Editar e excluir os próprios posts (a exclusão pede confirmação em um modal)
- Curtir e descurtir
- Comentar, editar e excluir os próprios comentários
- Filtros no card de perfil: **Início**, **Curtidas** e **Comentários**
- Estado vazio quando não há posts

**Interface**
- Card de perfil fixo na rolagem, com foto, nome, e-mail e estatísticas (publicações e curtidas recebidas)
- Coluna lateral com **posts em destaque**, **atividade recente** nos seus posts e **pessoas**
- Layout responsivo (desktop, tablet e celular)
- Ícones desenhados em CSS com `mask-image`

## Tecnologias

- **HTML5** e **CSS3** (Grid, Flexbox, media queries)
- **JavaScript** (ES6+): `fetch`, `async/await`, módulos ES, manipulação do DOM, `localStorage`
- **JWT**: decodificação do token no cliente para obter o id do usuário e conferir a validade
- [Lucide](https://lucide.dev) para os ícones da coluna lateral (via CDN)

## ▶️ Como executar

1. Clone o repositório:

   ```bash
   git clone https://github.com/arturokumura/Social-Network.git
   ```

2. Abra a pasta `Social-Network` no VS Code e execute o `index.html` com a extensão **Live Server** (ou outro servidor local).
3. Faça login com uma conta cadastrada na API.

> É necessária conexão com a internet, pois os dados vêm da API.

**Python**
```bash
python -m http.server 5500
```
Depois acesse `http://localhost:5500/html/login.html`.

É necessária conexão com a internet, porque a API e a biblioteca de ícones são carregadas pela rede.

## Estrutura

```
├── css/
│   ├── index.css          # feed
│   ├── asideData.css      # coluna lateral e layout
│   ├── login.css          # login e cadastro
│   └── sucessScreen.css   # tela de conta criada
├── html/
│   ├── login.html
│   ├── signUpPage.html
│   ├── sucessScreen.html
│   └── index.html         # feed
├── images/
└── js/
    ├── auth.js            # login, cadastro, logout e verificação do token
    ├── protect.js         # protege o feed contra acesso sem sessão válida
    ├── posts.js           # feed, curtidas, comentários e perfil
    ├── asideData.js       # destaques, atividade recente e pessoas
    └── login.js
```

## API

O backend é um webservice fornecido pelo professor e **não faz parte deste repositório**. Base: `https://ifsp.trojahn.uk/redesocial`. As rotas protegidas recebem o cabeçalho `Authorization: Bearer <token>`.

| Recurso | Operações usadas |
|---|---|
| `/usuarios/` | cadastrar (`POST`), listar (`GET`) |
| `/usuarios/login` | entrar (`POST`) |
| `/posts/` | listar (`GET`), publicar (`POST`) |
| `/posts/{id}` | editar (`PUT`), excluir (`DELETE`) |
| `/posts/{id}/likes` | curtir e descurtir (`POST`) |
| `/posts/{id}/comentarios` | comentar (`POST`) |
| `/comentarios/{id}` | editar (`PUT`), excluir (`DELETE`) |

## Decisões técnicas

- **Sem frameworks e sem build:** só arquivos estáticos, servidos como estão.
- **Textos do usuário sempre via `textContent`**, para evitar injeção de HTML.
- **Redesenho completo do feed** (`get_posts`) após cada ação que altera dados, mantendo a tela sempre igual ao servidor.
- **Verificação do token antes das ações** e redirecionamento ao login quando a sessão expira.

## Possíveis melhorias

- Paginação do feed
- Atualização dos cards laterais sem recarregar a página
- Modo escuro
- Testes automatizados

## 👥 Desenvolvedores

- João Vitor Garcia ([@Jotebs](https://github.com/Jotebs))
- Artur Okumura ([@arturokumura](https://github.com/arturokumura))

## 📄 Licença

Projeto desenvolvido para fins acadêmicos.

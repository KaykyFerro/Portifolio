# Portfólio de Kayky Vinícius Rodrigues Ferro

Portfólio pessoal de projetos de software, produto e experimentos com tecnologia. O site é uma página estática publicada pelo **GitHub Pages**, feita com HTML, CSS e JavaScript, sem framework ou processo de build.

- **Site:** https://kaykyferro.github.io/Portifolio/
- **Repositório:** https://github.com/KaykyFerro/Portifolio
- **Publicação:** GitHub Pages, branch `main`, workflow em `.github/workflows/static.yml`

## O que o site apresenta

A página reúne as seções **Sobre**, **Projetos**, **Stack**, **Formação** e **Contato**, com navegação por âncoras.

### Projetos em destaque

| Projeto | Área | O que está documentado |
|---|---|---|
| [The Bullshit Bureau](https://kaykyferro.github.io/The-Bullshit-Bureau/) | Jornalismo digital | Portal estático de notícias e análises com conteúdo gerenciado pelo Pages CMS e aplicativo Capacitor para Android/iOS. |
| FinanceFlow | Sistema financeiro | Aplicação com API ASP.NET Core, PostgreSQL e interface web. A demonstração está marcada no próprio portfólio como temporariamente indisponível. |
| [MORFY 3D](https://morfy3d.com.br/) | Catálogo / impressão 3D | Vitrine estática com catálogo, filtros, galeria de imagens e encaminhamento para anúncios de marketplace. |
| [ScreenFlow](https://github.com/KaykyFerro/ScreenFlow) | Aplicativo desktop | Compartilhamento remoto de tela, câmera e áudio, chat/voz em rede e servidor de retransmissão. O download do instalador Windows é direto. |
| [DECKRA](https://morfy3d.com.br/deckra) | Hardware / software | Ecossistema de controladores e software Windows para controle de áudio, aplicativos e atalhos. |

O texto de cada cartão descreve o estado apresentado no portfólio. Um link para o repositório ou para a página do produto não significa, por si só, que toda demonstração esteja disponível.

## Interface e comportamento

- Layout responsivo para desktop e dispositivos móveis.
- Tipografia Inter e Space Grotesk carregadas do Google Fonts.
- Tema claro/escuro, com preferência salva em `localStorage` e suporte ao tema do sistema.
- Menu móvel e navegação que destaca a seção visível.
- Animações de entrada com `IntersectionObserver`, respeitando `prefers-reduced-motion`.
- Efeitos sutis de interação nos cartões dos projetos.
- Links para GitHub, LinkedIn, e-mail e WhatsApp.
- Formulário de contato enviado pelo serviço FormSubmit (endpoint AJAX).

## Tecnologias

| Tecnologia | Uso |
|---|---|
| HTML5 | Estrutura e conteúdo da página |
| CSS3 | Layout, identidade visual, responsividade e temas |
| JavaScript puro | Menu, navegação, tema, animações e formulário |
| GitHub Pages | Hospedagem estática e publicação |
| GitHub Actions | Workflow de publicação do site |

Não há dependências npm, framework de frontend ou etapa de compilação no fluxo atual.

## Estrutura do repositório

```text
Portifolio/
├── .github/
│   └── workflows/
│       └── static.yml       # Publicação pelo GitHub Pages
├── assets/
│   └── foto-perfil.svg      # Ilustração usada no cartão de perfil
├── Foto_Kayky.png           # Foto do repositório
├── Logotipo Kayky.png       # Logotipo
├── index.html               # Página única e seções do portfólio
├── script.js                # Interações da interface
├── style.css                # Estilos e responsividade
└── README.md
```

## Executar localmente

Não é necessário instalar pacotes. Na raiz do repositório, execute um servidor HTTP simples:

**Python**
```bash
python -m http.server 8000
```

**Node.js (sem dependências adicionais)**
```bash
npx serve .
```

Depois abra http://localhost:8000 (Python) ou o endereço informado pelo servidor.

Abrir o `index.html` diretamente também pode funcionar, mas um servidor local reproduz melhor o comportamento de um site publicado.

## Publicação

O workflow `.github/workflows/static.yml` publica os arquivos estáticos no GitHub Pages. As alterações na branch configurada disparam a publicação automaticamente.

Para verificar o estado, abra **Actions** no GitHub e consulte a execução mais recente do workflow. Não é necessário executar build local nem configurar variáveis para o site estático.

## Contato e links

- GitHub: https://github.com/kaykyferro
- LinkedIn: https://linkedin.com/in/kayky-vinícius-rodrigues-ferro-629378222/
- E-mail: kaykyferro13@gmail.com

O formulário usa o endpoint AJAX do FormSubmit configurado em `index.html`. O serviço pode exigir confirmação inicial do endereço de destino antes de encaminhar mensagens.

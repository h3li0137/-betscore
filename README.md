# BetScore

Plataforma web de previsões esportivas com odds reais obtidas via API-Football. O projeto reúne um dashboard com jogos ao vivo, notícias do mundo do futebol e um gerador de bilhetes com cálculo automático.

Projeto de estudos e portfólio, desenvolvido para praticar desenvolvimento web e consumo de APIs externas.

## Funcionalidades

- Dashboard com jogos ao vivo
- Odds reais consultadas via API-Football
- Notícias esportivas
- Gerador de bilhetes com cálculo automático das odds combinadas

## Tecnologias

- HTML
- CSS
- JavaScript
- API-Football (fonte externa de dados e odds, na página de previsões)
- API pública da ESPN (notícias e jogos em destaque)

## Estrutura do projeto

```
├── README.md
└── betsocer project/
    ├── main.html      # Página principal / dashboard de notícias
    ├── jogos.html     # Listagem de jogos em destaque
    ├── previsoes.html # Previsões e gerador de bilhetes
    └── README.txt
```

## Como executar localmente

Como o projeto é composto por páginas HTML, basta clonar o repositório e abrir a página principal no navegador:

```bash
git clone https://github.com/h3li0137/-betscore.git
```

Depois, abra o arquivo `betsocer project/main.html` no seu navegador. Se preferir, sirva a pasta com um servidor local simples, por exemplo:

```bash
cd "-betscore/betsocer project"
python -m http.server 8000
```

E acesse `http://localhost:8000/main.html`.

## Configuração da API

As odds são obtidas da API-Football, que exige uma chave de acesso própria. No código, a chave está apenas como placeholder (`SUA_CHAVE_AQUI`, em `previsoes.html`); sem uma chave válida, a página de previsões exibe jogos demonstrativos. Para uso local, substitua o placeholder pela sua chave e **nunca commite chaves ou segredos** no repositório. O arquivo `.gitignore` do projeto já ajuda a evitar o envio acidental de arquivos locais.

## Qualidade e acessibilidade

As páginas usam HTML semântico (`header`, `nav`, `main` e, onde aplicável, `article`, `section` e `aside`), idioma `pt-BR`, títulos e descrições próprios por página, textos alternativos nas imagens, rótulos acessíveis nos controles e foco visível para navegação por teclado.

## Aprendizados

- Consumo de APIs externas com `fetch` e tratamento de erros, incluindo exibição de dados demonstrativos quando a API não está disponível
- Manipulação do DOM para montar listas, carrossel e bilhete de forma dinâmica
- Cálculo de odds combinadas e do retorno estimado a partir das seleções do usuário

## Próximos passos

- Renomear a pasta `betsocer project` e o repositório para nomes sem espaços e mais descritivos
- Adicionar capturas de tela das páginas neste README
- Separar CSS e JavaScript em arquivos próprios, reaproveitando o cabeçalho e o menu entre as páginas
- Atualizar a temporada consultada na API-Football conforme o calendário das ligas

## Status

Projeto em desenvolvimento, mantido para fins de estudo e portfólio. Apostas envolvem risco financeiro; o conteúdo aqui é apenas tecnológico e educacional.

## Autor

Helio — estudante de Análise e Desenvolvimento de Sistemas (ADS), em busca de oportunidades júnior em tecnologia.

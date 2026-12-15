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
- API-Football (fonte externa de dados e odds)

## Estrutura do projeto

```
├── README.md
└── betsocer project/
    ├── main.html      # Página principal / dashboard
    ├── jogos.html     # Listagem de jogos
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

As odds são obtidas da API-Football, que exige uma chave de acesso própria. Configure a sua chave em um arquivo de ambiente local e **nunca commite chaves ou segredos** no repositório. O arquivo `.gitignore` do projeto já ajuda a evitar o envio acidental de arquivos locais.

## Status

Projeto em desenvolvimento, mantido para fins de estudo e portfólio. Apostas envolvem risco financeiro; o conteúdo aqui é apenas tecnológico e educacional.

## Autor

Helio — estudante de Análise e Desenvolvimento de Sistemas (ADS), em busca de oportunidades júnior em tecnologia.

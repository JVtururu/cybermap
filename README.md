# Cybermap | Totem Digital

Aplicação web interativa para orientar visitantes pela planta baixa da escola. O sistema apresenta as salas e as estações do evento de apresentação de trabalhos em uma interface otimizada para uso em tablets e totens digitais.

## Visão geral

O Cybermap combina um frontend leve e um servidor Node.js para disponibilizar o mapa clicável em uma rede local. Ao selecionar uma sala ou estação, o visitante pode consultar as informações disponíveis no mapa sem precisar de um computador convencional.

## Acesso online

A versão publicada do sistema está disponível em:

[http://cybermap-32m3.onrender.com/](http://cybermap-32m3.onrender.com/)

## Tecnologias

- **HTML, CSS e JavaScript** — interface do mapa interativo
- **Node.js** — ambiente de execução do servidor
- **Express** — distribuição dos arquivos do frontend
- **JSON** — armazenamento dos dados das salas

## Como executar

### Pré-requisitos

- Node.js instalado
- npm instalado (incluído na instalação do Node.js)

### Instalação e inicialização

No terminal, a partir da raiz do projeto, execute:

```bash
cd backend
npm install
npm start
```

Depois, abra [http://localhost:3000](http://localhost:3000) no navegador. Para encerrar o servidor, pressione `Ctrl+C` no terminal.

O servidor usa a variável de ambiente `PORT` quando definida; caso contrário, inicia na porta `3000`.

## Estrutura do projeto

```text
cybermap/
├── backend/
│   ├── package.json   # Dependências e comandos do servidor
│   └── server.js      # Servidor Express
└── frontend/
	├── index.html     # Página principal
	├── script.js      # Interações do mapa
	├── salas.json     # Dados das salas e estações
	└── style.css      # Estilos da interface
```

## Equipe

- João Victor
- Sérgio Emílio
- Luiza Rodrigues
- Rafael
- Charlie
- Thomas Edson
- Karoline
- João Lucas
- Luiz Daniel
- Robert

## Professor orientador

[Eduardo Hernandes](https://github.com/eduhernandes)

## Licença

Este projeto foi desenvolvido para fins educacionais e para uso no evento de apresentação de trabalhos.

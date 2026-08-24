# Netstok

Interface estática para inventário de ativos de redes de computadores.

## Propósito

O Netstok organiza informações de switches, roteadores, servidores e access points em uma experiência simples para equipes de infraestrutura. Esta entrega é um protótipo visual com dados fictícios, desenvolvido para avaliar organização, distribuição dos elementos e navegação entre telas.

## Telas

- **Visão geral:** indicadores, distribuição por categoria e alertas recentes.
- **Inventário:** tabela de ativos com filtros visuais, localização, responsável e status.
- **Detalhes do ativo:** ficha técnica e histórico de eventos de um equipamento.
- **Manutenção:** chamados, progresso dos atendimentos e datas previstas.

## Benchmarking

- **NetBox:** documentação e inventário de infraestrutura de rede.
- **Snipe-IT:** rastreamento de patrimônio, responsáveis e ciclo de vida.
- **GLPI:** inventário, chamados e manutenção.

O Netstok combina essas referências em um escopo inicial enxuto de quatro telas.

## Identidade

O nome remete a redes e ao controle de estoque de ativos. A logo em CSS usa uma forma de inventário conectada a pequenos nós, reforçando a ideia de equipamentos organizados dentro da rede. A paleta combina azul-marinho para confiança, azul para navegação e verde-água para disponibilidade.

## Como visualizar

Abra `index.html` em um navegador. A navegação entre as quatro telas funciona localmente, sem instalação de dependências ou servidor.

## Estrutura

```text
netsock/
├── index.html
├── inventario.html
├── detalhes.html
├── manutencao.html
├── style.css
└── README.md
```

## Próximos passos

A implementação futura pode incluir persistência, autenticação, filtros funcionais, integração com descoberta de rede e exportação de relatórios.

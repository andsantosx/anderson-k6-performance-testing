# Grafana K6 Performance Testing

## GitHub Actions

[![K6 Performance Testing](https://github.com/andsantosx/anderson-k6-performance-testing/actions/workflows/node.js.yml/badge.svg)](https://github.com/andsantosx/anderson-k6-performance-testing/actions/workflows/node.js.yml)

## API escolhida para a prova

`GET https://jsonplaceholder.typicode.com/posts`

API pública e gratuita da [JSONPlaceholder](https://jsonplaceholder.typicode.com), sem chave de acesso. Retorna uma lista de 100 posts em JSON, com status 200. O teste fica em `src/tests/Tests.spec.js`.

## Critérios da prova

- **Rampa com stages:** começa com 7 VUs, chega a no máximo 92 VUs e dura 3,5 minutos no total.
- **Thresholds:** 90% das respostas abaixo de 6800 ms (`p(90)<6800`) e menos de 25% das requisições com erro (`rate<0.25`).
- **Pipeline:** roda no GitHub Actions a cada push e pull request na `master`.

## Getting Started

In order to execute this project you must follow the steps below:

1. Install [Node JS](https://nodejs.org/) (version >= 22.x)
1. Install [Grafana K6](https://dl.k6.io/msi/k6-latest-amd64.msi)
1. Run `npm i --save-dev` to install all the project dependencies
1. Run `npm run ci` to execute the entire test suite

All execution reports can be found in `src/output`.
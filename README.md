# API Bancária

API REST de operações bancárias, com foco em integração, manipulação de JSON e regras de negócio: contas, transferências, Pix e trilha de auditoria.

![Status](https://img.shields.io/badge/status-em_desenvolvimento-yellow)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

> 🚧 **Em desenvolvimento.** O repositório está sendo estruturado — o código será publicado conforme os módulos ficarem prontos.

---

## Objetivo

Construir uma API que represente o núcleo transacional de um banco, exercitando as regras que tornam esse domínio diferente de um CRUD comum:

- Uma transferência precisa ser **atômica** — ou debita e credita, ou não acontece
- Saldo não pode ficar negativo sem limite autorizado
- Toda movimentação precisa ser **rastreável**, sem exceção

---

## Escopo planejado

### Contas

- Cadastro e consulta de contas
- Consulta de saldo
- Extrato com filtro por período

### Transferências

- Transferência entre contas da instituição
- Validação de saldo e de conta destino
- Operação atômica com rollback em caso de falha

### Pix

- Cadastro e consulta de chaves (CPF, e-mail, telefone, aleatória)
- Envio e recebimento por chave
- Devolução

### Auditoria

- Registro de toda operação com data, origem, destino e valor
- Consulta do histórico por conta
- Log imutável — registros não são alterados nem removidos

---

## Decisões de projeto

| Tema | Abordagem |
|---|---|
| Valores monetários | Inteiros em centavos, evitando erro de ponto flutuante |
| Idempotência | Chave de idempotência nas operações de transferência |
| Erros | Respostas padronizadas com código e mensagem |
| Auditoria | Append-only, sem update nem delete |

---

## Stack pretendida

`Node.js` · `Express` · `JSON`

---

## Roadmap

- [ ] Estrutura base do projeto e rotas
- [ ] Módulo de contas
- [ ] Módulo de transferências
- [ ] Módulo de Pix
- [ ] Trilha de auditoria
- [ ] Testes das regras de negócio
- [ ] Documentação dos endpoints

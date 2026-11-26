# Motor de Jogos de Paciência — Laboratórios de Informática II

[![Linguagem](https://img.shields.io/badge/Linguagem-C-00599C?style=for-the-badge&logo=c&logoColor=white)](https://en.cppreference.com/w/c)
[![Interface](https://img.shields.io/badge/Interface-Terminal%20%2F%20CLI-lightgrey?style=for-the-badge)](https://en.wikipedia.org/wiki/Command-line_interface)

---

## Sobre o Projeto

Motor de jogo em **C** desenvolvido no âmbito da unidade curricular de **Laboratórios de Informática II** (1º Ano, 2º Semestre — Universidade do Minho), capaz de interpretar uma Linguagem de Domínio Específico (DSL) em ficheiros ASCII (`.paciencia`) para carregar, validar e jogar múltiplas variantes de jogos de Paciência (como *Golf*, *Simple Simon*, *FreeCell* e *Klondike*).

---

## Principais Funcionalidades

* **Interpretador de DSL:** *Parser* dinâmico para leitura de baralhos, pilhas de cartas, regras de movimento (`MOV`) e movimentações automáticas (`AUTO`).
* **Gestão de Estado:** Execução de jogadas, histórico para *Undo* (anular jogada) e persistência de estado (*Save/Load*).
* **Validação de Regras:** Verificação estrita de naipes, cores, sequências ascendentes/descendentes e limites de capacidade das pilhas.
* **Interface em Terminal (CLI):** Camada de apresentação desacoplada da lógica de jogo.

---

## Engenharia de Software e Qualidade de Código

* **Arquitetura Modular:** Separação rigorosa entre a camada de lógica de jogo e a interface de utilizador.
* **Testes Unitários:** Suíte de testes implementada com a biblioteca `CUnit`.
* **Métricas de Qualidade (`pmccabe`):**
  * Complexidade ciclomática $\le 10$ por função.
  * Máximo de 15 instruções por função.
  * Ausência de variáveis globais.
  * Ausência de saltos não estruturados (`goto`, `break`, `continue`).

---

## Requisitos e Execução

### Pré-requisitos (Linux — Ubuntu / Debian)

```bash
sudo apt update
sudo apt install -y build-essential libcunit-dev
```

### Clonar o Repositório

```bash
git clone https://github.com/guitoni2007-ops/li2-paciencias-c.git
cd li2-paciencias-c
```

### Compilar e Executar por Fase

> **Nota:** Para jogar a versão final completa (interpretador DSL, *Save/Load*, *Undo* e testes `CUnit`), utiliza diretamente a **Fase 3**. As Fases 1 e 2 preservam o histórico evolutivo do desenvolvimento.

* **Fase 1 (Modelo de Cartas e Lógica Inicial):**
  ```bash
  cd 1fase_projetoLI2
  make
  ./golf
  ```

* **Fase 2 (Motor de Regras e Interface CLI):**
  ```bash
  cd 2fase_projetoLI2
  make
  ./simon
  ```

* **Fase 3 (Versão Final — Interpretador DSL, Save/Load e Testes CUnit):**
  ```bash
  cd 3fase_projetoLI2
  make
  ./jogo_paciencias
  ```

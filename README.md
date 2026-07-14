# 📚 Miniguia de Estudos — Fundamentos de Backend com Python

> Caderno Temático construído no **NotebookLM** como ferramenta de aprendizagem ativa.
> Tema: **Sistemas de tipos, validação e persistência no ecossistema FastAPI + Pydantic + SQLAlchemy.**

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.11x-009688?logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-v2-E92063?logo=pydantic&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0-D71F00)
![NotebookLM](https://img.shields.io/badge/NotebookLM-IA%20de%20Estudo-4285F4?logo=google&logoColor=white)

---

## 🎯 Contexto e Objetivos

Estou construindo uma API de aprovação de reembolsos (**Portal de Auditoria e Aprovações Internas**) com **FastAPI + SQLAlchemy 2.0 + Pydantic v2 + PostgreSQL**. Durante o desenvolvimento, percebi que eu usava essas ferramentas "de cor", mas sem entender os *porquês* por baixo: como o Python resolve tipos em runtime, por que o Pydantic v2 é tão mais rápido, e o que realmente acontece numa transação de banco.

Decidi então usar o NotebookLM para transformar a documentação oficial (que é densa e espalhada) em um **caderno de estudo consultável**, capaz de responder perguntas cruzando as três bibliotecas de uma vez.

**Objetivos de estudo deste caderno:**

1. Entender o **sistema de tipos do Python** (type hints, `typing`, PEP 484) e por que ele é a base de tudo no FastAPI.
2. Dominar o **Pydantic v2**: validação, coerção, serialização e as diferenças em relação à v1.
3. Compreender o **SQLAlchemy 2.0**: o padrão `Session`, o `Mapped[...]`, e o ciclo de vida de uma transação.
4. Conectar os três: **como o FastAPI usa type hints + Pydantic para validar requests e o SQLAlchemy para persistir**.
5. Fixar conceitos de **atomicidade e ACID** aplicados a fluxos de aprovação (commit/rollback).

---

## 🔎 Curadoria de Fontes

Fontes abertas selecionadas e adicionadas ao NotebookLM (todas em URL/texto/PDF público):

| # | Fonte | Tipo | Por que escolhi |
|---|-------|------|-----------------|
| 1 | [FastAPI — Tutorial User Guide](https://fastapi.tiangolo.com/tutorial/) | Docs (URL) | Base oficial; mostra a integração type hints → validação → resposta |
| 2 | [Pydantic v2 — Documentação oficial](https://docs.pydantic.dev/latest/) | Docs (URL) | Referência de validação, `model_config`, serialização e migração v1→v2 |
| 3 | [SQLAlchemy 2.0 — ORM Unified Tutorial](https://docs.sqlalchemy.org/en/20/tutorial/index.html) | Docs (URL) | Explica `Session`, transações e o novo estilo declarativo 2.0 |
| 4 | [Python Docs — `typing`](https://docs.python.org/3/library/typing.html) | Docs (URL) | Fundamento do sistema de tipos usado por Pydantic e FastAPI |
| 5 | [PEP 484 — Type Hints](https://peps.python.org/pep-0484/) | PEP (texto) | A "origem" oficial das anotações de tipo em Python |

> 💡 **Dica que usei:** o NotebookLM aceita URLs de site diretamente ("Website source"). Pra páginas de doc muito grandes, salvei como PDF (Ctrl+P → Salvar como PDF) e subi o arquivo, o que deixou a indexação mais estável.

---

## 🧪 Engenharia de Prompts e "Cicatrizes"

### Prompt 1 — Pergunta de base

**🎯 Objetivo:** entender a diferença entre v1 e v2 do Pydantic.

**Prompt:**
> "Qual a diferença entre Pydantic v1 e v2?"

**Resultado obtido:**
> As principais diferenças entre o Pydantic v1 e v2, conforme detalhado nos fontes fornecidos, residem na arquitetura central, performance e novas funcionalidades de validação. Pontos de destaque:
>
> - **Motor em Rust:** a lógica de validação central foi reescrita em Rust, tornando o Pydantic v2 uma das bibliotecas de validação mais rápidas para Python.
> - **Modos Strict e Lax:** no modo estrito os dados não são convertidos automaticamente (ex: `"1"` não vira `1`); no modo laxo o Pydantic coage os dados quando apropriado.
> - **Suporte expandido a tipos:** suporte nativo à validação de tipos da biblioteca padrão, como `dataclass` e `TypedDict`.
> - **Customização de serialização:** permite validadores e serializadores personalizados.
> - **Integração com JSON Schema:** os modelos emitem JSON Schema de forma mais eficiente.
> - **Mudanças na API:** novas funções como `model_dump()` para converter um modelo em dicionário.
>
> O guia oficial do FastAPI inclui uma seção para orientar a migração v1 → v2. A documentação de referência principal foca na versão **v2.13.4**.

**Cicatriz 🩹:** a pergunta aberta trouxe uma resposta boa, mas **em prosa e longa**. Como eu queria algo mais rastreável e comparável, refiz a pergunta pedindo tabela e citação de fonte (Prompt 2).

---

### Prompt 2 — Versão refinada (com escopo)

**Prompt:**
> "Com base **apenas** nas fontes, liste em tabela as principais mudanças do Pydantic **v1 para v2**, separando: (a) nome do recurso, (b) como era na v1, (c) como é na v2. Cite a fonte de cada linha."

**Resultado obtido:**

| Nome do Recurso | Como era na v1 | Como é na v2 | Fonte |
|-----------------|----------------|--------------|-------|
| Motor de Validação | Lógica baseada em Python | Reescrito em **Rust**, tornando-o um dos validadores mais rápidos para Python | ¹ |
| Modos de Validação | Validação padrão com coerção automática | Introduziu os modos **Strict** (sem conversão) e **Lax** (com coerção quando apropriado) | ¹ |
| Suporte a Tipos | Suporte mais limitado | Suporte nativo a tipos da biblioteca padrão, como `dataclass` e `TypedDict` | ¹ |
| Exportação de Dados | Métodos antigos (como `.dict()`) | Uso do método `model_dump()` para converter o modelo em dicionário | ² |
| Customização | Menor controle de processamento | Permite criar **validadores e serializadores personalizados** | ¹ |
| Integração de Schema | Funcionalidade básica | Modelos emitem **JSON Schema** nativamente para integração com outras ferramentas | — |

> Além dessas mudanças técnicas, os fontes indicam que o ecossistema (como o FastAPI) oferece guias específicos para a migração v1 → v2 devido à magnitude das atualizações. A documentação de referência foca na versão **v2.13.4**.

**Cicatriz 🩹:** pedir **formato de tabela + "cite a fonte de cada linha"** foi o divisor de águas: a resposta veio com **citações numeradas** (¹ ² …) e muito mais scannável. Detalhe honesto: a linha "Integração de Schema" veio **sem número de fonte**, o que me fez conferir manualmente na doc antes de confiar.

---

### Prompt 3 — Pergunta cruzando as fontes (o "pulo do gato")

**🎯 Objetivo:** conectar as três bibliotecas.

**Prompt:**
> "Explique o caminho completo de um request no FastAPI: desde o **type hint** no parâmetro da função, passando pela **validação do Pydantic**, até a **persistência com SQLAlchemy**. Use um exemplo de um endpoint POST /reembolsos."

**Resultado obtido:**
> O caminho de uma requisição no FastAPI é um fluxo integrado que usa tipagem estática para automatizar validação, documentação e persistência. Usando um `POST /reembolsos`:
>
> **1. Definição via Type Hints (PEP 484)** — ao declarar `reembolso: ReembolsoCreate`, o FastAPI entende que o dado vem do corpo (JSON) e usa a estrutura para gerar o schema OpenAPI e orientar a validação.
>
> **2. Validação e Coerção com Pydantic** — verifica campos obrigatórios e tipos; coage quando possível (`"150.50"` → `float`, data ISO 8601 → `datetime`); se inválido, lança `ValidationError` e o FastAPI retorna **422 Unprocessable Entity**.
>
> **3. Processamento Interno** — o dado chega como instância do modelo Pydantic; `model_dump()` extrai um `dict` usado para instanciar o modelo SQLAlchemy.
>
> **4. Persistência com SQLAlchemy** — o objeto ORM é adicionado à `Session` (`db.add(db_reembolso)`) e o `commit()` gera o `INSERT` enviado ao banco via Engine.
>
> **Resumo do fluxo:** Request HTTP → FastAPI (schema pelo type hint) → Pydantic (valida/converte ou barra com 422) → conversão para modelo SQLAlchemy → persistência via `Session`.

**Cicatriz 🩹:** o segredo foi **pedir um exemplo concreto** (`POST /reembolsos`). Sem isso a resposta ficava abstrata; com o exemplo, o NotebookLM detalhou a etapa `model_dump()` → modelo ORM, que respostas genéricas costumam pular. Os métodos vieram corretos (`add()` / `commit()`), sem alucinação de API.

---

### Prompt 4 — Aprofundando em atomicidade

**Prompt:**
> "O que garante que aprovar um reembolso e registrar o log de auditoria aconteçam de forma **atômica**? Explique commit e rollback no SQLAlchemy e relacione com o conceito de ACID."

**Resultado obtido:**
> O que garante a atomicidade da aprovação + log de auditoria é o uso de **transações**, gerenciadas via objeto `Session`.
>
> **Mecanismo:** a `Session` é um "espaço de trabalho"; as operações (atualizar status do reembolso, inserir log) ficam **pendentes** até uma instrução final.
> - `session.commit()` — consolida todas as operações pendentes como **uma única unidade de trabalho** (aprovação + log gravados juntos).
> - `session.rollback()` — se algo falhar (ex: reembolso aprovado mas o log falha), desfaz **todas** as alterações pendentes, evitando dados parciais/inconsistentes.
>
> **Relação com ACID** _(o NotebookLM sinalizou que a definição detalhada de cada sigla é conceito geral de computação, não extraído diretamente das fontes):_
> - **Atomicidade (A):** o "tudo ou nada" — `commit`/`rollback` garantem que não haja reembolso aprovado sem o log.
> - **Consistência (C):** leva o banco de um estado válido a outro, respeitando as restrições dos modelos.
> - **Isolamento (I):** operações de uma transação não ficam visíveis a outras simultâneas até o `commit`.
> - **Durabilidade (D):** após `commit()` bem-sucedido, os dados permanecem mesmo em caso de falha.
>
> No FastAPI isso costuma ser implementado com **Dependências**: a sessão abre no início da requisição e o `commit`/`rollback` é decidido no fim.

**Cicatriz 🩹:** o achado mais interessante — o NotebookLM **avisou explicitamente** o que NÃO vinha das fontes (as definições de ACID). Isso aumentou minha confiança na curadoria: ele separa o que está indexado do conhecimento geral, em vez de misturar tudo como verdade das fontes.

---

### 📊 O que aprendi sobre prompting no NotebookLM

| Situação | Ajuste que apliquei | O que observei |
|----------|---------------------|----------------|
| Resposta longa em prosa | Pedir **formato de tabela** | Ficou comparável e scannável (Prompt 1 → 2) |
| Falta de rastreabilidade | Pedir **"cite a fonte de cada linha"** | Vieram **citações numeradas** (¹ ² ³ …) |
| Explicação abstrata | Pedir **exemplo concreto** (`POST /reembolsos`) | Detalhou etapas que respostas genéricas pulam |
| Medo de invenção | Ancorar com **"com base apenas nas fontes"** | O NotebookLM até **sinaliza** o que é conhecimento externo |
| Fonte sem citação numa linha | **Conferir manualmente** na doc original | Nem toda afirmação vem com fonte — validar sempre |

---

## 📖 Miniguia de Estudo (Entrega Final)

### 1. Resumos estruturados

#### 🔤 Sistema de tipos do Python
Python é de tipagem dinâmica, mas os **type hints** (PEP 484) permitem anotar tipos sem afetar o runtime — eles não são verificados pelo interpretador por padrão. Ferramentas como `mypy` checam estaticamente, e bibliotecas como **Pydantic e FastAPI usam esses hints em runtime** para validar dados. O módulo `typing` fornece construções como `Optional`, `Union` (`X | Y`), `list[int]`, `dict[str, int]`.

#### 🧱 Pydantic v2
Biblioteca de **validação e serialização** baseada em type hints. Você declara um modelo (`class Reembolso(BaseModel)`) e o Pydantic garante que os dados de entrada batam com os tipos, **coagindo** quando possível (ex: `"123"` → `123`). A v2 reescreveu o núcleo em Rust (`pydantic-core`), ficando muito mais rápida. Config agora via `model_config = ConfigDict(...)`, serialização via `.model_dump()`.

#### 🗄️ SQLAlchemy 2.0
ORM que mapeia classes Python ↔ tabelas. No estilo 2.0, usa-se `Mapped[...]` e `mapped_column()`. A **`Session`** é o objeto central: representa uma "área de trabalho" que acumula mudanças e as sincroniza com o banco dentro de uma **transação**. `add()` marca objetos para inserção; `commit()` confirma; `rollback()` desfaz.

#### 🔗 A integração no FastAPI
FastAPI lê os **type hints** dos parâmetros do endpoint. Se o tipo é um modelo Pydantic, ele **valida o corpo do request automaticamente** e ainda gera a documentação OpenAPI. Dentro do endpoint, o objeto validado é usado para criar entidades ORM, persistidas via `Session`. Dependências (como a sessão do banco) são injetadas com `Depends()`.

#### ⚛️ Atomicidade e ACID
**ACID** = Atomicidade, Consistência, Isolamento, Durabilidade. Atomicidade garante que um conjunto de operações aconteça por completo ou não aconteça. No SQLAlchemy, isso vive dentro de uma transação da `Session`: ou o `commit()` grava tudo, ou um `rollback()` (ou erro) desfaz tudo.

---

### 2. Glossário

| Termo | Definição |
|-------|-----------|
| **Type hint** | Anotação de tipo em Python (`x: int`), não verificada em runtime por padrão |
| **PEP 484** | Proposta que introduziu type hints na linguagem |
| **Coerção (coercion)** | Conversão automática de um valor para o tipo esperado (`"1"` → `1`) |
| **Validação** | Verificar se os dados de entrada obedecem às regras/tipos definidos |
| **Serialização** | Converter um objeto Python em formato transmissível (dict/JSON) |
| **BaseModel** | Classe base do Pydantic para declarar modelos de dados |
| **`model_dump()`** | Método v2 que serializa o modelo para dict (era `.dict()` na v1) |
| **`field_validator`** | Decorator v2 para validação customizada de campo (era `@validator`) |
| **ORM** | Object-Relational Mapping: mapeia classes ↔ tabelas do banco |
| **Session** | Objeto do SQLAlchemy que gerencia a unidade de trabalho e a transação |
| **`Mapped[...]`** | Anotação do estilo declarativo 2.0 para colunas mapeadas |
| **Transação** | Bloco de operações tratado como uma unidade indivisível |
| **Commit** | Confirma e grava as mudanças da transação |
| **Rollback** | Desfaz as mudanças de uma transação não confirmada |
| **ACID** | Atomicidade, Consistência, Isolamento, Durabilidade |
| **Dependency Injection** | Padrão do FastAPI (`Depends()`) para fornecer recursos aos endpoints |

---

### 3. Prompts reutilizáveis (para revisões futuras)

Prompts prontos para revisões — basta trocar o `[TÓPICO]`:

```txt
1. RESUMO DIRIGIDO
"Com base apenas nas fontes, resuma [TÓPICO] em no máximo 5 pontos.
Cite a fonte de cada ponto e responda em português."

2. COMPARAÇÃO EM TABELA
"Compare [CONCEITO A] e [CONCEITO B] em formato de tabela com colunas:
característica, A, B. Use apenas informação das fontes."

3. EXEMPLO DE CÓDIGO ANCORADO
"Mostre um exemplo de código de [TÓPICO] usando APENAS métodos/classes que
aparecem nas fontes. Não invente APIs. Comente cada linha em português."

4. EXPLIQUE COMO SE EU TIVESSE 5 ANOS → DEPOIS TÉCNICO
"Explique [TÓPICO] primeiro de forma simples (analogia), depois de forma
técnica precisa. Baseie-se somente nas fontes."

5. QUIZ DE REVISÃO
"Gere 5 perguntas de múltipla escolha sobre [TÓPICO] com base nas fontes,
com o gabarito comentado ao final."

6. MAPA DE CONEXÕES
"Como [TÓPICO A] se relaciona com [TÓPICO B] no fluxo de um request?
Descreva o caminho passo a passo citando as fontes."
```

---

## 🚀 Como este caderno foi construído

1. Criei um notebook no [NotebookLM](https://notebooklm.google.com/).
2. Adicionei as 5 fontes da seção **Curadoria** (URLs e PDFs).
3. Iterei os prompts documentados em **Engenharia de Prompts**, registrando acertos e "cicatrizes".
4. Consolidei tudo no **Miniguia** acima.

---

## 👤 Autor

**Lucas** — Full Stack Developer Intern @ Every · Estudante de Engenharia Elétrica (UERJ)

Projeto desenvolvido para o **Desafio de Projeto da [DIO](https://dio.me/)**.

---
> _Feito com curiosidade e uso ativo de IA como ferramenta de estudo._ 🧠
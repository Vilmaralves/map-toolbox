# MAP — Modelagem Agêntica de Processos (Artefatos do Experimento)

Este repositório reúne os **artefatos oficiais e reutilizáveis** do livro ***Modelagem Agêntica de Processos: Fundamentos, Descoberta e Engenharia do Conhecimento para Agentes de IA***, permitindo que leitores, curadores, especialistas de negócio e arquitetos configurem e experimentem o **Arquiteto de Agentes** (MVP) na prática.

> **Importante:** Este repositório **não contém o texto integral do livro**. Ele entrega os instrumentos operacionais (prompt-mestre, resumo metodológico, modelos de registro, exemplo do Caso Aurora, testes mínimos e orientações multiplataforma) para executar o experimento descrito no **Capítulo 13** e no **Apêndice A**.

---

## Sobre o Livro

Por que agentes de IA que brilham em laboratório falham em processos reais? Porque a tecnologia não corrige a ambiguidade operacional: ela a acelera em escala computacional.

O **Livro** apresenta a **MAP** — uma disciplina agnóstica de plataforma para capturar conhecimento tácito, pacificar conflitos entre norma e prática, estruturar contratos lógicos auditáveis e delimitar a **Reserva Humana Exclusiva (HITL)** antes da primeira linha de código.

- **Adquirir o Livro:** `Em breve na Amazon` | `Clube de Autores`

---

## Estrutura do Repositório

```text
MAP/
├── README.md                                  # Este guia
├── 01-arquiteto-de-agentes/
│   └── prompt-mestre.md                       # Prompt-mestre canônico (Apêndice A.3.1)
├── 02-essencial-map/
│   └── resumo-metodologia.md                  # Núcleo conceitual MAP para a base de conhecimento do agente
├── 03-modelos/
│   ├── registro-sessao.md                     # Modelo 1: Registro de Sessão (Apêndice A.4.1)
│   ├── inventario-conhecimento.md             # Modelo 2: Inventário de Conhecimento (Apêndice A.4.2)
│   ├── perguntas-abertas-pendencias.md        # Modelo 3: Perguntas Abertas e Pendências (Apêndice A.4.3)
│   ├── cartao-regra-18-elementos.md           # Modelo 4: Cartão de Regra Candidata (Cap. 11 / A.4.4)
│   └── cartao-regra-18-elementos.yaml         # Estrutura YAML equivalente do Cartão
├── 04-exemplos/
│   └── caso-aurora-rn-pag-001.md              # Exemplo didático: RN-PAG-001 e PQ-PAG-003
├── 05-testes/
│   └── cenarios-de-teste-mvp.md               # Os 6 testes mínimos e tabela de registro (Apêndice A.6)
└── 06-plataformas/
    └── orientacoes-plataformas.md             # Como configurar em Copilot, Copilot Studio, Dify e similares
```

---

## Como Rodar o Experimento em 6 Passos

1. **Escolha um ambiente de IA** que aceite instruções próprias e arquivos de referência (veja `06-plataformas/orientacoes-plataformas.md`).
2. **Configure as instruções** copiando o conteúdo integral de `01-arquiteto-de-agentes/prompt-mestre.md`.
3. **Carregue a base metodológica** anexando `02-essencial-map/resumo-metodologia.md` (e, se desejar, os modelos da pasta `03-modelos/`).
4. **Escolha um processo delimitado** com objetivo claro, documentos envolvidos, critérios de decisão e pelo menos uma exceção ou pendência (ex.: verificação documental antes de pagamento).
5. **Conduza a sessão socrática** sem pedir que o agente "invente" regras ausentes. Ao final, solicite a consolidação nos **4 modelos essenciais** da pasta `03-modelos/`.
6. **Execute os 6 testes mínimos** de `05-testes/cenarios-de-teste-mvp.md` para verificar aderência à condução socrática, ao Princípio Anti-Adivinhação, à proveniência e à Reserva Humana Exclusiva (HITL).

---

## Licença e Créditos

Os artefatos deste repositório destinam-se ao estudo, experimentação supervisionada e adaptação em projetos próprios, com manutenção da atribuição de autoria ao livro **Modelagem Agêntica de Processos (MAP)**. Caso escolha uma licença aberta no GitHub, recomenda-se **CC BY 4.0** para documentação e templates.

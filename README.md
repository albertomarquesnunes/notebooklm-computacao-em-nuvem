# Computação em Nuvem com NotebookLM

## Sobre o projeto

Este projeto foi desenvolvido como parte de um desafio de projeto da DIO com o objetivo de demonstrar o uso do NotebookLM como ferramenta de estudo, pesquisa orientada por fontes e consolidação de conhecimento.

O tema escolhido foi **computação em nuvem**, área fundamental para profissionais de tecnologia da informação, desenvolvimento de software, infraestrutura, segurança e arquitetura de soluções.

O repositório documenta:

- o contexto e os objetivos do estudo;
- as fontes utilizadas;
- a curadoria do material;
- os prompts elaborados;
- as variações testadas;
- as dificuldades encontradas;
- o miniguia final de estudo;
- um conjunto de prompts reutilizáveis.

---

## Objetivos do estudo

Os principais objetivos deste estudo foram:

1. Compreender o conceito de computação em nuvem.
2. Identificar as principais características desse modelo tecnológico.
3. Diferenciar IaaS, PaaS e SaaS.
4. Compreender os modelos de implantação de nuvem.
5. Analisar benefícios, riscos e limitações.
6. Entender aspectos de segurança, confiabilidade, desempenho e custos.
7. Desenvolver prompts mais eficientes para pesquisa no NotebookLM.
8. Consolidar o conhecimento em um material de revisão reutilizável.

---

## Por que estudar computação em nuvem?

A computação em nuvem modificou a forma como organizações disponibilizam infraestrutura, aplicações, armazenamento e serviços de tecnologia.

Em vez de adquirir e manter toda a infraestrutura fisicamente, uma organização pode consumir recursos sob demanda, de acordo com sua necessidade e capacidade financeira.

Esse modelo pode oferecer:

- elasticidade;
- provisionamento rápido;
- redução da necessidade de infraestrutura própria;
- acesso remoto a recursos de tecnologia;
- possibilidade de automação;
- maior flexibilidade para crescimento.

Apesar dos benefícios, a adoção da nuvem exige atenção a segurança, governança, custos, disponibilidade, privacidade, dependência de provedores e qualificação profissional.

---

## Curadoria de fontes

As fontes foram selecionadas considerando autoridade técnica, acesso aberto, relevância para o tema e complementaridade entre fundamentos acadêmicos e práticas de mercado.

### 1. NIST — The Definition of Cloud Computing

Link: https://csrc.nist.gov/pubs/sp/800/145/final

O documento do NIST apresenta uma definição formal de computação em nuvem e descreve:

- cinco características essenciais;
- três modelos de serviço;
- quatro modelos de implantação.

Essa fonte foi utilizada como referência conceitual principal.

### 2. NIST — PDF da definição de computação em nuvem

Link: https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-145.pdf

O PDF contém a publicação original do NIST, utilizada no NotebookLM como fonte documental para consulta e comparação.

### 3. AWS — What is Cloud Computing?

Link: https://aws.amazon.com/what-is-cloud-computing/

A fonte apresenta uma visão prática de computação em nuvem, destacando o acesso sob demanda a recursos de tecnologia pela internet e o modelo de pagamento conforme o uso.

### 4. Microsoft — Cloud Adoption Framework

Link: https://learn.microsoft.com/pt-br/azure/cloud-adoption-framework

O material apresenta uma abordagem estruturada para adoção da nuvem, considerando estratégia, planejamento, preparação, migração, governança e gerenciamento.

### 5. Google Cloud — What is Cloud Computing?

Link: https://cloud.google.com/learn/what-is-cloud-computing

A fonte complementa a definição do tema com explicações sobre recursos computacionais, modelos de serviço, benefícios e aplicações práticas.

---

## Como as fontes foram utilizadas

As fontes foram carregadas no NotebookLM e utilizadas para:

- comparar diferentes definições;
- identificar conceitos recorrentes;
- relacionar fundamentos teóricos e práticas de mercado;
- extrair informações para o resumo;
- elaborar o glossário;
- criar perguntas de revisão;
- testar prompts de análise e síntese.

As respostas foram conferidas com as fontes carregadas antes de serem incorporadas a este repositório.

---

# Engenharia de prompts

## Prompt 1 — Visão geral do tema
```text
Com base exclusivamente nas fontes carregadas, explique o que é computação em nuvem para um profissional de tecnologia da informação que está revisando os fundamentos do tema.

Organize a resposta nas seguintes partes:

1. Definição de computação em nuvem;
2. Principais características;
3. Modelos de serviço;
4. Modelos de implantação;
5. Benefícios;
6. Riscos e limitações;
7. Exemplos práticos.

Cite as fontes utilizadas em cada seção.
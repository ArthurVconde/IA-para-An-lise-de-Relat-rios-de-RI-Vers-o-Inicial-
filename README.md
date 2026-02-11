------

📊 IA para Análise de Relatórios de RI
(Versão Inicial / MVP)
📌 Visão Geral

Este repositório apresenta uma versão inicial (MVP) de um sistema de Inteligência Artificial desenvolvido para leitura, estruturação e análise de Relatórios de Relações com Investidores (RI) de empresas listadas na bolsa brasileira.

O objetivo do projeto não é apenas resumir textos, mas sim identificar informações financeiras relevantes, riscos, sinais positivos e negativos, além de gerar uma análise executiva com score final, de forma estruturada e auditável.
------------------------
🧠 Contexto do Projeto

Este projeto foi desenvolvido como estudo prático e projeto de portfólio, unindo conceitos de:

Análise fundamentalista

Demonstrações financeiras

Processamento de Linguagem Natural (NLP)

Engenharia de software aplicada a dados financeiros
------------------------
🤖 Uso de IA no Desenvolvimento (Transparência)

É importante deixar explicitamente claro que uma IA foi utilizada como ferramenta de apoio durante o desenvolvimento do projeto, inclusive na escrita, revisão e refatoração dos códigos.

A IA auxiliou principalmente em:

Discussões de arquitetura do sistema

Organização do pipeline de dados

Escrita inicial e ajustes de código

Refinamento de prompts

Boas práticas de estruturação e modularização

👉 As decisões técnicas, validações, ajustes de escopo e a integração final dos componentes foram feitas por mim, e o projeto reflete meu entendimento atual sobre o problema e suas possíveis soluções.
------------------------
⚠️ Escopo e Limitações (Importante)

Esta é uma versão inicial e mais simples do sistema

O foco está no pipeline completo funcionando, não em performance máxima

O scoring é heurístico e explicável, não um modelo estatístico avançado

O projeto não tem objetivo de recomendação de investimento

📌 A ideia é evoluir esse sistema no futuro, criando versões mais robustas e sofisticadas, mantendo o mesmo objetivo central.
------------------------
🧩 O Que o Sistema Faz

Pipeline completo do projeto:

PDF de RI
 → Extração de texto
 → Limpeza e normalização
 → Chunking financeiro por tema
 → Análise executiva via LLM open-source
 → Scoring automático
 → Geração de outputs estruturados
------------------------
📥 Inputs do Sistema

O sistema aceita, principalmente:

Relatórios trimestrais em PDF

Releases de resultados

Documentos de RI similares
------------------------
📤 Outputs Gerados
📄 analysis.txt

Análise executiva do relatório

Linguagem analítica e objetiva

Foco em decisão e leitura de mercado
------------------------
📊 analysis.json

Estrutura pronta para:

dashboards

APIs

automações

análises comparativas
------------------------
O output inclui, entre outros pontos:

Desempenho financeiro

Estrutura de capital e endividamento

Eventos relevantes

Guidance e expectativas

Pontos positivos e riscos

Score final (Positivo / Neutro / Negativo)
------------------------
⚙️ Tecnologias Utilizadas

Python

Transformers (Hugging Face)

Modelos open-source (Qwen / Phi / Mistral)

NLP aplicado a finanças

Heurísticas de análise fundamentalista
------------------------
📊 Lógica de Scoring

O score não é decidido pelo modelo de linguagem.

O LLM é utilizado para interpretação e contextualização do texto

O score é calculado por regras explícitas no código

Isso garante:

Consistência

Interpretabilidade

Facilidade de ajuste

Essa separação foi uma decisão intencional de arquitetura.
------------------------
🚀 Próximos Passos (Evoluções Planejadas)

Possíveis evoluções do projeto:

Histórico de scores ao longo do tempo

API REST

Dashboard interativo

Modelos mais avançados de scoring

Uso de embeddings e busca semântica em RI
------------------------
👤 Autor

Projeto pessoal desenvolvido por mim, com fins educacionais e de portfólio,
explorando a interseção entre mercado financeiro e inteligência artificial.
------------------------
📝 Observação Final

Este repositório representa um ponto de partida, não um produto final.

A IA foi utilizada como ferramenta de apoio conceitual e técnica, inclusive na construção do código, enquanto o foco principal esteve em compreender o problema, estruturar o pipeline e tomar decisões técnicas conscientes.

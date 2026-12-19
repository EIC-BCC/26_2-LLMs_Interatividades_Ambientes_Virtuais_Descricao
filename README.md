# Uso de Modelos de Linguagem na Sugestão de Interatividades e na Descrição Espacial de Ambientes Virtuais

## 📄 Informações do Trabalho

- **Título do TCC:** Uso de Modelos de Linguagem na Sugestão de Interatividades e na Descrição Espacial de Ambientes Virtuais
- **Aluno:** Stevan Santana dos Santos
- **Semestre de Defesa:** 2026.2
- **Instituição:** Universidade Federal de Ciência e Inovação do Rio de Janeiro (UFCIRJ)

📄 **[PDF do TCC](./docs/tcc.pdf)**

## 📖 Sobre o Projeto

Este repositório reúne a monografia de caráter exploratório e experimental do Trabalho de Conclusão de Curso.

A pesquisa investiga a capacidade de Modelos de Linguagem de Grande Porte (**LLMs** — *ChatGPT*, *Gemini* e *Claude*) de interpretar mapas de ambientes virtuais em formato **XML**, produzidos no [Editor Web E3](https://achernar.eic.cefet-rj.br/e3/), com dois objetivos principais:

1. **Sugestão de Interatividades:** Identificar elementos nos cenários virtuais e propor mecanismos de interação baseados em uma taxonomia de **11 tipos de interatividade** extraída da literatura científica (2010–2025).
2. **Descrição Espacial:** Gerar descrições textuais objetivas sobre a organização espacial dos ambientes para auxiliar pessoas com deficiência visual na compreensão de cenários virtuais.

A pesquisa também contempla dois experimentos com um participante com deficiência visual, utilizados para avaliar a compreensão das descrições espaciais geradas pelas LLMs.

## 📁 Estrutura do Repositório

- **`docs/tcc.pdf`** — Versão final da monografia.
- **`docs/prompts/`** — Prompts elaborados para orientar a interpretação dos mapas XML pelas LLMs:
  - `prompt-1-descricao-espacial.txt`
  - `prompt-2-sugestao-interatividade.txt`
- **`docs/mapas/`** — Os 5 cenários construídos no Editor Web E3 (cada pasta contém o arquivo `map.xml` e a `imagem.png` correspondente):
  - `cenario-domestico/`
  - `cenario-animais/`
  - `exp2-mapa-1/`
  - `exp2-mapa-2/`
  - `exp2-mapa-3/`
- **`docs/resultados/`** — Descrições espaciais geradas pelas LLMs e reconstruções gráficas elaboradas no diagrams.net:
  - `experimento-1/` — Descrições de ChatGPT, Claude e Gemini para o cenário doméstico (`.md`).
  - `experimento-2/` — Subpastas por modelo (`chatgpt/`, `gemini/` e `claude/`), cada uma com a descrição textual (`.md`) e a imagem da reconstrução gráfica (`.drawio.png`).

## 📦 Materiais Produzidos

Durante a pesquisa, foram produzidos:

- Dois prompts para orientar a interpretação dos mapas XML pelas LLMs.
- Mapas de ambientes virtuais criados no Editor Web E3.
- Descrições espaciais geradas pelo ChatGPT, Gemini e Claude.
- Reconstruções gráficas dos ambientes, elaboradas a partir da interpretação do participante.
- Análises comparativas dos resultados experimentais.

## 🛠️ Ferramentas Utilizadas

- **[Editor Web E3](https://achernar.eic.cefet-rj.br/e3/)**
- **[ChatGPT (OpenAI)](https://chat.openai.com/)**
- **[Gemini (Google)](https://gemini.google.com/)**
- **[Claude (Anthropic)](https://claude.ai/)**
- **[diagrams.net (draw.io)](https://www.diagrams.net/)**

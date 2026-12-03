# Semana 9 — Agentes e harness

**Pergunta orientadora:** como um harness permite que um modelo use ferramentas, observe os resultados e decida o próximo passo?

**Parte da equipe de treinamento e fine-tuning:** como o agente funciona.

| Material | Acesso |
|---|---|
| Apresentação editável, com 17 slides | [PowerPoint](Agentes-e-harness.pptx) |
| Simulador do laço do agente | [laco-do-agente.html](laco-do-agente.html) |
| Fontes e notas sobre o exemplo | [referencias-semana9.md](referencias-semana9.md) |

Leitura obrigatória: [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) (Anthropic, 2024).

## O exemplo

A apresentação acompanha uma pergunta de duas etapas: *"Em que ano nasceu o primeiro presidente da Academia Brasileira de Letras?"*.

- **Agente:** busca a Academia, lê o verbete e descobre o nome. Depois busca de novo pelo nome, lê e responde.
- **Fluxo fixo:** faz uma busca só, com a pergunta inteira, e nunca chega ao verbete que tem o ano. Esse verbete não contém as palavras da pergunta.

As ferramentas são `buscar` (devolve id, título e resumo) e `ler` (devolve o texto completo). Elas trabalham sobre 11 verbetes curtos de literatura brasileira, escritos com fatos públicos.

## Como usar o simulador

Baixe `laco-do-agente.html` e abra no navegador. Não há nada para instalar; sem internet, a página só troca as fontes.

- **Agente:** a execução no papel, passo a passo, com as setas ← e →. A opção "ver as mensagens em JSON" mostra os blocos `tool_use` e `tool_result`.
- **Fluxo fixo:** uma busca com a pergunta inteira e leitura dos k primeiros resultados. Mude k e veja a evidência entrar ou faltar no contexto.

As decisões do modo Agente foram escritas por nós; nenhum modelo de linguagem roda na página. Os resultados das ferramentas são calculados de verdade, por um buscador BM25 sem stemming. "Evidência no contexto" indica se os trechos necessários chegaram ao modelo, e não se a resposta está certa.

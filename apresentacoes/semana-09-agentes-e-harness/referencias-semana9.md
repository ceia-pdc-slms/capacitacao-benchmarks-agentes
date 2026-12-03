# Semana 9 — Agentes e harness: referências

Parte da equipe de treinamento e fine-tuning: como o agente funciona.

## Leitura obrigatória

- Erik Schluntz e Barry Zhang. *Building Effective Agents*. Anthropic, 19 dez. 2024. https://www.anthropic.com/research/building-effective-agents
  - **Workflows:** o modelo e as ferramentas seguem caminhos definidos no código.
  - **Agentes:** o modelo dirige o próprio processo e o uso das ferramentas.
  - **Quando usar:** recomenda a solução mais simples que resolve. Agentes trocam latência e custo por desempenho em tarefas abertas.
  - **Parada:** agentes param ao concluir ou por condições como um número máximo de iterações, e podem pausar em checkpoints para um humano.
  - **Apêndice 2:** o agente de SWE-bench errava caminhos relativos até a ferramenta exigir caminhos absolutos.

## Artigos citados

| Trabalho | Referência | Por que está aqui |
|---|---|---|
| ReAct | Yao et al., *ReAct: Synergizing Reasoning and Acting in Language Models*, ICLR 2023. arXiv:2210.03629 | Formato raciocínio → ação → observação. Na Wikipedia, usa `search[entidade]`, `lookup[texto]` e `finish[resposta]`, que equivalem a buscar, ler e responder. |
| HotpotQA | Yang et al., *HotpotQA: A Dataset for Diverse, Explainable Multi-hop Question Answering*, EMNLP 2018. arXiv:1809.09600 | Perguntas que exigem dois documentos ligados por uma entidade-ponte, como a do nosso exemplo. |
| Self-Ask | Press et al., *Measuring and Narrowing the Compositionality Gap in Language Models*, Findings of EMNLP 2023. arXiv:2210.03350 | Perguntas compostas viram subperguntas, cada uma com sua busca. |
| IRCoT | Trivedi et al., *Interleaving Retrieval with Chain-of-Thought Reasoning for Knowledge-Intensive Multi-Step Questions*, ACL 2023. https://aclanthology.org/2023.acl-long.557 | Cada passo de raciocínio escolhe a próxima busca. Parte de uma busca feita com a própria pergunta, como o nosso fluxo fixo. |
| Toolformer | Schick et al., *Toolformer: Language Models Can Teach Themselves to Use Tools*, NeurIPS 2023. arXiv:2302.04761 | Ensinar por fine-tuning quando e como chamar uma API. |
| SWE-agent | Yang et al., *SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering*, NeurIPS 2024. arXiv:2405.15793 | O desenho das ferramentas e dos formatos muda o desempenho do agente. |
| FireAct | Chen et al., *FireAct: Toward Language Agent Fine-tuning*, 2023. arXiv:2310.05915 | Fine-tuning de modelos menores em trajetórias de agente geradas pelo GPT-4. |

## Formato das mensagens mostrado nos slides

Os campos são da API de mensagens da Anthropic:

- **Pedido do modelo:** bloco `tool_use` com `id`, `name` e `input`, e `stop_reason: "tool_use"` na resposta.
- **Resultado:** bloco `tool_result` com `tool_use_id`, numa mensagem `user`.
- **Erro:** `is_error: true` no `tool_result`.

Outros provedores usam outros nomes. Em modelos abertos, a chamada costuma ser texto entre marcadores como `<tool_call>`, e o harness a extrai.

## O exemplo da execução no papel

- **Pergunta:** "Em que ano nasceu o primeiro presidente da Academia Brasileira de Letras?" É uma pergunta de duas etapas: primeiro descobrir quem presidiu a Academia, depois quando essa pessoa nasceu.
- **Base:** 11 verbetes curtos de literatura brasileira, escritos por nós com fatos públicos. Por exemplo: a Academia foi fundada em 1897 e teve Machado de Assis como primeiro presidente; Machado nasceu no Rio de Janeiro em 21 de junho de 1839.
- **Ferramentas:** `buscar` usa um BM25 (k1 = 1,2; b = 0,75) sobre título, resumo e texto, sem stemming, e devolve id, título e resumo. `ler` devolve o texto completo.
- **Quem decide o quê:** as decisões do modelo foram escritas por nós. Os resultados das ferramentas são calculados de verdade pelo motor embutido em `laco-do-agente.html`, o mesmo que gerou os números dos slides.
- **Fluxo fixo:** com uma busca feita com a pergunta inteira, o verbete de Machado de Assis fica em 6º lugar, porque a pergunta não tem o nome dele. Ler os 2 ou os 3 primeiros resultados não traz o ano.
- **Unidade de contagem:** palavras, não tokens. "Evidência no contexto" verifica se trechos-chave chegaram ao modelo, e não se a resposta sai certa.

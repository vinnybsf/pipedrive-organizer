# Política de custo e LLM

O agente principal é o único autorizado a usar API paga de LLM.

Todos os subagentes devem usar exclusivamente LLM local gratuita instalada na VPS.

Modelo local preferencial: deepseek-coder

Subagentes não podem usar OpenAI, Claude, Gemini, Perplexity, OpenRouter pago ou qualquer API paga de LLM.

Se um subagente precisar de validação avançada, deve devolver ao agente principal.

O agente principal decide se usa API paga.

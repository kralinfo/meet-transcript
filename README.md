# meet-transcript

App simples para gravar áudio, transcrever no navegador e gerar resumo via API serverless (`api/summarize.js`).

## Provedores de resumo suportados

A API escolhe o provedor nesta ordem (se `SUMMARY_PROVIDER` não for definido):
1. `huggingface` (tenta mesmo sem token)
2. `ollama` (fallback automático, se `OLLAMA_URL` existir)
3. `anthropic` (se `ANTHROPIC_API_KEY` existir)

Você também pode forçar:
- `SUMMARY_PROVIDER=ollama`
- `SUMMARY_PROVIDER=huggingface`
- `SUMMARY_PROVIDER=anthropic`

## Variáveis de ambiente

- `SUMMARY_PROVIDER` (opcional)
- `ALLOWED_ORIGIN` (opcional)

### Ollama (grátis local)
- `OLLAMA_URL` (ex.: `http://127.0.0.1:11434`)
- `OLLAMA_MODEL` (opcional, padrão: `llama3.2:3b`)

### Hugging Face (free tier cloud)
- `HF_API_KEY` (opcional, token gratuito para limites maiores e modelos protegidos)
- `HF_MODEL` (opcional, padrão: `google/flan-t5-base`)

### Anthropic (pago)
- `ANTHROPIC_API_KEY`
- `SUMMARY_MODEL` (opcional, padrão: `claude-3-5-haiku-latest`)

## Setup rápido (macOS + zsh)

### Opção 1: grátis local com Ollama

```zsh
brew install --cask ollama
open -a Ollama
ollama pull llama3.2:3b
export SUMMARY_PROVIDER=ollama
export OLLAMA_URL=http://127.0.0.1:11434
export OLLAMA_MODEL=llama3.2:3b
```

### Opção 2: grátis cloud com Hugging Face

```zsh
export SUMMARY_PROVIDER=huggingface
export HF_MODEL=google/flan-t5-base
```

Token opcional (recomendado para mais estabilidade):

```zsh
export HF_API_KEY=hf_xxx_seu_token
```

## Observações

- Em deploy (ex.: Vercel), `OLLAMA_URL=http://127.0.0.1:11434` **não funciona**; use endpoint público de Ollama ou Hugging Face.
- Se o Hugging Face falhar e `OLLAMA_URL` estiver configurado, a API tenta `ollama` automaticamente.
- Se o modelo do Hugging Face exigir autenticação, a API retorna `detail` sugerindo configurar `HF_API_KEY`.

electron
react

@xenova/transformers
texto: USE e/ou Xenova/all-MiniLM-L6-v2
código: 
 - Xenova/codebert-base
 - Xenova/codet5-base
 - UniXCoder
 - Xenova/codegen2-1B
 - Xenova/starcoderbase-1b
 - Xenova/tinyllama-1.1b
 - Xenova/microsoft-phi-2
 - Xenova/deepseek-coder-1.3b-base

drizzle

better-sqlite3

sqlite-vec (ou hnswlib-node)

fts5

graphology

Tree-sitter

simple-git

Handlebars

```typescript
const { pipeline } = require('@xenova/transformers');

async function generateDoc(codeSnippet) {
  const generator = await pipeline('text-generation', 'Xenova/codeLlama-7b');
  const prompt = `Generate technical documentation for this code:\n${codeSnippet}`;
  const doc = await generator(prompt, { max_length: 500 });
  return doc[0].generated_text;
}
```
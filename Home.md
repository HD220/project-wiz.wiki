Welcome to the project-wiz wiki!

```typescript
import { Project, SyntaxKind } from "ts-morph";

export async function code_change(changeDescription: string) {
  const project = new Project({
    tsConfigFilePath: "./tsconfig.json",
  });

  const sourceFiles = project.getSourceFiles();

  sourceFiles.forEach((sourceFile) => {
    if (changeDescription.includes("rename function")) {
      const oldName = extractOldFunctionName(changeDescription);
      const newName = extractNewFunctionName(changeDescription);
      renameFunctions(sourceFile, oldName, newName);
    } else if (changeDescription.includes("rename class")) {
      const oldName = extractOldClassName(changeDescription);
      const newName = extractNewClassName(changeDescription);
      renameClasses(sourceFile, oldName, newName);
    }

    // Adicionar outras modificações conforme necessário
  });

  await project.save();
}

function renameFunctions(sourceFile: any, oldName: string, newName: string) {
  sourceFile.getFunctions().forEach((func: any) => {
    if (func.getName() === oldName) {
      func.rename(newName);
    }
  });
}

function renameClasses(sourceFile: any, oldName: string, newName: string) {
  sourceFile.getClasses().forEach((cls: any) => {
    if (cls.getName() === oldName) {
      cls.rename(newName);
    }
  });
}
```


Exemplo de prompt:

```typescript
import { OpenAIApi, Configuration } from "openai";

// Configuração do cliente OpenAI
const configuration = new Configuration({
  apiKey: process.env.OPENAI_API_KEY,
});
const openai = new OpenAIApi(configuration);

interface RequestData {
  issue: string;
  dadosChroma: string;
}

async function callOpenAI({ issue, dadosChroma }: RequestData): Promise<any> {
  // Prompt único
  const prompt = `
    Você é um bot de análise e modificação de código. Baseado na seguinte issue: "${issue}" e nos dados extraídos do ChromaDB: "${dadosChroma}", 
    você pode executar as seguintes ações:

    1. **code_change**: Realizar as modificações necessárias no código. Forneça instruções detalhadas.
    2. **more_info**: Solicitar informações adicionais se necessário. Explique claramente o que você precisa e por quê.
    3. **suggestions**: Oferecer sugestões de melhorias. Explique brevemente como cada melhoria poderia ser implementada.

    Responda utilizando a ferramenta apropriada e siga as instruções específicas para cada uma.`;
  
  // Chamada para a OpenAI
  const response = await openai.createChatCompletion({
    model: "gpt-4", // ou o modelo que você preferir
    messages: [{ role: "user", content: prompt }],
    functions: [
      {
        name: "code_change",
        description: "Executa alterações no código conforme as instruções fornecidas. Essa chamada deve ser tratada como uma máquina.",
        parameters: {
          type: "object",
          properties: {
            code: {
              type: "string",
              description: "Código a ser alterado",
            },
            instructions: {
              type: "string",
              description: "Instruções de alteração.",
            },
          },
          required: ["code", "instructions"],
        },
      },
      {
        name: "more_info",
        description: "Solicita informações adicionais para concluir a análise. Esta chamada deve ser tratada como se estivesse conversando com um humano.",
        parameters: {
          type: "object",
          properties: {
            needed_info: {
              type: "string",
              description: "Informações adicionais necessárias.",
            },
            issue: {
              type: "string",
              description: "Descrição da issue em questão.",
            },
          },
          required: ["needed_info", "issue"],
        },
      },
      {
        name: "suggestions",
        description: "Oferece sugestões de melhorias. Esta chamada deve ser tratada como se estivesse conversando com um humano.",
        parameters: {
          type: "object",
          properties: {
            suggestions: {
              type: "string",
              description: "Sugestões de melhorias.",
            },
            issue: {
              type: "string",
              description: "Descrição da issue em questão.",
            },
          },
          required: ["suggestions", "issue"],
        },
      },
    ],
    function_call: { name: "code_change" }, // Você pode definir logicamente qual ferramenta usar
  });

  return response.data;
}
```


Código exemplo overlayFS:

```typescript
import { exec } from 'child_process';
import { v4 as uuidv4 } from 'uuid';
import { promises as fs } from 'fs';

async function createOverlayMount() {
  const uuid = uuidv4();
  const overlayDir = `/mnt/overlay/${uuid}`;

  try {
    // Criar diretórios upper e work
    await fs.mkdir(`${overlayDir}/upper`, { recursive: true });
    await fs.mkdir(`${overlayDir}/work`, { recursive: true });

    // Montar o overlay
    await new Promise<void>((resolve, reject) => {
      exec(`mount -t overlay overlay -o lowerdir=/app/github/projeto,upperdir=${overlayDir}/upper,workdir=${overlayDir}/work ${overlayDir}`, (error) => {
        if (error) {
          console.error(`Erro ao montar o overlay: ${error.message}`);
          return reject(error);
        }
        resolve();
      });
    });

    console.log(`Overlay mounted successfully at ${overlayDir}`);
  } catch (error) {
    console.error(`An error occurred: ${error instanceof Error ? error.message : error}`);
  }
}
```


Exemplo de código para pooling das buscas do status do processamento da openai batch

```typescript
const { Worker } = require('bullmq');

const workflowWorker = new Worker('workflowQueue', async (job) => {
  const { step, jobId, attempt = 0 } = job.data; // Adicione attempt para rastrear o número de tentativas
  const maxAttempts = 10; // Número máximo de tentativas para verificar o status
  const initialDelay = 60 * 1000; // 1 minuto em milissegundos
  const backoffFactor = 2; // Fator de backoff
  const maxDelay = 2 * 60 * 60 * 1000; // 2 horas em milissegundos

  switch (step) {
    case 'start':
      console.log(`Iniciando o Job: ${jobId}`);
      // Lógica para enviar o Job para o sistema externo
      // ...

      // Avance para o próximo passo
      await job.update({ step: 'checkStatus', jobId, attempt: 0 });
      break;

    case 'checkStatus':
      const isCompleted = await checkExternalSystem(jobId); // Verifique o sistema externo
      if (isCompleted) {
        console.log(`Job ${jobId} concluído.`);
        return { status: 'completed' }; // Finaliza o Job
      } else {
        console.log(`Job ${jobId} ainda não concluído. Reprogramando...`);

        // Cálculo do tempo de espera com backoff
        const delay = Math.min(initialDelay * Math.pow(backoffFactor, attempt), maxDelay);
        console.log(`Esperando ${delay / 1000} segundos antes da próxima verificação...`);

        // Reprograme o Job para verificar novamente após o tempo de espera calculado
        await job.moveToWaiting(Date.now() + delay);

        // Atualiza o número de tentativas
        await job.update({ attempt: attempt + 1 });

        // Se o número máximo de tentativas for alcançado, você pode marcar o Job como falhado ou realizar outra ação
        if (attempt >= maxAttempts) {
          console.error(`Job ${jobId} alcançou o número máximo de tentativas. Marcando como falhado.`);
          await job.moveToFailed(new Error('Máximo de tentativas alcançado.'));
        }
      }
      break;

    default:
      throw new Error(`Unknown step: ${step}`);
  }
});
```


```typescript
import graphlib, { Graph } from "graphlib";
import pagerank from "graphlib/lib/alg/pagerank";

// Função que exibe os nós e gera o PageRank
function useSystemGraphWithPageRank(graph: Graph) {
  // Calcula o PageRank
  const dampingFactor = 0.85; // Fator de amortecimento padrão
  const tolerance = 1e-5; // Tolerância para convergência
  const maxIterations = 100; // Máximo de iterações para o algoritmo

  const rank = pagerank(graph, dampingFactor, tolerance, maxIterations);

  // Exibe os nós e suas pontuações de PageRank
  graph.nodes().forEach((nodeId) => {
    const nodeData = graph.node(nodeId);
    console.log(`Node: ${nodeId}`);
    console.log(`File Path: ${nodeData.filePath}`);
    console.log(`Start Line: ${nodeData.startLine}`);
    console.log(`End Line: ${nodeData.endLine}`);
    console.log(`JsDoc: ${nodeData.jsDoc}`);
    console.log(`PageRank: ${rank[nodeId]}`);
    console.log("---");
  });
}
```


```typescript
import { Project, Node } from "ts-morph";
import simpleGit from 'simple-git';
import * as fs from 'fs';
import * as path from 'path';
import * as diff from 'diff';

// Função para obter os arquivos e diffs entre dois commits
async function getModifiedFilesAndDiffs(commitA: string, commitB: string) {
  const git = simpleGit();
  const diffOutput = await git.diff([`${commitA}..${commitB}`]);
  return diffOutput;
}

// Função para analisar nós modificados
async function analyzeModifiedNodes(filePath: string, modifiedLines: number[]) {
  const project = new Project();
  project.addSourceFileAtPath(filePath);
  const sourceFile = project.getSourceFileOrThrow(filePath);

  const modifiedNodes: Array<{ 
    filePath: string; 
    nodeText: string; 
    startLine: number; 
    endLine: number; 
    jsDoc: string | null 
  }> = [];

  sourceFile.forEachDescendant((node: Node) => {
    const startLine = node.getStartLineNumber();
    const endLine = node.getEndLineNumber();

    // Verifica se o nó se sobrepõe às linhas modificadas
    const isNodeModified = modifiedLines.some(line => line >= startLine && line <= endLine);

    if (isNodeModified) {
      const jsDocs = node.getJsDocs().map(jsDoc => jsDoc.getComment()).join('\n') || null;

      modifiedNodes.push({
        filePath,
        nodeText: node.getText(),
        startLine,
        endLine,
        jsDoc: jsDocs
      });
    }
  });

  return modifiedNodes;
}

// Função para obter as linhas modificadas
function extractModifiedLines(diffText: string) {
  const modifiedLines: Record<string, number[]> = {};
  const files = diffText.split('diff --git a/');

  files.forEach(fileDiff => {
    const lines = fileDiff.split('\n');
    let currentFile = '';

    lines.forEach((line, index) => {
      if (line.startsWith('+++ b/')) {
        currentFile = line.replace('+++ b/', '').trim();
        modifiedLines[currentFile] = [];
      }

      if (line.startsWith('@@')) {
        const [startLine] = line.match(/\+(\d+)/) ?? [];
        const range = line.split(' ')[2].replace('+', '').split(',');
        const start = parseInt(range[0]);
        const length = parseInt(range[1] || '1');

        for (let i = 0; i < length; i++) {
          modifiedLines[currentFile].push(start + i);
        }
      }
    });
  });

  return modifiedLines;
}

// Função principal para comparar dois commits e gerar nós modificados
async function generateModifiedNodesReport(commitA: string, commitB: string) {
  const diffText = await getModifiedFilesAndDiffs(commitA, commitB);
  const modifiedLines = extractModifiedLines(diffText);

  const allModifiedNodes = [];

  for (const file in modifiedLines) {
    const absolutePath = path.resolve(file);
    if (fs.existsSync(absolutePath)) {
      const modifiedNodes = await analyzeModifiedNodes(absolutePath, modifiedLines[file]);
      allModifiedNodes.push(...modifiedNodes);
    }
  }

  return allModifiedNodes;
}
```


```typescript
import { Project, Node } from "ts-morph";

// Carrega o projeto TypeScript
const project = new Project({
  // Configuração opcional, aponta para o arquivo tsconfig.json
  tsConfigFilePath: "./tsconfig.json",
});

// Analisa todos os arquivos do projeto
const sourceFiles = project.getSourceFiles();

// Função para extrair as importações e onde são utilizadas
sourceFiles.forEach((sourceFile) => {
  console.log(`Analisando: ${sourceFile.getFilePath()}`);

  // Obter todas as declarações de importação
  const imports = sourceFile.getImportDeclarations();
  imports.forEach((importDecl) => {
    const importedModule = importDecl.getModuleSpecifierValue();
    console.log(`Importação de: ${importedModule}`);

    // Verificar onde essas importações são usadas no código
    const namedImports = importDecl.getNamedImports();
    namedImports.forEach((namedImport) => {
      const importName = namedImport.getName();
      console.log(` - Importado: ${importName}`);

      // Buscar por onde esse import é usado no arquivo
      const usages = sourceFile.getDescendantsOfKind(Node.isIdentifier)
        .filter((identifier) => identifier.getText() === importName);

      usages.forEach((usage) => {
        console.log(`   - Usado em: ${usage.getStartLineNumber()}`);
        const parentBlock = usage.getParentIfKind(Node.isBlock);
        if (parentBlock) {
          // Extrair o bloco de código onde está sendo usado
          console.log(`   - Bloco de código: ${parentBlock.getText().substring(0, 100)}...`);
        }
      });
    });
  });
});
```

# Gerar chave criptografica:
docker run --rm alpine sh -c "apk add --no-cache openssl && openssl rand -hex 32"


```typescript
const crypto = require('crypto');

const ENCRYPTION_KEY = crypto.randomBytes(32);  
const IV_LENGTH = 16; 

function encrypt(text) {
    let iv = crypto.randomBytes(IV_LENGTH);  // Gerando o IV aleatório
    let cipher = crypto.createCipheriv('aes-256-cbc', Buffer.from(ENCRYPTION_KEY), iv);
    let encrypted = cipher.update(text);
    encrypted = Buffer.concat([encrypted, cipher.final()]);

    return iv.toString('hex') + ':' + encrypted.toString('hex');
}

function decrypt(text) {
    let textParts = text.split(':');
    let iv = Buffer.from(textParts.shift(), 'hex');
    let encryptedText = Buffer.from(textParts.join(':'), 'hex');
    let decipher = crypto.createDecipheriv('aes-256-cbc', Buffer.from(ENCRYPTION_KEY), iv);
    let decrypted = decipher.update(encryptedText);
    decrypted = Buffer.concat([decrypted, decipher.final()]);
    return decrypted.toString();
}
```

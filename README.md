# 🚀 Desafio AWS: Anotações e Projeto Prático (Volume 5)

# 📝 Anotações de Aprendizado

## 🪣 Amazon S3 (Armazenamento de Objetos)
* **O que é:** O serviço de armazenamento em nuvem da AWS projetado para armazenar e recuperar qualquer volume de dados de forma extremamente segura, durável e escalável.
* **Flexibilidade:** Suporta nativamente qualquer tipo de arquivo (como vídeos, áudios, imagens, documentos textuais, PDFs e arquivos compactados).
* **Casos de Uso Comuns:** * Estruturas de backup e recuperação de desastres (*Disaster Recovery*).
  * Repositório central de arquivos de sistemas (documentos de escritórios, imagens de exames hospitalares, etc.).
  * Armazenamento de dados históricos de longo prazo com baixo custo (arquivamento/congelamento de dados).
* **Pilares:** **D**urável (99.999999999% de durabilidade), **E**scalável (cresce sob demanda), **S**eguro (criptografia e controle de acesso robustos) e **A**lta Disponibilidade.

---

## ⚡ AWS Lambda (Computação Serverless)
* **O que é:** Um serviço de computação *Serverless* (sem servidor) que permite executar trechos de código em resposta a eventos específicos, eliminando completamente a dor de cabeça de provisionar ou gerenciar infraestrutura.
* **Como funciona:** Você faz apenas o upload do seu código (seja em Node.js, Python, Go, etc.) e o Lambda se encarrega de subir o container, executar a lógica e finalizar o ambiente de forma 100% automatizada.
* **Vantagens:**
  * **Execução sob Demanda:** O código só roda e gasta poder computacional quando é estritamente necessário (gatilho disparado).
  * **Escalabilidade Automática:** Se o sistema receber 1 ou 10.000 requisições simultâneas, o Lambda escala horizontalmente criando novas instâncias da função de forma transparente.
  * **Custo Eficiente:** Você paga estritamente pelo tempo de execução do código (medido em milissegundos), e não por um servidor ocioso ligado 24/7.
  * **Integração Nativa:** Conecta-se perfeitamente com quase todos os serviços da AWS (como responder a um novo upload no S3, mensagens no SQS ou alterações no banco de dados).

---

## 💻 LocalStack (Ambiente Cloud Local e Gratuito)
* **O que é:** Um projeto *Open-Source* fantástico que permite simular um ambiente completo da AWS rodando localmente na sua máquina de desenvolvimento.
* **Como nos ajuda:** Ele cria uma alternativa local idêntica para o desenvolvimento, testes de integração e validações de arquitetura de microsserviços. 
* **Principais Benefícios:**
  * Permite testar interações de código (como o SDK do Node.js interagindo com o S3 ou Lambda) sem precisar de internet ou acessar a conta real da AWS.
  * **Custo Zero:** Evita surpresas na fatura da AWS durante a fase de testes e desenvolvimento do projeto.
  * Suporte robusto a serviços essenciais na versão comunitária gratuita (S3, Lambda, SQS, SNS, DynamoDB, etc.).

---

# 🛠️ Projeto Prático: Tarefas Automatizadas com Lambda e S3

Este projeto prático aplica o conceito de arquitetura direcionada a eventos (*Event-Driven Architecture*), onde o ciclo de vida de um arquivo dispara uma computação assíncrona de forma automática.

### 🗺️ Fluxo de Arquitetura do Projeto

![Diagrama de Arquitetura do Projeto](./imagens/projeto.png)

### 🔄 Funcionamento do Fluxo:
1. **Upload:** O usuário ou o sistema realiza o upload de uma nota fiscal para um diretório específico (*Bucket*) do **Amazon S3**.
2. **Gatilho (Event Trigger):** O S3 detecta a criação do objeto e dispara instantaneamente um evento assíncrono contendo os metadados do arquivo.
3. **Processamento (Lambda):** A função **AWS Lambda** é acordada pelo gatilho do S3, lê o arquivo, executa a tarefa automatizada necessária extrair dados do arquivo ou salvar logs e encerra sua execução.
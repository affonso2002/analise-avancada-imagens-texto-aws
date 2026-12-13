# Análise Avançada de Imagens e Texto com IA na AWS

Projeto de portfólio desenvolvido como prática dos conceitos de inteligência artificial aplicada à análise de imagens e documentos, utilizando **Amazon Textract**, **Amazon Rekognition** e Python.

A organização reúne quatro experiências em uma aplicação de linha de comando: extração de campos de documentos, OCR de textos em imagens, comparação de rostos e reconhecimento de celebridades. A implementação foi organizada em módulos reutilizáveis, com tratamento de erros, saída em JSON e documentação para configuração da AWS.

> **Importante:** este repositório é uma implementação educacional. As chamadas aos serviços AWS exigem uma conta, credenciais configuradas, região compatível e permissões IAM. Não há credenciais nem documentos pessoais reais incluídos no projeto.

## Funcionalidades

| Módulo | Serviço AWS | O que faz |
|---|---|---|
| `ocr-cnh` | Amazon Textract — `AnalyzeDocument` | Analisa formulários e extrai pares de chave e valor de um documento de exemplo. |
| `ocr-texto` | Amazon Textract — `DetectDocumentText` | Identifica linhas de texto em uma imagem, apresentando a confiança retornada pela AWS. |
| `comparar-rostos` | Amazon Rekognition — `CompareFaces` | Compara uma imagem de referência com uma imagem-alvo e anota as correspondências encontradas. |
| `celebridades` | Amazon Rekognition — `RecognizeCelebrities` | Consulta o catálogo de celebridades reconhecidas pelo serviço e anota os resultados na imagem. |

## Tecnologias

- Python 3.10 ou superior
- boto3 (SDK da AWS para Python)
- Amazon Textract
- Amazon Rekognition
- Pillow (anotação das imagens)
- unittest (testes automatizados de funções locais)

## Estrutura do projeto

```text
analise-avancada-imagens-texto-aws/
├── docs/
│   ├── arquitetura.svg
│   └── screenshots/
├── examples/
├── outputs/
├── src/
│   └── aws_ia/
│       ├── __init__.py
│       ├── aws_clients.py
│       ├── cli.py
│       ├── common.py
│       ├── rekognition_examples.py
│       └── textract_examples.py
├── tests/
│   └── test_extract_key_values.py
├── .env.example
├── .gitignore
├── pyproject.toml
├── requirements.txt
└── README.md
```

## Arquitetura da solução

O usuário informa uma imagem pela linha de comando. O programa valida o caminho, cria o cliente AWS com as credenciais já configuradas no ambiente, envia os bytes da imagem ao serviço selecionado e salva a resposta JSON. Nos casos de reconhecimento facial, também produz uma cópia anotada da imagem.

![Diagrama da arquitetura](docs/arquitetura.svg)

## Pré-requisitos

1. Python 3.10 ou superior.
2. Conta AWS com acesso aos serviços Amazon Textract e/ou Amazon Rekognition.
3. AWS CLI instalado e configurado, ou outro método seguro de fornecimento de credenciais reconhecido pelo boto3.
4. Imagens de teste em formato aceito pelo serviço utilizado (JPEG ou PNG para os exemplos deste projeto).

## Instalação

Clone o seu repositório e entre na pasta do projeto:

```bash
git clone https://github.com/affonso2002/analise-avancada-imagens-texto-aws.git
cd analise-avancada-imagens-texto-aws
```

Crie e ative um ambiente virtual:

```bash
python -m venv .venv
```

No Windows (PowerShell):

```powershell
.venv\Scripts\Activate.ps1
```

No Linux/macOS:

```bash
source .venv/bin/activate
```

Instale o projeto e suas dependências:

```bash
python -m pip install --upgrade pip
pip install -e .
```

## Configuração da AWS

A aplicação **não armazena chaves de acesso no código**. Configure o acesso por um perfil do AWS CLI, por variáveis de ambiente ou por uma IAM Role.

Exemplo usando AWS CLI:

```bash
aws configure --profile dio-estudos
```

Para ambientes que usam AWS IAM Identity Center/SSO, prefira configurar o perfil com `aws configure sso` e autenticar com `aws sso login --profile dio-estudos`.

Também é possível definir a região por variável de ambiente:

**Windows PowerShell**

```powershell
$env:AWS_REGION = "us-east-1"
```

**Linux/macOS**

```bash
export AWS_REGION=us-east-1
```

O perfil e a região podem ser informados diretamente nos comandos com `--profile` e `--region`.

### Permissões IAM necessárias

Conceda somente as ações necessárias para os módulos utilizados. Para esta implementação, os exemplos usam:

- Amazon Textract: `textract:AnalyzeDocument` e `textract:DetectDocumentText`.
- Amazon Rekognition: `rekognition:CompareFaces` e `rekognition:RecognizeCelebrities`.

As permissões devem ser configuradas conforme as políticas de segurança da conta e as orientações oficiais da AWS. Não utilize a conta root para executar aplicações.

## Como executar

Os comandos abaixo são exemplos. Substitua os caminhos pelos arquivos de imagem que você possui autorização para processar.

### 1. Extrair campos de um documento (Textract)

```bash
aws-ia --profile dio-estudos --region us-east-1 ocr-cnh examples/formulario-ficticio.png
```

A operação utiliza `AnalyzeDocument` com `FeatureTypes=["FORMS"]`. O programa procura as relações entre blocos de chave e valor e apresenta os campos identificados.

### 2. Extrair texto de uma imagem (Textract)

```bash
aws-ia --profile dio-estudos --region us-east-1 ocr-texto examples/lista-material-escolar.png
```

A operação utiliza `DetectDocumentText` e exibe as linhas reconhecidas e a confiança retornada pelo serviço.

### 3. Comparar rostos em duas imagens (Rekognition)

```bash
aws-ia --profile dio-estudos --region us-east-1 comparar-rostos examples/rosto-referencia.jpg examples/imagem-grupo.jpg --limite 85
```

O serviço compara os rostos e retorna correspondências acima do limite de similaridade. Quando há correspondências, uma imagem anotada é salva na pasta `outputs/`.

### 4. Reconhecer celebridades (Rekognition)

```bash
aws-ia --profile dio-estudos --region us-east-1 celebridades examples/evento-publico.jpg
```

O programa apresenta os nomes reconhecidos pelo serviço, quando houver, e gera uma cópia anotada da imagem.

### Ajuda dos comandos

```bash
aws-ia --help
aws-ia comparar-rostos --help
```

## Resultados gerados

Por padrão, as respostas completas dos serviços são armazenadas em arquivos JSON na pasta `outputs/`. As imagens anotadas dos exemplos de Rekognition também são salvas nessa pasta. A pasta de resultados está no `.gitignore` para evitar o envio acidental de documentos pessoais, imagens privadas ou respostas que possam conter dados sensíveis.

## Testes locais

Os testes automatizados verificam a extração de pares chave/valor usando uma resposta simulada do Textract. Eles não fazem chamadas à AWS e, portanto, podem ser executados sem credenciais:

```bash
python -m unittest discover -s tests -v
```

## Aprendizados e insights

- **OCR e análise de formulários são tarefas diferentes:** `DetectDocumentText` identifica texto e linhas; `AnalyzeDocument` também analisa relações estruturadas, como campos e valores.
- **A resposta dos serviços é estruturada:** os blocos retornados pelo Textract precisam ser relacionados para reconstruir campos completos.
- **Detecção facial não é a mesma coisa que comparação facial:** `CompareFaces` compara rostos entre imagens; `RecognizeCelebrities` consulta o catálogo de celebridades reconhecidas pela AWS.
- **Confiança é uma estimativa do modelo:** similaridade e confiança não devem ser interpretadas como prova definitiva de identidade ou autenticidade.
- **Segurança faz parte da solução:** credenciais devem permanecer fora do código, e arquivos produzidos pela execução devem ser tratados com cuidado.

## Evidências e prints

As imagens abaixo registram a validação local da aplicação e a interface de comandos. Elas **não representam respostas dos serviços AWS**. Para completar as evidências da atividade, execute os módulos com sua conta e acrescente capturas reais dos resultados Textract/Rekognition. Não inclua chaves, tokens, documentos pessoais ou dados de terceiros.

**Testes automatizados locais:**

![Resultado dos testes unitários locais](docs/screenshots/testes-unitarios.png)

**Comandos disponíveis na aplicação:**

![Ajuda da interface de linha de comando](docs/screenshots/ajuda-cli.png)

Sugestões de capturas adicionais após execução na AWS:

1. Saída do comando `ocr-texto` com o texto detectado.
2. Saída do comando `ocr-cnh` usando um documento fictício.
3. Resultado da comparação facial com imagens autorizadas.
4. Resultado do reconhecimento de celebridades em uma imagem pública que possa ser usada para demonstração.

## Cuidados com privacidade e uso responsável

Documentos de identidade e dados biométricos são informações sensíveis. Use dados sintéticos ou imagens próprias/de demonstração com autorização adequada. Não envie CNHs reais, documentos de terceiros ou imagens privadas sem base legal e consentimento aplicável. O resultado automatizado não deve ser utilizado isoladamente para identificar pessoas, conceder acesso, tomar decisões relevantes ou afirmar a autenticidade de um documento.

## Possibilidades de evolução

- Criar uma interface web para envio de imagens e visualização dos resultados.
- Armazenar arquivos de forma temporária e segura no Amazon S3, com ciclo de vida configurado.
- Adicionar processamento assíncrono para documentos maiores.
- Criar testes adicionais com respostas simuladas dos serviços.
- Registrar métricas, custos e erros de execução para acompanhamento.

## Referência de estudo

O projeto foi desenvolvido como exercício prático inspirado no desafio da DIO **Nexa — Análise Avançada de Imagens e Texto com IA na AWS**:

https://github.com/digitalinnovationone/nexa-analise-avancada-de-imagens-e-texto-com-ia-na-aws

A implementação deste repositório tem organização e código próprios, mantendo como foco os conceitos estudados no desafio.

## Autor

**Affonso Henrique Carreiro Zardo**

Projeto desenvolvido para fins educacionais e de portfólio.

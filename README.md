# Microsoft AI-901 – Complete Exam Syllabus

**Certification:** Microsoft Certified Azure AI Fundamentals  
**Exam code:** AI-901  
**Syllabus verified:** December 2026

I checked Microsoft's official study guide, updated on November 23, 2026, along with its Microsoft Learn training paths.

I've expanded the official objectives into individual topics and subtopics so you can use this as a complete preparation checklist. I've also included supporting concepts that will help you answer scenario-based questions.

## Exam overview

| Particular | Details |
|---|---|
| Exam | AI-901 |
| Level | Fundamentals |
| Passing score | 700/1000 |
| Programming language | Python |
| Primary platform | Microsoft Foundry |
| Prerequisite certification | None |
| AI concepts and capabilities | 40–45% |
| AI implementation using Microsoft Foundry | 55–60% |

Microsoft expects familiarity with Python, Azure resources, REST APIs, SDKs and command-line interfaces. [Microsoft Learn](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-901?utm_source=chatgpt.com)

**Important:** AI-901 places significant emphasis on practical AI application development. Studying only older AI-900 material will leave gaps in your preparation.

---

# Part 1 — AI Concepts and Capabilities (40–45%)

## 1. Introduction to Artificial Intelligence

### 1.1 AI fundamentals

- [ ] What is artificial intelligence?
- [ ] Artificial intelligence vs machine learning
- [ ] Machine learning vs deep learning
- [ ] Traditional AI vs generative AI
- [ ] Generative AI vs agentic AI
- [ ] AI models and AI applications
- [ ] Training vs inference
- [ ] Pre-trained models
- [ ] Foundation models
- [ ] Common real-world AI applications
- [ ] Limitations of AI systems

### 1.2 Machine learning fundamentals

These are supporting concepts. Study them at a conceptual level.

- [ ] Supervised learning
- [ ] Unsupervised learning
- [ ] Reinforcement learning
- [ ] Classification
  - Binary classification
  - Multiclass classification
  - Multilabel classification
- [ ] Regression
- [ ] Clustering
- [ ] Anomaly detection
- [ ] Features and labels
- [ ] Training, validation and testing datasets
- [ ] Model training
- [ ] Model evaluation
- [ ] Overfitting and underfitting
- [ ] Neural networks
- [ ] Deep learning

You don't need to prioritise advanced mathematical derivations or implementing ML algorithms from scratch. Traditional ML is not a separately weighted domain in the current AI-901 blueprint.

---

## 2. Responsible AI ⭐

Microsoft explicitly assesses all six responsible AI principles. [Microsoft Learn](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-901?utm_source=chatgpt.com)

| Principle | What you should understand |
|---|---|
| Fairness | Preventing discrimination and unfair bias |
| Reliability and safety | Ensuring consistent and safe operation |
| Privacy and security | Protecting sensitive information |
| Inclusiveness | Making AI accessible to diverse users |
| Transparency | Helping users understand AI behaviour |
| Accountability | Establishing human responsibility for AI systems |

### 2.1 Fairness

- [ ] Algorithmic bias
- [ ] Training data bias
- [ ] Underrepresentation in datasets
- [ ] Discrimination
- [ ] Evaluating performance across demographic groups
- [ ] Bias mitigation

### 2.2 Reliability and safety

- [ ] Consistent model behaviour
- [ ] Handling unexpected inputs
- [ ] Testing edge cases
- [ ] Monitoring AI systems
- [ ] Human intervention
- [ ] Fallback mechanisms
- [ ] Preventing harmful outputs

### 2.3 Privacy and security

- [ ] Personally identifiable information (PII)
- [ ] Data anonymisation
- [ ] Data minimisation
- [ ] Data encryption
- [ ] Access control
- [ ] User consent
- [ ] Secure handling of prompts and responses

### 2.4 Inclusiveness

- [ ] Accessibility
- [ ] Supporting users with disabilities
- [ ] Language diversity
- [ ] Cultural diversity
- [ ] Inclusive application design

### 2.5 Transparency

- [ ] Explainable AI
- [ ] Model interpretability
- [ ] Communicating model limitations
- [ ] Disclosing AI-generated content
- [ ] Informing users when they interact with AI

### 2.6 Accountability

- [ ] Human oversight
- [ ] Responsibility for AI decisions
- [ ] Auditing
- [ ] Governance
- [ ] Decision review mechanisms
- [ ] Human-in-the-loop systems

### 2.7 Generative AI safety

- [ ] Hallucinations
- [ ] Harmful content
- [ ] Misinformation
- [ ] Prompt injection
- [ ] Jailbreak attempts
- [ ] Content filtering
- [ ] Grounding
- [ ] Safety guardrails

### Example exam scenarios

| Scenario | Principle |
|---|---|
| A recruitment model discriminates against women | Fairness |
| A chatbot exposes customer information | Privacy and security |
| An application supports screen readers | Inclusiveness |
| A bank explains why an AI system rejected a loan | Transparency |
| A human reviews automated loan decisions | Accountability |
| A self-driving system handles unexpected obstacles | Reliability and safety |

---

## 3. Generative AI and AI Models ⭐

### 3.1 Generative AI fundamentals

- [ ] What is generative AI?
- [ ] How generative AI generates content
- [ ] Large language models (LLMs)
- [ ] Small language models (SLMs)
- [ ] Foundation models
- [ ] Multimodal models
- [ ] Text generation
- [ ] Image generation
- [ ] Audio generation
- [ ] Code generation
- [ ] Generative AI limitations

### 3.2 How language models work

- [ ] Tokens
- [ ] Tokenisation
- [ ] Token IDs
- [ ] Vocabulary
- [ ] Embeddings
- [ ] Vector representations
- [ ] Semantic similarity
- [ ] Transformer architecture
- [ ] Attention mechanism
- [ ] Self-attention
- [ ] Next-token prediction
- [ ] Probability distributions
- [ ] Context windows
- [ ] Input and output tokens
- [ ] Model parameters and weights

### 3.3 Model training and customisation

- [ ] Pre-training
- [ ] Fine-tuning
- [ ] Instruction tuning
- [ ] Reinforcement learning from human feedback (RLHF)
- [ ] Inference
- [ ] Prompt engineering
- [ ] Grounding
- [ ] Retrieval-augmented generation (RAG)
- [ ] Fine-tuning vs RAG

### 3.4 Types of AI models

| Model type | Purpose |
|---|---|
| Language model | Text generation and reasoning |
| Embedding model | Converting content into vectors |
| Multimodal model | Processing multiple input modalities |
| Image-generation model | Creating images |
| Speech recognition model | Converting speech into text |
| Speech synthesis model | Converting text into speech |
| Reasoning model | Solving complex reasoning tasks |
| Classification model | Assigning categories |

### 3.5 Model selection

- [ ] Model capabilities
- [ ] Model size
- [ ] Supported input modalities
- [ ] Supported output modalities
- [ ] Context window
- [ ] Response quality
- [ ] Accuracy
- [ ] Latency
- [ ] Throughput
- [ ] Cost
- [ ] Regional availability
- [ ] Data residency requirements
- [ ] Open-weight vs proprietary models

### 3.6 Model configuration parameters ⭐

| Parameter | Purpose |
|---|---|
| Temperature | Controls randomness during sampling |
| Top-P | Restricts sampling to a cumulative probability range |
| Maximum output tokens | Limits response length |
| Frequency penalty | Discourages repeated tokens based on frequency |
| Presence penalty | Discourages reuse of previously generated tokens |
| Stop sequences | Specifies when generation should stop |
| Seed | Can improve reproducibility where supported |
| System instructions | Defines desired behaviour |
| Context window | Determines how much context a model can process |

Understand which parameters to change for different requirements and that parameter support varies by model.

### 3.7 Model deployment concepts

- [ ] Model catalogue
- [ ] Model selection
- [ ] Model deployment
- [ ] Deployment names
- [ ] Model endpoints
- [ ] Model versions
- [ ] Standard deployments
- [ ] Global deployments
- [ ] Data zone deployments
- [ ] Provisioned throughput
- [ ] Serverless model deployment concepts
- [ ] Quotas and rate limits
- [ ] Tokens per minute (TPM)
- [ ] Requests per minute (RPM)
- [ ] Pay-as-you-go pricing concepts

Microsoft explicitly includes generative model behaviour, model selection, deployment choices and configuration within the exam objectives. [Microsoft Learn](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-901?utm_source=chatgpt.com)

---

## 4. Agentic AI ⭐

### 4.1 AI agent fundamentals

- [ ] What is an AI agent?
- [ ] Generative AI vs agentic AI
- [ ] Chatbots vs AI agents
- [ ] Autonomous and semi-autonomous agents
- [ ] Single-agent systems
- [ ] Multi-agent systems at a conceptual level
- [ ] Goal-oriented execution
- [ ] Reasoning and planning
- [ ] Tool invocation
- [ ] Agent orchestration

### 4.2 Components of an AI agent

- [ ] AI model
- [ ] Instructions
- [ ] Tools
- [ ] Knowledge sources
- [ ] Memory
- [ ] Conversation history
- [ ] Context
- [ ] User messages
- [ ] Agent responses
- [ ] Actions
- [ ] Guardrails

### 4.3 Agent capabilities

- [ ] Function calling
- [ ] External API integration
- [ ] Retrieving information
- [ ] Executing tasks
- [ ] Using knowledge sources
- [ ] Maintaining conversational context
- [ ] Human approval for actions
- [ ] Selecting appropriate tools

The practical exam scope specifically identifies creating and testing a **single-agent solution**.

---

## 5. Retrieval-Augmented Generation (RAG)

RAG is covered in Microsoft's current AI concepts learning path. [Microsoft Learn](https://learn.microsoft.com/en-us/training/paths/ai-concepts/?utm_source=chatgpt.com)

### 5.1 RAG fundamentals

- [ ] What is RAG?
- [ ] Why RAG is required
- [ ] Knowledge cutoffs
- [ ] Hallucination reduction
- [ ] Grounding responses in external data
- [ ] Private and enterprise data integration

### 5.2 Data preparation

- [ ] Document ingestion
- [ ] Document parsing
- [ ] Chunking
- [ ] Chunk overlap
- [ ] Embedding generation
- [ ] Vector storage
- [ ] Indexing
- [ ] Metadata

### 5.3 Retrieval and generation

- [ ] Query embeddings
- [ ] Vector search
- [ ] Keyword search
- [ ] Semantic search
- [ ] Hybrid search
- [ ] Similarity matching
- [ ] Retrieving relevant documents
- [ ] Adding retrieved context to prompts
- [ ] Generating grounded responses
- [ ] Citations

### 5.4 RAG vs fine-tuning

| RAG | Fine-tuning |
|---|---|
| Retrieves external knowledge | Updates model weights through training |
| Suitable for frequently changing information | Suitable for adapting behaviour |
| Can provide source references | Does not inherently provide references |
| Requires retrieval infrastructure | Requires training data and training resources |

---

## 6. Natural Language Processing (NLP)

### 6.1 NLP fundamentals

- [ ] Natural language processing
- [ ] Natural language understanding (NLU)
- [ ] Natural language generation (NLG)
- [ ] Text preprocessing
- [ ] Tokenisation
- [ ] Stop words
- [ ] Stemming
- [ ] Lemmatization
- [ ] N-grams
- [ ] Word frequency
- [ ] Bag of words
- [ ] TF-IDF
- [ ] Word embeddings
- [ ] Semantic meaning

### 6.2 Text analysis capabilities ⭐

- [ ] Language detection
- [ ] Key phrase extraction
- [ ] Named entity recognition (NER)
- [ ] Entity linking
- [ ] Sentiment analysis
- [ ] Opinion mining
- [ ] Text classification
- [ ] PII detection
- [ ] Text summarisation
- [ ] Extractive summarisation
- [ ] Abstractive summarisation
- [ ] Translation
- [ ] Intent recognition
- [ ] Question answering

### Example scenarios

| Requirement | Technique |
|---|---|
| Identify whether a review is positive | Sentiment analysis |
| Extract important topics from an article | Key phrase extraction |
| Identify people, places and organisations | Named entity recognition |
| Identify a person's phone number | PII detection |
| Shorten a long article | Summarisation |
| Determine what a customer wants | Intent recognition |
| Determine the language of a document | Language detection |

---

## 7. Speech and Audio AI

### 7.1 Speech recognition

- [ ] Automatic speech recognition (ASR)
- [ ] Speech-to-text
- [ ] Audio transcription
- [ ] Real-time transcription
- [ ] Batch transcription
- [ ] Speaker diarisation
- [ ] Language identification
- [ ] Speech translation
- [ ] Recognition accuracy and confidence

### 7.2 Speech synthesis

- [ ] Text-to-speech
- [ ] Neural voices
- [ ] Voice selection
- [ ] Speech Synthesis Markup Language (SSML)
- [ ] Pitch
- [ ] Speaking rate
- [ ] Pronunciation
- [ ] Pauses and emphasis

### 7.3 Multimodal audio

- [ ] Audio input to generative models
- [ ] Spoken prompts
- [ ] Audio understanding
- [ ] Audio responses
- [ ] Voice assistants
- [ ] Conversational voice agents
- [ ] Speech-to-speech interactions

---

## 8. Computer Vision

### 8.1 Image fundamentals

- [ ] Pixels
- [ ] Image resolution
- [ ] RGB colour channels
- [ ] Grayscale images
- [ ] Image representation as numerical arrays
- [ ] Image filtering
- [ ] Convolutional neural networks (CNNs)
- [ ] Vision transformers
- [ ] Multimodal vision models

### 8.2 Computer vision workloads ⭐

- [ ] Image classification
- [ ] Object detection
- [ ] Bounding boxes
- [ ] Image segmentation
- [ ] Semantic segmentation
- [ ] Instance segmentation
- [ ] Image captioning
- [ ] Image tagging
- [ ] Optical character recognition (OCR)
- [ ] Face detection
- [ ] Visual question answering
- [ ] Image similarity
- [ ] Video analysis

### Important differences

| Technique | Output |
|---|---|
| Image classification | What is in the image |
| Object detection | What objects exist and where |
| Semantic segmentation | A category for each pixel |
| Instance segmentation | Individual objects separated at pixel level |
| OCR | Text extracted from an image |
| Image captioning | Natural-language description |
| Image generation | A newly generated image |

### 8.3 Generative image models

- [ ] Text-to-image generation
- [ ] Image-to-image generation
- [ ] Diffusion model basics
- [ ] Image editing
- [ ] Image prompt engineering
- [ ] Image size and quality settings
- [ ] Image generation limitations
- [ ] Responsible image generation

---

## 9. AI-Powered Information Extraction

### 9.1 Data types

- [ ] Structured data
- [ ] Semi-structured data
- [ ] Unstructured data
- [ ] Documents
- [ ] Forms
- [ ] Images
- [ ] Audio
- [ ] Video

### 9.2 Document intelligence

- [ ] OCR
- [ ] Document layout analysis
- [ ] Key-value pair extraction
- [ ] Table extraction
- [ ] Checkbox and selection mark detection
- [ ] Invoice processing
- [ ] Receipt processing
- [ ] Identity document processing
- [ ] Document classification
- [ ] Prebuilt extraction models
- [ ] Custom extraction models

### 9.3 Multimodal information extraction

- [ ] Extracting fields from documents
- [ ] Extracting information from images
- [ ] Extracting information from audio
- [ ] Extracting information from videos
- [ ] Defining extraction schemas
- [ ] Structured JSON output
- [ ] Confidence scores
- [ ] Validating extracted information

---

# Part 2 — Implement AI Solutions Using Microsoft Foundry (55–60%)

**This is the most important section of AI-901.**

Microsoft explicitly covers practical application development across generative AI, agents, language, speech, vision and information extraction. [Microsoft Learn](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-901?utm_source=chatgpt.com)

## 10. Azure Fundamentals for AI Development

### 10.1 Azure resources

- [ ] Azure subscriptions
- [ ] Resource groups
- [ ] Azure resources
- [ ] Azure regions
- [ ] Azure portal
- [ ] Resource creation
- [ ] Resource management
- [ ] Cloud compute
- [ ] Cloud storage
- [ ] Azure Blob Storage
- [ ] Resource costs and quotas

### 10.2 Authentication and authorisation

- [ ] Authentication vs authorisation
- [ ] Microsoft Entra ID
- [ ] API keys
- [ ] Access tokens
- [ ] Managed identities
- [ ] Role-based access control (RBAC)
- [ ] `DefaultAzureCredential`
- [ ] Environment variables
- [ ] Azure Key Vault basics

### 10.3 Developer tools

- [ ] REST APIs
- [ ] HTTP GET and POST
- [ ] HTTP headers
- [ ] Request bodies
- [ ] JSON
- [ ] API endpoints
- [ ] SDKs
- [ ] Azure CLI
- [ ] Azure CLI authentication
- [ ] HTTP status codes
- [ ] Error handling

---

## 11. Microsoft Foundry ⭐⭐⭐

### 11.1 Foundry fundamentals

- [ ] What is Microsoft Foundry?
- [ ] Microsoft Foundry portal
- [ ] Foundry resources
- [ ] Foundry projects
- [ ] Foundry Models
- [ ] Foundry Tools
- [ ] Foundry Agent Service
- [ ] Microsoft Foundry IQ
- [ ] Model catalogue
- [ ] Project endpoints
- [ ] Service endpoints

### 11.2 Creating and managing projects

- [ ] Create a Foundry resource
- [ ] Create a Foundry project
- [ ] Select a subscription
- [ ] Select a resource group
- [ ] Select a region
- [ ] Configure project access
- [ ] Locate project endpoints
- [ ] Manage project resources

### 11.3 Model deployment

- [ ] Browse the model catalogue
- [ ] Compare models
- [ ] Select an appropriate model
- [ ] Deploy a model
- [ ] Configure deployment settings
- [ ] Understand deployment names
- [ ] Retrieve endpoints
- [ ] Test deployed models
- [ ] Manage deployments
- [ ] Delete deployments
- [ ] Understand quota-related errors

### 11.4 Foundry playgrounds

- [ ] Chat playground
- [ ] Model testing
- [ ] System instructions
- [ ] User messages
- [ ] Model parameters
- [ ] Conversation history
- [ ] Multimodal inputs
- [ ] Testing agent behaviour
- [ ] Reviewing generated code samples

---

## 12. Prompt Engineering ⭐⭐⭐

### 12.1 Prompt components

- [ ] System prompts
- [ ] User prompts
- [ ] Assistant messages
- [ ] Instructions
- [ ] Context
- [ ] Examples
- [ ] Constraints
- [ ] Output format

### 12.2 Prompting techniques

- [ ] Zero-shot prompting
- [ ] One-shot prompting
- [ ] Few-shot prompting
- [ ] Role prompting
- [ ] Contextual prompting
- [ ] Task decomposition
- [ ] Structured output prompting
- [ ] Iterative prompt refinement
- [ ] Grounded prompting
- [ ] Multimodal prompting

### 12.3 Effective prompt design

- [ ] Giving clear instructions
- [ ] Providing relevant context
- [ ] Specifying the intended audience
- [ ] Specifying response length
- [ ] Requesting JSON responses
- [ ] Defining response tone
- [ ] Using delimiters
- [ ] Providing examples
- [ ] Reducing ambiguity
- [ ] Handling missing information
- [ ] Reducing hallucinations

---

## 13. Building Generative AI Applications Using Python ⭐⭐⭐

### 13.1 Python prerequisites

- [ ] Variables and data types
- [ ] Lists
- [ ] Dictionaries
- [ ] Functions
- [ ] Conditional statements
- [ ] Loops
- [ ] Importing packages
- [ ] Classes and objects
- [ ] Exception handling
- [ ] Environment variables
- [ ] Reading files
- [ ] JSON parsing
- [ ] Basic asynchronous programming

### 13.2 Relevant Python packages

Be familiar with the purpose and usage patterns of these packages.

| Package | Purpose |
|---|---|
| `azure-ai-projects` | Working with Foundry projects |
| `azure-identity` | Azure authentication |
| `openai` | Interacting with compatible deployed models |
| `azure-cognitiveservices-speech` | Speech recognition and synthesis |
| `azure-ai-textanalytics` | Azure Language text analysis |
| `azure-ai-contentunderstanding` | Content Understanding operations |
| `python-dotenv` | Loading environment variables |
| `requests` | Calling REST APIs |
| `json` | Processing JSON data |
| `base64` | Encoding binary input |

These are preparation recommendations. Microsoft doesn't publish a mandatory package-by-package memorisation list.

### 13.3 Building a chat client

- [ ] Install required dependencies
- [ ] Import SDK classes
- [ ] Configure authentication
- [ ] Configure the project endpoint
- [ ] Initialise the project client
- [ ] Obtain a model client
- [ ] Specify the deployment name
- [ ] Send system instructions
- [ ] Send user input
- [ ] Generate responses
- [ ] Extract response text
- [ ] Maintain conversation history
- [ ] Handle streaming responses
- [ ] Handle API errors
- [ ] Read token usage information

### 13.4 API concepts

- [ ] Responses API
- [ ] Chat Completions API
- [ ] Message roles
- [ ] Input and output structures
- [ ] Streaming vs non-streaming
- [ ] Authentication headers
- [ ] Model configuration
- [ ] Structured responses

---

## 14. Building AI Agents Using Microsoft Foundry ⭐⭐⭐

### 14.1 Creating an agent in the portal

- [ ] Create an agent
- [ ] Select a deployed model
- [ ] Configure the agent name
- [ ] Write agent instructions
- [ ] Add tools
- [ ] Add knowledge sources
- [ ] Test the agent
- [ ] Review responses
- [ ] Refine instructions

### 14.2 Agent tools

- [ ] File search
- [ ] Code interpreter
- [ ] Function tools
- [ ] Web search concepts
- [ ] External APIs
- [ ] Knowledge retrieval
- [ ] Tool selection
- [ ] Tool execution

### 14.3 Building an agent client in Python

- [ ] Authenticate with Azure
- [ ] Connect to a Foundry project
- [ ] Create or retrieve an agent
- [ ] Initialise a conversation
- [ ] Send user messages
- [ ] Invoke the agent
- [ ] Retrieve agent responses
- [ ] Maintain conversational state
- [ ] Handle tool calls
- [ ] Handle failures
- [ ] Clean up resources

### 14.4 Microsoft Foundry IQ

- [ ] Knowledge bases
- [ ] Knowledge sources
- [ ] Connecting enterprise data
- [ ] Grounding agents
- [ ] Retrieving relevant information
- [ ] Generating source-backed answers

---

## 15. Implementing Text Analysis Solutions

- [ ] Azure Language capabilities
- [ ] Text analysis using generative models
- [ ] Creating a text analysis client
- [ ] Authenticating the client
- [ ] Submitting text documents
- [ ] Detecting language
- [ ] Extracting key phrases
- [ ] Recognising entities
- [ ] Analysing sentiment
- [ ] Detecting PII
- [ ] Summarising text
- [ ] Interpreting confidence scores
- [ ] Processing structured results
- [ ] Analysing multiple documents

**Practical exercise:** Build an application that accepts customer reviews and returns sentiment, important phrases and recognised entities.

---

## 16. Implementing Speech Solutions

### 16.1 Azure Speech in Foundry Tools

- [ ] Configure Azure Speech
- [ ] Install the Speech SDK
- [ ] Configure authentication
- [ ] Configure audio input
- [ ] Configure recognition language
- [ ] Create a speech recogniser
- [ ] Recognise microphone input
- [ ] Recognise audio files
- [ ] Create a speech synthesiser
- [ ] Select a voice
- [ ] Convert text into audio
- [ ] Handle speech recognition errors

### 16.2 Multimodal speech applications

- [ ] Deploy an audio-capable model
- [ ] Read audio files
- [ ] Encode audio input
- [ ] Submit spoken prompts
- [ ] Generate responses
- [ ] Process audio responses
- [ ] Understand conversational voice agents

**Practical exercise:** Build a voice assistant that accepts a spoken question, generates an AI response and reads it aloud.

---

## 17. Implementing Computer Vision Solutions

### 17.1 Image understanding

- [ ] Deploy a vision-capable model
- [ ] Submit an image URL
- [ ] Submit a local image
- [ ] Encode an image using Base64
- [ ] Combine text and image inputs
- [ ] Generate image descriptions
- [ ] Ask questions about images
- [ ] Extract text from images
- [ ] Interpret visual information
- [ ] Process vision model responses

### 17.2 Image generation

- [ ] Select an image-generation model
- [ ] Deploy the model
- [ ] Create image prompts
- [ ] Configure image-generation parameters
- [ ] Generate an image
- [ ] Process generated image data
- [ ] Save generated images
- [ ] Handle content restrictions

**Practical exercise:** Build an application that analyses an uploaded image and generates a description, then uses that description to create a new image.

---

## 18. Azure Content Understanding ⭐⭐⭐

Microsoft explicitly includes Azure Content Understanding for documents, forms, images, audio and video in AI-901. [Microsoft Learn](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-901?utm_source=chatgpt.com)

### 18.1 Fundamentals

- [ ] Azure Content Understanding
- [ ] Content analysers
- [ ] Prebuilt analysers
- [ ] Custom analysers
- [ ] Extraction schemas
- [ ] Field definitions
- [ ] Field data types
- [ ] Structured outputs
- [ ] Confidence scores

### 18.2 Document extraction

- [ ] PDF processing
- [ ] Invoice extraction
- [ ] Receipt extraction
- [ ] Form extraction
- [ ] Key-value pairs
- [ ] Tables
- [ ] Document layouts
- [ ] Extracting specific fields

### 18.3 Image extraction

- [ ] Image descriptions
- [ ] Visual field extraction
- [ ] Extracting text from images
- [ ] Extracting structured attributes

### 18.4 Audio extraction

- [ ] Audio transcription
- [ ] Speaker identification concepts
- [ ] Conversation analysis
- [ ] Extracting important information
- [ ] Call summaries
- [ ] Extracting action items

### 18.5 Video extraction

- [ ] Video summaries
- [ ] Scene analysis
- [ ] Visual information extraction
- [ ] Audio information extraction
- [ ] Timestamped information
- [ ] Extracting structured fields

### 18.6 Developing an extraction application

- [ ] Connect to Content Understanding
- [ ] Configure authentication
- [ ] Define an analyser
- [ ] Define a schema
- [ ] Submit content
- [ ] Handle long-running operations
- [ ] Retrieve analysis results
- [ ] Parse JSON responses
- [ ] Extract individual fields
- [ ] Validate extracted data

**Practical exercise:** Build an application that reads an invoice and returns the following structured information.

```json
{
  "invoice_number": "INV-1024",
  "vendor": "ABC Electronics",
  "invoice_date": "2026-12-20",
  "total_amount": 12500,
  "currency": "INR"
}
```

---

# 19. Azure Services You Should Know

Memorise the purpose of each service and understand when to select it.

| Service | Purpose | Study priority |
|---|---|---|
| Microsoft Foundry | Developing and managing AI solutions | Very high |
| Foundry Models | Discovering and deploying models | Very high |
| Foundry Agent Service | Creating AI agents | Very high |
| Azure OpenAI | Using OpenAI models in Azure | Very high |
| Azure Content Understanding | Multimodal information extraction | Very high |
| Azure Speech | Speech recognition and synthesis | Very high |
| Azure Language | NLP and text analysis | High |
| Microsoft Foundry IQ | Grounding AI with knowledge sources | High |
| Azure AI Search | Search and retrieval for AI applications | High |
| Azure Vision | Image analysis | High |
| Azure Document Intelligence | Document and form processing | Medium |
| Azure AI Content Safety | Detecting harmful content | Medium |
| Azure Translator | Language translation | Medium |
| Azure Machine Learning | Training and managing ML models | Low |
| Azure Blob Storage | Storing files and unstructured data | Medium |
| Microsoft Entra ID | Identity and authentication | High |
| Azure Key Vault | Managing secrets | Medium |

The priorities above are my preparation recommendations, not individually published Microsoft exam weights.

---

# 20. Official Microsoft Learning Paths

Microsoft currently provides two relevant self-paced learning paths containing **15 modules in total**. [Microsoft Learn](https://learn.microsoft.com/en-us/training/paths/ai-concepts/?utm_source=chatgpt.com)

## Learning Path 1 — AI Concepts

[Start the official Microsoft Learn course](https://learn.microsoft.com/en-us/training/paths/ai-concepts/)

| Module | Topic |
|---|---|
| 1 | Introduction to AI concepts |
| 2 | Generative AI and agents |
| 3 | Natural language processing |
| 4 | AI speech concepts |
| 5 | Computer vision concepts |
| 6 | AI-powered information extraction |
| 7 | Retrieval-augmented generation |

## Learning Path 2 — AI Applications and Agents in Azure

[Start the official Microsoft Learn course](https://learn.microsoft.com/en-us/training/paths/get-started-ai-apps-agents/)

| Module | Topic |
|---|---|
| 1 | Getting started with AI in Azure |
| 2 | Generative AI and agents in Azure |
| 3 | Text analysis in Azure |
| 4 | Speech in Azure |
| 5 | Computer vision in Azure |
| 6 | AI-powered information extraction in Azure |
| 7 | Microsoft Foundry IQ |
| 8 | Voice agents in Microsoft Foundry |

## Other official resources

- [Official AI-901 exam syllabus](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-901)
- [AI-901 exam registration and practice assessment](https://learn.microsoft.com/en-in/credentials/certifications/exams/ai-901/)
- [Microsoft Azure AI Fundamentals certification](https://learn.microsoft.com/en-us/credentials/certifications/azure-ai-fundamentals/)
- [Microsoft Foundry portal](https://ai.azure.com/)

---

# 21. What You Don't Need to Study in Depth

These subjects are useful for becoming an AI engineer but aren't explicitly required as advanced topics in the AI-901 blueprint.

- Linear algebra and calculus
- Gradient descent mathematics
- Backpropagation derivations
- Implementing neural networks from scratch
- Advanced PyTorch and TensorFlow
- Advanced ML evaluation mathematics
- Training LLMs from scratch
- Distributed model training
- GPU optimisation
- Advanced MLOps
- Kubernetes deployment
- LangChain and LangGraph
- Advanced multi-agent architectures
- MCP server development
- Advanced vector database algorithms

Microsoft notes that related topics can still appear, so treat this as guidance on where to limit your study time. [Microsoft Learn](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-901?utm_source=chatgpt.com)

---

# 22. Recommended 10-Day Preparation Plan

Considering your existing experience with Python, Azure, LLM integration, MCP and AI agents at MSCI, I would recommend the following schedule.

| Day | Topics | Study time |
|---|---|---:|
| 1 | AI fundamentals, ML basics and responsible AI | 2 hrs |
| 2 | Generative AI, transformers, embeddings and model parameters | 2 hrs |
| 3 | Agents, RAG and prompt engineering | 2 hrs |
| 4 | NLP and speech concepts | 2 hrs |
| 5 | Computer vision and information extraction | 2 hrs |
| 6 | Microsoft Foundry, projects and model deployment | 3 hrs |
| 7 | Python SDK, chat clients and agent development | 3 hrs |
| 8 | Text, speech and vision applications | 3 hrs |
| 9 | Content Understanding and Foundry IQ | 3 hrs |
| 10 | Practice assessments and revision | 3 hrs |
| **Total** | | **25 hrs** |

## My recommendation for you

Given your development background, spend approximately:

- **15%** on AI and machine learning fundamentals.
- **10%** on responsible AI.
- **15%** on NLP, speech and computer vision concepts.
- **40%** on Microsoft Foundry and practical implementations.
- **20%** on practice questions and revision.

Your biggest potential knowledge gaps are likely to be **Microsoft-specific SDKs, Foundry deployment options, Azure Content Understanding, Azure Speech and responsible AI scenario questions**.

I would aim for consistently scoring **85–90% on practice assessments** before taking the actual exam. That's a recommended preparation target, separate from Microsoft's official passing score.

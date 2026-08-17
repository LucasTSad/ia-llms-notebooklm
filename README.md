# 🤖 Inteligência Artificial e LLMs — NotebookLM

## 🔗  Link do projeto NotebookLM
> https://notebook.google.com/notebook/2a809c4d-eb52-4eb9-bc9c-f8edfbc0675d

## 🎯 Contexto e objetivos

Este projeto foi desenvolvido como parte de um desafio da DIO com o objetivo de utilizar o NotebookLM como ferramenta de aprendizagem ativa.
O tema escolhido foi **Inteligência Artificial e Large Language Models (LLMs)**, buscando compreender a evolução e os principais conceitos relacionados a Machine Learning, Deep Learning, NLP, Transformers e LLMs.

### Objetivos

- Compreender os fundamentos de Inteligência Artificial;
- Entender a evolução de Machine Learning até os LLMs;
- Estudar como redes neurais e Deep Learning funcionam;
- Compreender a arquitetura Transformer;
- Entender como LLMs são treinados e utilizados;
- Utilizar engenharia de prompts para aprofundar o aprendizado;
- Identificar limitações das fontes e das respostas geradas;
- Consolidar o conhecimento em um miniguia de estudos reutilizável.


## 📖 Fontes utilizadas

Foram selecionadas cinco fontes abertas com diferentes níveis de abordagem, buscando construir uma sequência de aprendizado desde os fundamentos de Machine Learning até os Large Language Models.

| Fonte                                 | Tema principal                    | Link |
|---------------------------------------|-----------------------------------|------|
| Google Machine Learning Crash Course  | Fundamentos de Machine Learning   | https://developers.google.com/machine-learning/crash-course |
| Stanford CS229                        | Machine Learning acadêmico        | https://cs229.stanford.edu/ |
| Deep Learning Book                    | Redes Neurais e Deep Learning     | https://www.deeplearningbook.org/ |
| Hugging Face LLM Course               | NLP, Transformers e LLMs          | https://huggingface.co/learn/llm-course/ |
| Attention Is All You Need             | Arquitetura Transformer           | https://arxiv.org/abs/1706.03762 |


## 🤖 Engenharia de Prompts

Os prompts foram desenvolvidos de forma progressiva. Cada resposta foi analisada para identificar lacunas, simplificações ou conceitos que precisavam de maior aprofundamento.
Esse processo permitiu utilizar o NotebookLM não apenas como ferramenta de consulta, mas como uma ferramenta de aprendizagem ativa.

## 🧠 Metodologia

A pesquisa foi realizada de forma progressiva utilizando o NotebookLM.
O processo seguiu três etapas principais:

1. **Exploração:** identificação dos principais conceitos relacionados à IA e LLMs;
2. **Aprofundamento:** criação de novos prompts a partir das lacunas encontradas nas respostas anteriores;
3. **Consolidação:** organização dos conhecimentos obtidos em um miniguia, glossário e prompts reutilizáveis.

As limitações encontradas durante o processo foram registradas como
"cicatrizes", documentando o problema identificado e a melhoria aplicada
no prompt seguinte.

## 📚 Como o NotebookLM foi utilizado
* As fontes selecionadas foram adicionadas ao notebook;
* Os prompts foram executados utilizando essas fontes como contexto;
* As respostas foram analisadas criticamente;
* As lacunas encontradas orientaram os prompts seguintes;
* O conteúdo final foi consolidado a partir desse processo.

---

### Prompt 1 — Mapeamento inicial: entendendo o panorama

#### Objetivo

Obter uma visão geral dos principais conceitos e compreender como Machine Learning, Deep Learning, NLP, Transformers e LLMs se relacionam.

#### Prompt utilizado

> Com base exclusivamente nas fontes deste notebook, faça um mapa geral dos principais conceitos de Inteligência Artificial abordados. Organize a resposta em uma sequência lógica, mostrando como Machine Learning, Deep Learning, redes neurais, NLP, Transformers e LLMs se relacionam. Para cada etapa, explique brevemente o que é e por que ela é importante para entender a próxima.

#### Evidências

![Resposta do Prompt 1](docs/prompts/1/prompt1.1.png)

![Resposta do Prompt 1](docs/prompts/1/prompt1.2.png)

![Resposta do Prompt 1](docs/prompts/1/prompt1.3.png)

![Resposta do Prompt 1](docs/prompts/1/prompt1.4.png)

![Resposta do Prompt 1](docs/prompts/1/prompt1.5.png)

#### Cicatriz

**Problema encontrado:**  
A primeira resposta apresentou uma progressão correta entre Machine Learning, Deep Learning, NLP, Transformers e LLMs, porém simplificou a transição entre esses conceitos e não destacou alguns intermediários importantes, como embeddings, language models, RNNs, LSTMs e Attention.

**Melhoria aplicada:**  
O próximo prompt foi elaborado para identificar os conhecimentos necessários antes de estudar Transformers e LLMs, buscando preencher essas lacunas.


---

### Prompt 2 — Construindo a sequência de conhecimentos: do ML aos LLMs

#### Objetivo

Aprofundar a evolução dos conceitos e identificar os conhecimentos intermediários necessários para compreender Transformers e LLMs.

#### Prompt utilizado

> A resposta anterior apresentou uma visão geral, mas quero aprofundar a sequência de conhecimentos necessária para chegar aos Transformers e LLMs.
>
> Com base exclusivamente nas fontes deste notebook, identifique os principais conhecimentos que preciso dominar antes de estudar Transformers e LLMs.
>
> Organize em uma sequência lógica, incluindo Machine Learning, redes neurais, Deep Learning, NLP, embeddings, language models, RNNs/LSTMs, attention e Transformers.
>
> Para cada conceito, explique:
> 1. O que é;
> 2. Por que surgiu;
> 3. Qual problema resolve;
> 4. Qual relação possui com o próximo conceito;
> 5. Qual fonte apresenta esse conteúdo.
>
> No final, mostre essa evolução em uma sequência simples:
>
> Conceito A → Conceito B → Conceito C → ... → LLM
>
> Utilize somente informações presentes nas fontes e indique quando algum conceito não estiver suficientemente coberto por elas.

#### Evidências

![Resposta do Prompt 2](docs/prompts/2/prompt2.1.png)

![Resposta do Prompt 2](docs/prompts/2/prompt2.2.png)

![Resposta do Prompt 2](docs/prompts/2/prompt2.3.png)

![Resposta do Prompt 2](docs/prompts/2/prompt2.4.png)

![Resposta do Prompt 2](docs/prompts/2/prompt2.5.png)

![Resposta do Prompt 2](docs/prompts/2/prompt2.6.png)

![Resposta do Prompt 2](docs/prompts/2/prompt2.7.png)

![Resposta do Prompt 2](docs/prompts/2/prompt2.8.png)

![Resposta do Prompt 2](docs/prompts/2/prompt2.9.png)

#### Cicatriz

**Problema encontrado:**  
A resposta apresentou uma evolução muito mais completa até os LLMs, mas simplificou algumas relações históricas e técnicas, principalmente a origem do mecanismo de Attention e a relação entre Transformers e LLMs. Além disso, ainda não explicou como um modelo de linguagem aprende seus parâmetros durante o treinamento.

**Melhoria aplicada:**  
Foi criado um novo prompt focado no processo de treinamento e inferência de LLMs, abordando dataset, tokenização, embeddings, previsão do próximo token, função de perda, backpropagation, gradient descent, atualização dos pesos e geração de texto.


---

### Prompt 3 — Entendendo como um LLM aprende: do texto ao modelo treinado

#### Objetivo

Compreender o processo de treinamento de um modelo de linguagem, desde os dados até a inferência.

#### Prompt utilizado

> Agora quero entender como um modelo de linguagem realmente aprende.
>
> Com base exclusivamente nas fontes deste notebook, explique passo a passo o processo de transformação de um conjunto de textos em um modelo de linguagem treinado.
>
> Comece com os dados e explique, em ordem:
>
> 1. Dataset e preparação dos dados;
> 2. Tokenização;
> 3. Embeddings;
> 4. Entrada dos tokens no modelo;
> 5. Previsão do próximo token;
> 6. Função de perda (loss);
> 7. Backpropagation;
> 8. Gradient descent e atualização dos parâmetros;
> 9. Repetição do treinamento;
> 10. Inferência e geração de texto.
>
> Explique também:
> - o que são parâmetros e pesos;
> - por que o modelo precisa de bilhões de parâmetros;
> - o que significa "treinar" um LLM;
> - a diferença entre treinamento e inferência;
> - por que prever o próximo token permite que o modelo aprenda padrões da linguagem.
>
> No final, apresente todo o processo em um fluxograma simples:
>
> Texto → Tokenização → Embeddings → Transformer → Predição → Loss → Backpropagation → Atualização dos pesos → Repetição → Modelo treinado → Inferência
>
> Utilize somente informações presentes nas fontes e indique quais conceitos não estiverem suficientemente explicados por elas.

#### Evidências

![Resposta do Prompt 3](docs/prompts/3/prompt3.1.png)

![Resposta do Prompt 3](docs/prompts/3/prompt3.2.png)

![Resposta do Prompt 3](docs/prompts/3/prompt3.3.png)

![Resposta do Prompt 3](docs/prompts/3/prompt3.4.png)

![Resposta do Prompt 3](docs/prompts/3/prompt3.5.png)

#### Cicatriz

**Problema encontrado:**  
As fontes permitem compreender o fluxo geral de treinamento de um LLM, mas não explicam em profundidade como o Transformer processa os tokens internamente nem como o mecanismo de Self-Attention utiliza Query, Key e Value para determinar as relações entre os tokens. Também ficou pouco detalhada a diferença entre os componentes do Transformer durante esse processamento.

**Melhoria aplicada:**  
Foi elaborado um novo prompt para investigar especificamente o funcionamento interno do Transformer e do mecanismo de Self-Attention, aprofundando Query, Key, Value, cálculo da atenção, Multi-Head Attention, Positional Encoding e o fluxo de informações dentro da arquitetura.


---

### Prompt 4 — Desmontando o Transformer: entendendo Self-Attention

#### Objetivo

Investigar o funcionamento interno da arquitetura Transformer e compreender como o mecanismo de Self-Attention processa as relações entre os tokens.

#### Deep Research e fontes adicionais

O Deep Research foi utilizado neste momento para identificar fontes
técnicas complementares que não estavam suficientemente presentes nas
fontes iniciais.

**Prompt utilizado:**
> Faça uma pesquisa profunda sobre a arquitetura Transformer e seu papel nos Large Language Models. Priorize papers acadêmicos, universidades e documentação técnica confiável. Procure materiais que expliquem em detalhes Self-Attention, Query, Key, Value, Scaled Dot-Product Attention, Multi-Head Attention, Positional Encoding, Feed-Forward Networks, Residual Connections, Layer Normalization, Encoder e Decoder. Inclua também materiais que expliquem matematicamente e visualmente esses conceitos. Priorize fontes gratuitas, PDFs, cursos e vídeos.

**Fontes encontradas:**
- [What is SwiGLU, and why is it common in modern LLM feed-forward layers?]
> https://sebastianraschka.com/faq/docs/swiglu-modern-llms.html 
- [Peri-LN: Revisiting Layer Normalization in the Transformer Architecture - arXiv]
> https://arxiv.org/html/2502.02732v1 
- [RoFormer: Enhanced Transformer with Rotary Position Embedding - ar5iv]
> https://ar5iv.labs.arxiv.org/html/2104.09864 
- [Grouped-Query Attention (GQA) - rasbt/LLMs-from-scratch - GitHub]
> https://github.com/rasbt/LLMs-from-scratch/blob/main/ch04/04_gqa/README.md 


#### Prompt utilizado

>Quero compreender o funcionamento interno de um Transformer em nível técnico.
>
>Com base exclusivamente nas fontes deste notebook, explique passo a passo o que acontece quando uma sequência de tokens entra em um Transformer.
>
>Explique detalhadamente:
>
>1. Tokenização e embeddings;
>2. Positional Encoding;
>3. Query, Key e Value;
>4. Cálculo do Self-Attention;
>5. Scaled Dot-Product Attention;
>6. Máscaras de atenção;
>7. Multi-Head Attention;
>8. Feed-Forward Network;
>9. Residual Connections;
>10. Layer Normalization;
>11. Como esses componentes são combinados em um Transformer;
>12. Como o Transformer produz uma representação usada para prever o próximo token.
>
>Para Self-Attention, explique intuitivamente e matematicamente, mostrando o significado de Q, K e V e por que a operação permite que um token considere outros tokens da sequência.
>
>Use um exemplo simples de uma frase para demonstrar como diferentes tokens podem dar diferentes níveis de atenção uns aos outros.
>
>No final, apresente o fluxo completo:
>
>Tokens → Embeddings → Positional Information → Q/K/V → Attention → Multi-Head Attention → Feed-Forward → Residual + Normalization → Próxima camada → Predição
>
>Utilize somente informações presentes nas fontes e indique explicitamente quando algum conceito não estiver suficientemente explicado nelas.

#### Evidências

![alt text](docs/prompts/4/prompt4.1.png)

![alt text](docs/prompts/4/prompt4.2.png)

![alt text](docs/prompts/4/prompt4.3.png)

![alt text](docs/prompts/4/prompt4.4.png)

![alt text](docs/prompts/4/prompt4.5.png)

![alt text](docs/prompts/4/prompt4.6.png)

![alt text](docs/prompts/4/prompt4.7.png)

![alt text](docs/prompts/4/prompt4.8.png)

#### Cicatriz

**Problema encontrado:**  
A resposta explicou bem os componentes internos do Transformer, mas misturou elementos do Transformer original com técnicas introduzidas posteriormente em arquiteturas modernas de LLMs. Além disso, algumas explicações intuitivas sobre o funcionamento da atenção podem dar a impressão de que cada cabeça possui uma função simples e explicitamente definida.

**Melhoria aplicada:** 
Foi elaborado um novo prompt para separar claramente o Transformer original apresentado em 2017 das modificações e otimizações utilizadas nos LLMs modernos, identificando quando e por que técnicas como RoPE, SwiGLU, GQA e diferentes estratégias de Layer Normalization foram introduzidas.

### Prompt 5 (Da arquitetura original aos LLMs modernos — evolução do Transformer)

#### Objetivo

Diferenciar o Transformer original apresentado em 2017 das modificações e otimizações desenvolvidas posteriormente para LLMs modernos, entendendo quais problemas motivaram essas mudanças e quais benefícios elas proporcionaram.

#### Prompt utilizado

>Quero entender como a arquitetura Transformer evoluiu desde o paper "Attention Is All You Need" até os LLMs modernos.
>
>Com base exclusivamente nas fontes deste notebook, separe claramente:
>
>1. O que fazia parte do Transformer original de 2017;
>2. Quais componentes foram modificados ou substituídos posteriormente;
>3. Quais técnicas são utilizadas em LLMs modernos.
>
>Explique especificamente a evolução de:
>
>- Positional Encoding → RoPE;
>- Feed-Forward Network → SwiGLU;
>- Multi-Head Attention → Grouped-Query Attention (GQA);
>- Layer Normalization → Pre-LN, Post-LN e Peri-LN;
>- Encoder-Decoder → arquiteturas Decoder-only utilizadas em LLMs.
>
>Para cada mudança, explique:
>- qual era a abordagem original;
>- qual problema ou limitação motivou a mudança;
>- como funciona a nova abordagem;
>- quais benefícios ela oferece;
>- em quais tipos de modelos é utilizada.
>
>No final, crie uma tabela:
>
>Componente | Transformer original | LLMs modernos | Motivo da mudança
>
>Também apresente uma linha do tempo simplificada:
>
>Transformer 2017 → melhorias arquiteturais → LLMs modernos
>
>Diferencie claramente o que está presente no paper original e o que foi desenvolvido posteriormente.
>
>Utilize somente informações presentes nas fontes e indique quando uma informação não estiver suficientemente coberta por elas.

#### Evidências

![alt text](docs/prompts/5/prompt5.1.png)

![alt text](docs/prompts/5/prompt5.2.png)

![alt text](docs/prompts/5/prompt5.3.png)

![alt text](docs/prompts/5/prompt5.4.png)

![alt text](docs/prompts/5/prompt5.5.png)

![alt text](docs/prompts/5/prompt5.6.png)

![alt text](docs/prompts/5/prompt5.7.png)

![alt text](docs/prompts/5/prompt5.8.png)

![alt text](docs/prompts/5/prompt5.9.png)

![alt text](docs/prompts/5/prompt5.10.png)

#### Cicatriz

**Problema encontrado:**  
A resposta apresentou corretamente a evolução do Transformer original para arquiteturas modernas, mas algumas relações foram simplificadas. Em especial, a transição de Encoder-Decoder para Decoder-only foi apresentada principalmente como uma questão de eficiência, sem aprofundar por que a arquitetura Decoder-only é particularmente adequada ao objetivo de previsão autoregressiva do próximo token. Além disso, algumas técnicas modernas, como RoPE, SwiGLU, GQA e Peri-LN, foram apresentadas como uma evolução linear do Transformer original, quando na prática são melhorias independentes que surgiram para resolver diferentes problemas.

**Melhoria aplicada:** 
O próximo prompt deve investigar especificamente como um Transformer Decoder-only é pré-treinado para se tornar um LLM, explicando a relação entre arquitetura, predição do próximo token, datasets, escala de parâmetros, custo computacional e processo de treinamento. Também deve diferenciar claramente arquitetura Transformer, modelo de linguagem e LLM, evitando tratar esses conceitos como sinônimos.

### Prompt 6 — Do Transformer ao LLM moderno: treinamento, alinhamento e limitações

#### Objetivo

Compreender como um Transformer, especialmente uma arquitetura Decoder-only, é transformado em um LLM moderno capaz de gerar textos, seguir instruções e conversar com usuários. Consolidar também os principais métodos de treinamento, alinhamento, aplicações e limitações dos LLMs.

#### Prompt utilizado

>Com base exclusivamente nas fontes deste notebook, explique a jornada completa desde um Transformer Decoder-only até um LLM moderno utilizado em aplicações conversacionais.
>
>Organize a explicação nas seguintes etapas:
>
>1. Transformer Decoder-only e sua relação com modelos de linguagem;
>2. Pré-treinamento (Pre-training);
>3. Predição do próximo token e função de perda;
>4. Dataset, escala de dados e parâmetros;
>5. Como o modelo passa de um Transformer para um LLM pré-treinado;
>6. Fine-tuning e Instruction Tuning;
>7. RLHF e DPO, explicando por que são utilizados;
>8. Como um LLM passa a seguir instruções e conversar com usuários;
>9. Inferência e geração de texto;
>10. Principais aplicações dos LLMs;
>11. Principais limitações e problemas, incluindo alucinações, contexto, vieses, custo computacional e avaliação.
>
>Para cada etapa, explique:
>- o que é;
>- qual problema resolve;
>- como funciona;
>- como se relaciona com a etapa anterior e posterior.
>
>Diferencie claramente:
>- Transformer;
>- modelo de linguagem;
>- LLM;
>- modelo pré-treinado;
>- modelo alinhado/instruction-tuned.
>
>No final, crie uma sequência completa:
>
>Transformer Decoder-only → Pre-training → LLM pré-treinado → Fine-tuning/Instruction Tuning → RLHF/DPO → LLM alinhado → Inferência → Aplicações
>
>Finalize com um resumo dos conhecimentos mais importantes que alguém deve dominar para compreender LLMs e indique quais conceitos ainda não estão suficientemente cobertos pelas fontes.
>
>Utilize somente informações presentes nas fontes e indique as fontes utilizadas em cada seção.

#### Evidências

![alt text](docs/prompts/6/prompt6.1.png)

![alt text](docs/prompts/6/prompt6.2.png)

![alt text](docs/prompts/6/prompt6.3.png)

![alt text](docs/prompts/6/prompt6.4.png)

![alt text](docs/prompts/6/prompt6.5.png)

![alt text](docs/prompts/6/prompt6.6.png)

![alt text](docs/prompts/6/prompt6.7.png)

![alt text](docs/prompts/6/prompt6.8.png)

![alt text](docs/prompts/6/prompt6.9.png)

![alt text](docs/prompts/6/prompt6.10.png)

![alt text](docs/prompts/6/prompt6.11.png)

#### Cicatriz

**Problema encontrado:**  
A resposta apresentou uma visão geral coerente da transformação de um Transformer em um LLM alinhado, porém simplificou alguns conceitos importantes. Em particular, tratou RLHF/DPO de maneira superficial, não explicou adequadamente como o alinhamento funciona na prática e apresentou algumas afirmações amplas, como a relação entre escala e capacidades emergentes. Além disso, as fontes não aprofundaram suficientemente conceitos importantes para aplicações modernas, como RAG, avaliação de LLMs e técnicas de redução de alucinações.

**Melhoria aplicada:** 
Como a pesquisa principal já atingiu o objetivo de construir uma visão geral de IA e LLMs, essas lacunas serão registradas como conhecimentos que podem ser estudados posteriormente, sem expandir o escopo do projeto atual. O material produzido pelos seis prompts será consolidado em um miniguia, glossário e conjunto de prompts reutilizáveis.

## 📖 Miniguia de Estudos

### 1. Fundamentos de Inteligência Artificial e Machine Learning
- Inteligência Artificial
- Machine Learning
- Aprendizado supervisionado
- Aprendizado não supervisionado
- Aprendizado por reforço

### 2. Redes Neurais e Deep Learning
- Redes neurais
- Perceptron
- Camadas e funções de ativação
- Backpropagation
- Gradient Descent
- Deep Learning

### 3. NLP e Modelos de Linguagem
- NLP
- Embeddings
- Language Models
- Tokenização
- RNNs e LSTMs
- Attention

### 4. Arquitetura Transformer
- Transformer
- Query, Key e Value
- Self-Attention
- Scaled Dot-Product Attention
- Multi-Head Attention
- Positional Encoding
- Feed-Forward Network
- Residual Connections
- Layer Normalization

### 5. Evolução do Transformer para LLMs Modernos
- Transformer original de 2017
- Decoder-only
- RoPE
- SwiGLU
- GQA
- Pre-LN, Post-LN e Peri-LN
- Eficiência e escalabilidade

### 6. Treinamento, Alinhamento e Limitações dos LLMs
- Pré-treinamento
- Predição do próximo token
- Loss
- Parâmetros e pesos
- Fine-tuning
- Instruction Tuning
- RLHF
- DPO
- Inferência
- Geração de texto
- Alucinações
- Vieses
- Janela de contexto
- Custo computacional
- Avaliação de LLMs

## 📚 Glossário

### Inteligência Artificial

**Inteligência Artificial (IA)**  
Área da computação dedicada à criação de sistemas capazes de realizar tarefas que normalmente exigem capacidades associadas à inteligência humana, como reconhecimento de padrões, tomada de decisões e compreensão de linguagem.

**Machine Learning (ML)**  
Subcampo da IA no qual modelos aprendem padrões a partir de dados, em vez de depender exclusivamente de regras programadas manualmente.

**Aprendizado Supervisionado**  
Tipo de Machine Learning no qual o modelo aprende utilizando dados de entrada associados às respostas esperadas.

**Aprendizado Não Supervisionado**  
Tipo de Machine Learning no qual o modelo busca identificar padrões ou estruturas nos dados sem receber respostas previamente definidas.

**Aprendizado por Reforço (Reinforcement Learning)**  
Método de aprendizado no qual um agente aprende a tomar decisões com base em recompensas ou penalidades recebidas ao interagir com um ambiente.

---

### Redes Neurais e Deep Learning

**Rede Neural Artificial**  
Modelo computacional formado por unidades organizadas em camadas que transformam entradas em saídas por meio de parâmetros ajustáveis.

**Perceptron**  
Unidade básica de uma rede neural capaz de receber entradas, aplicar pesos e produzir uma saída.

**Função de Ativação**  
Função aplicada às saídas de uma camada neural para introduzir não linearidade ao modelo.

**Deep Learning**  
Subcampo do Machine Learning baseado principalmente em redes neurais com múltiplas camadas, capazes de aprender representações complexas dos dados.

**Parâmetros / Pesos**  
Valores internos aprendidos pelo modelo durante o treinamento. Eles determinam como as informações são transformadas dentro da rede.

**Loss (Função de Perda)**  
Medida utilizada para quantificar o erro entre a previsão do modelo e o resultado esperado.

**Backpropagation**  
Processo utilizado para calcular como o erro deve ser propagado através da rede neural para determinar como seus parâmetros devem ser ajustados.

**Gradient Descent (Descida do Gradiente)**  
Método de otimização utilizado para atualizar os parâmetros do modelo buscando reduzir a função de perda.

---

### NLP e Modelos de Linguagem

**NLP (Natural Language Processing)**  
Área da IA dedicada ao processamento, compreensão e geração de linguagem humana por computadores.

**Token**  
Unidade de texto utilizada pelo modelo para representar uma sequência de entrada. Pode representar uma palavra, parte de uma palavra, pontuação ou outro fragmento.

**Tokenização**  
Processo de transformar texto em uma sequência de tokens que pode ser processada pelo modelo.

**Embedding**  
Representação numérica de um token ou outro tipo de dado na forma de um vetor.

**Language Model (Modelo de Linguagem)**  
Modelo capaz de aprender padrões estatísticos de sequências e estimar a probabilidade de seus próximos tokens.

**RNN (Recurrent Neural Network)**  
Arquitetura de rede neural projetada para processar sequências mantendo informações de etapas anteriores.

**LSTM (Long Short-Term Memory)**  
Tipo de RNN desenvolvido para lidar melhor com dependências de longo prazo em sequências.

**Attention (Atenção)**  
Mecanismo que permite ao modelo considerar diferentes partes de uma sequência ao produzir uma representação.

---

### Transformers

**Transformer**  
Arquitetura de rede neural baseada principalmente em mecanismos de atenção, criada para processar sequências de forma altamente paralelizável.

**Self-Attention**  
Mecanismo no qual cada token pode considerar outros tokens da própria sequência para construir uma representação contextualizada.

**Query (Q)**  
Representação que indica quais informações um token está buscando durante o mecanismo de atenção.

**Key (K)**  
Representação utilizada para determinar a relevância de um token em relação a uma Query.

**Value (V)**  
Representação que contém a informação que será agregada de acordo com os pesos de atenção calculados.

**Scaled Dot-Product Attention**  
Mecanismo que calcula a similaridade entre Queries e Keys, escala os resultados pela dimensão dos vetores e utiliza Softmax para obter os pesos de atenção.

**Multi-Head Attention (MHA)**  
Mecanismo que executa múltiplas operações de atenção em paralelo, permitindo que o modelo capture diferentes relações entre os tokens.

**Positional Encoding**  
Mecanismo utilizado para fornecer informações sobre a posição dos tokens, já que a atenção por si só não possui uma noção inerente de ordem.

**RoPE (Rotary Position Embedding)**  
Método de representação posicional que utiliza rotações dos vetores para incorporar informações de posição às representações utilizadas pela atenção.

**Feed-Forward Network (FFN)**  
Rede neural aplicada aos tokens após o processamento da atenção dentro de cada bloco Transformer.

**SwiGLU**  
Variante de Feed-Forward Network que utiliza uma estrutura com gating para controlar a passagem de informações e melhorar o desempenho de modelos modernos.

**Residual Connection**  
Conexão que adiciona a entrada de um bloco à sua saída, facilitando o fluxo de informações e gradientes em redes profundas.

**Layer Normalization (LayerNorm)**  
Técnica de normalização utilizada para estabilizar as ativações durante o treinamento.

**Post-LN**  
Estratégia na qual a normalização ocorre após a operação residual.

**Pre-LN**  
Estratégia na qual a normalização ocorre antes do módulo de atenção ou Feed-Forward.

**Peri-LN**  
Estratégia que utiliza normalização em posições periféricas dos módulos para melhorar a estabilidade em modelos de grande escala.

**Encoder**  
Componente do Transformer original responsável por construir representações da sequência de entrada.

**Decoder**  
Componente do Transformer original responsável por gerar a sequência de saída utilizando informações da entrada e da própria sequência gerada.

**Decoder-only**  
Arquitetura baseada apenas no componente Decoder, muito utilizada em LLMs autoregressivos modernos.

**GQA (Grouped-Query Attention)**  
Variação da atenção em que múltiplas cabeças de Query compartilham cabeças de Key e Value, reduzindo o custo de memória durante a inferência.

**KV Cache**  
Armazenamento das representações de Key e Value já calculadas durante a geração autoregressiva, evitando recalcular informações anteriores.

---

### LLMs

**LLM (Large Language Model)**  
Modelo de linguagem de grande escala treinado com enormes quantidades de dados e parâmetros, capaz de realizar diversas tarefas relacionadas à linguagem.

**Pre-training (Pré-treinamento)**  
Fase inicial de treinamento na qual o modelo aprende padrões gerais da linguagem a partir de grandes volumes de dados.

**Predição do Próximo Token**  
Objetivo fundamental de modelos de linguagem autoregressivos: prever qual token possui maior probabilidade de aparecer após os tokens anteriores.

**Inferência**  
Processo de utilização de um modelo já treinado para produzir previsões ou gerar respostas.

**Fine-tuning**  
Processo de treinamento adicional realizado sobre um modelo previamente treinado para adaptá-lo a uma tarefa ou conjunto de dados específico.

**Instruction Tuning**  
Tipo de ajuste fino no qual o modelo é treinado com exemplos de instruções e respostas para melhorar sua capacidade de seguir comandos.

**RLHF (Reinforcement Learning from Human Feedback)**  
Método de alinhamento que utiliza feedback humano para orientar o comportamento do modelo.

**DPO (Direct Preference Optimization)**  
Método de otimização baseado em preferências utilizado para alinhar o comportamento de modelos de linguagem sem depender do processo tradicional de RLHF.

**Alinhamento (Alignment)**  
Processo de adaptar o comportamento do modelo para que suas respostas sejam mais úteis e estejam de acordo com objetivos e preferências definidos.

**Chat Template**  
Estrutura utilizada para organizar mensagens de diferentes papéis, como usuário e assistente, antes de serem processadas pelo modelo.

**Janela de Contexto (Context Window)**  
Quantidade máxima de tokens que um modelo consegue considerar simultaneamente durante uma interação.

**Alucinação (Hallucination)**  
Situação em que um modelo gera uma informação incorreta ou inventada apresentada de maneira aparentemente convincente.

**Viés (Bias)**  
Tendência sistemática nas respostas de um modelo que pode refletir padrões presentes nos dados utilizados durante seu desenvolvimento.

**Escalabilidade**  
Capacidade de aumentar o tamanho do modelo, quantidade de dados ou recursos computacionais mantendo ganhos de desempenho.

---

### Conceitos de Arquitetura e Treinamento

**Dataset**  
Conjunto de dados utilizado para treinar, validar ou avaliar um modelo.

**Epoch**  
Uma passagem completa pelo conjunto de dados utilizado durante um processo de treinamento.

**Batch**  
Pequeno conjunto de exemplos processados pelo modelo antes de uma atualização dos parâmetros.

**Learning Rate**  
Taxa que determina o tamanho das alterações realizadas nos parâmetros durante a otimização.

**Autoregressivo**  
Processo no qual o modelo gera cada novo token utilizando os tokens anteriores como contexto.

**Causal Attention**  
Forma de atenção que impede um token de acessar informações de tokens futuros durante a geração autoregressiva.

**Softmax**  
Função que transforma valores em uma distribuição de probabilidades, frequentemente utilizada para representar as probabilidades dos possíveis próximos tokens.

**Parâmetro**  
Valor ajustável dentro do modelo que é aprendido durante o treinamento.

**Modelo Pré-treinado**  
Modelo que passou pelo treinamento inicial em grandes volumes de dados antes de receber treinamento especializado.

**Modelo Alinhado**  
Modelo que passou por etapas adicionais de treinamento destinadas a melhorar sua capacidade de seguir instruções e produzir respostas adequadas.

---

### Limitações e Aplicações

**RAG (Retrieval-Augmented Generation)**  
Técnica que combina recuperação de informações externas com geração de texto para fornecer ao modelo contexto adicional.  
*Observação: este conceito foi identificado como uma lacuna nas fontes utilizadas e não foi aprofundado nos prompts.*

**Avaliação de LLMs**  
Processo de medir o desempenho de um modelo utilizando critérios, testes ou conjuntos de dados específicos.

**Custo Computacional**  
Quantidade de recursos computacionais necessários para treinar ou executar um modelo, especialmente em arquiteturas de grande escala.

**Geração de Texto**  
Processo no qual o modelo produz uma sequência de tokens utilizando as probabilidades calculadas durante a inferência.

**Contexto**  
Informações disponíveis para o modelo durante uma determinada tarefa ou geração de texto.

## 🔄 Prompts Reutilizáveis

Durante o desenvolvimento deste projeto, foi possível identificar padrões de prompts que produziram respostas mais úteis para o estudo. Os modelos abaixo podem ser reutilizados no NotebookLM para aprofundar diferentes conceitos de Inteligência Artificial.

### 1. Aprofundar um conceito

> Com base exclusivamente nas fontes deste notebook, explique o conceito de **[CONCEITO]** de forma progressiva, começando por uma explicação intuitiva e avançando para uma explicação técnica.
>
> Explique:
> - o que é;
> - por que surgiu;
> - qual problema resolve;
> - como funciona;
> - quais são seus principais componentes;
> - como se relaciona com outros conceitos de IA.
>
> Utilize exemplos simples para facilitar a compreensão e, quando houver informações suficientes nas fontes, inclua também uma explicação matemática.
>
> Ao final, apresente um resumo dos pontos mais importantes e indique quais aspectos não estão suficientemente cobertos pelas fontes.

---

### 2. Comparar duas tecnologias

> Com base exclusivamente nas fontes deste notebook, compare **[TECNOLOGIA A]** e **[TECNOLOGIA B]**.
>
> Explique:
> - o que é cada tecnologia;
> - quando e por que surgiu;
> - qual problema cada uma resolve;
> - principais diferenças;
> - vantagens e limitações;
> - impacto no desenvolvimento de modelos modernos.
>
> Apresente uma tabela comparativa e explique por que a tecnologia mais recente foi desenvolvida.
>
> Diferencie claramente fatos presentes nas fontes de interpretações ou conclusões.

---

### 3. Entender um processo passo a passo

> Com base exclusivamente nas fontes deste notebook, explique o processo de **[PROCESSO]** passo a passo.
>
> Para cada etapa, explique:
> 1. O que acontece;
> 2. Por que essa etapa é necessária;
> 3. Qual informação entra;
> 4. Qual informação sai;
> 5. Como essa etapa se relaciona com a próxima.
>
> Utilize uma linguagem progressiva, começando pela intuição e depois apresentando os detalhes técnicos.
>
> Ao final, apresente o processo em formato de fluxo:
>
> Etapa A → Etapa B → Etapa C → Etapa D
>
> Indique também quais etapas não estão suficientemente explicadas pelas fontes.

---

### 4. Investigar uma lacuna identificada

> Durante meus estudos identifiquei uma lacuna sobre **[CONCEITO]**.
>
> Com base exclusivamente nas fontes deste notebook, explique o que já é possível compreender sobre esse conceito e identifique exatamente quais informações estão faltando.
>
> Separe a resposta em:
>
> **O que as fontes explicam**
>
> **O que as fontes não explicam**
>
> **O que preciso estudar posteriormente**
>
> Não invente informações para preencher as lacunas.

---

### 5. Revisão ativa

> Quero testar meu conhecimento sobre **[TEMA]**.
>
> Crie uma revisão ativa baseada exclusivamente nas fontes deste notebook.
>
> Faça:
> - 5 perguntas fáceis;
> - 5 perguntas intermediárias;
> - 5 perguntas avançadas.
>
> Não mostre as respostas inicialmente.
>
> Após as perguntas, apresente um gabarito separado com explicações curtas e indique quais conceitos cada questão avalia.
>
> Priorize perguntas que exijam compreensão e relação entre conceitos, evitando apenas definições decoradas.

---

### 6. Identificação de erros e simplificações

> Analise a explicação abaixo sobre **[CONCEITO]**:
>
> **[COLE A EXPLICAÇÃO AQUI]**
>
> Com base exclusivamente nas fontes deste notebook, identifique:
> - informações incorretas;
> - simplificações excessivas;
> - conceitos confundidos;
> - afirmações que não podem ser comprovadas pelas fontes;
> - informações importantes que foram omitidas.
>
> Para cada problema encontrado, explique como a informação deveria ser apresentada.
>
> Ao final, produza uma versão corrigida e mais precisa da explicação.

---

### 7. Construir conexões entre conceitos

> Com base exclusivamente nas fontes deste notebook, explique como **[CONCEITO A]**, **[CONCEITO B]**, **[CONCEITO C]** e **[CONCEITO D]** estão relacionados.
>
> Não explique os conceitos isoladamente. Mostre a relação de causa, dependência ou evolução entre eles.
>
> Organize como uma cadeia de conhecimento:
>
> Conceito A → Conceito B → Conceito C → Conceito D
>
> Para cada conexão, explique por que um conceito é importante para compreender o próximo.

---

### 8. Encontrar novas "cicatrizes"

> Analise criticamente a resposta anterior e procure possíveis lacunas, simplificações, ambiguidades ou informações que possam induzir a uma interpretação incorreta.
>
> Para cada problema encontrado, registre exatamente neste formato:
>
> **Problema encontrado:**  
> [descreva o problema]
>
> **Melhoria aplicada:**  
> [explique como o próximo estudo ou prompt pode corrigir ou aprofundar o problema]
>
> Caso não exista uma falha relevante, informe isso explicitamente em vez de criar uma artificialmente.

---

### 9. Criar um mapa de conhecimento

> Com base exclusivamente nas fontes deste notebook, construa um mapa de conhecimento sobre **[TEMA]**.
>
> Organize os conceitos em:
>
> **Fundamentos → Conceitos intermediários → Conceitos avançados → Aplicações**
>
> Mostre quais conceitos são pré-requisitos para compreender os demais e destaque possíveis lacunas de conhecimento.
>
> Ao final, apresente uma trilha de estudos na ordem recomendada.

---

### 10. Preparar o próximo nível de estudo

> Com base em tudo que foi estudado neste notebook sobre **[TEMA]**, identifique quais conhecimentos devo estudar em seguida para avançar do nível atual para um nível mais técnico.
>
> Separe em:
>
> **Já compreendido**
>
> **Precisa ser aprofundado**
>
> **Ainda não estudado**
>
> Para cada tópico, explique por que ele é importante e qual conhecimento prévio é necessário.
>
> Priorize os assuntos que possuem maior impacto para compreender IA e LLMs em nível técnico.

---

## 🤖 Uso de ferramentas de IA

Além do NotebookLM, o ChatGPT foi utilizado como ferramenta de assistência durante o desenvolvimento deste projeto.
O **NotebookLM** foi utilizado como principal ferramenta de aprendizagem ativa, trabalhando sobre as fontes selecionadas e apoiando a investigação dos conceitos, criação e refinamento dos prompts e identificação de lacunas no conhecimento.
O **ChatGPT** foi utilizado como apoio complementar para:

* estruturar e organizar o README;
* revisar a organização do material produzido;
* auxiliar na montagem e refinamento dos prompts utilizados no processo de investigação;
* apoiar a identificação e documentação das "cicatrizes" de aprendizagem;
* identificar possíveis lacunas ou redundâncias na documentação;
* discutir a clareza dos prompts e da apresentação do conhecimento;
* auxiliar na consolidação e apresentação final do conteúdo.

As decisões sobre o tema, seleção das fontes, objetivos de estudo, análise crítica das respostas e definição dos próximos passos foram realizadas durante o processo de aprendizagem.
Dessa forma, as ferramentas de IA foram utilizadas como **instrumentos de apoio ao aprendizado**, e não como substitutas da análise crítica e das decisões tomadas durante o projeto.

# 🏛️ Shadowhunters Second Brain: Sistema Expandido de Magia e Runas

Projeto prático desenvolvido para o desafio de projeto da **Digital Innovation One (DIO)** focado na utilização do Google NotebookLM como ferramenta de aprendizagem ativa e estruturação de conhecimento.

* [Projeto no Notebooklm](https://notebooklm.google.com/notebook/928fef4d-e33a-4982-86a9-f529f8403520)
---

## 🎯 1. Contexto e Objetivos

### Contexto
O universo das Crônicas dos Caçadores de Sombras (*Shadowhunters*), criado por Cassandra Clare, possui um sistema mitológico e mágico complexo que divide a sociedade entre Nephilim (anjos), Integrantes do Submundo (Feiticeiros, Vampiros, Lobisomens e Seelies) e Mundanos. Cada espécie possui limitações biológicas e místicas rígidas — como o fato de Feiticeiros não poderem usar Runas angélicas (sob risco de morte ou loucura).

### Objetivos de Estudo
O objetivo deste projeto foi utilizar a Inteligência Artificial do NotebookLM para criar um **"Segundo Cérebro"** místico e técnico focado nas regras de magia, feitiços e runas do Mundo das Sombras. 
Diferente de guias tradicionais que focam em personagens específicos (como Magnus Bane), este repositório visa atuar como um **motor de análise especulativa**. O foco principal é mapear as fronteiras místicas do universo e analisar cientificamente as possibilidades teóricas que ainda não foram exploradas nos livros, tais como:
* O que seria necessário (alquimia, herança genética ou pactos demônicos) para tornar viável a aplicação de uma Runa Nephilim em um Feiticeiro sem destruí-lo?
* Como a fusão entre a magia espontânea seelie e as runas angélicas se comportaria?

---

## 📚 2. Curadoria de Fontes

Para alimentar o NotebookLM e garantir precisão teórica, foram selecionadas as seguintes fontes abertas (áudio, vídeo e texto):

### 🎥 Fontes de Vídeo (Mídia e Análise)
* [Explicando o Universo de Shadowhunters](https://www.youtube.com/watch?v=VoWq2GwqKNM)
* [História e Mitologia dos Caçadores de Sombras](https://www.youtube.com/watch?v=MIray-526fQ)
* [Regras da Magia e Alianças no Mundo das Sombras](https://www.youtube.com/watch?v=GDubIuyupU0)
* [Análise de Feitiços e Marcas](https://www.youtube.com/watch?v=rfcrK_aYzSE)

### 📄 Fontes de Texto (Documentação Oficial e Lore)
* **Shadowhunters Fandom (BR):** [Portal de Magia](https://shadowhunters.fandom.com/pt-br/wiki/Magia) | [Seres do Submundo](https://shadowhunters.fandom.com/pt-br/wiki/Seres_do_Submundo) | [Mundo das Sombras](https://shadowhunters.fandom.com/pt-br/wiki/Mundo_das_Sombras) | [Guia de Feiticeiros](https://shadowhunters.fandom.com/pt-br/wiki/Feiticeiros)
* **Shadowhunters TV Fandom:** [Variantes de Magia na Linha Temporal da Série](https://shadowhunterstv.fandom.com/pt-br/wiki/Magia) | [Categoria Geral de Magia](https://shadowhunterstv.fandom.com/pt-br/wiki/Categoria:Magia)
* **Shadowhunters Oficial:** [Shadowhunters 101 - Guia Introdutório](https://shadowhunters.com/about-shadowhunters/shadowhunters-101/)
* **Idris BR (Especialistas):** [O Códex dos Caçadores de Sombras](https://idris.com.br/livros/outros/codex/) | [Pronunciamentos da Autora sobre a Clave, Remédios e Feitiços](https://idris.com.br/livros/shadowhunters-chronicles/2017/06/12/cassie-fala-sobre-clave-e-os-remedios-mundanos-e-ainda-feiticos-de-protecao-em-kit/)

---

## 🛠️ 3. Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Esta seção documenta o processo de refinamento das interações com a IA no NotebookLM para extrair análises lógicas que respeitassem o *canon* (regras oficiais) do universo.

### 🧠 Variações de Prompts e Resultados

* **Prompt Inicial (Ingênuo):** *"Como colocar uma runa em um feiticeiro?"*
  * **Resultado da IA:** "Não é possível. Feiticeiros são parte demônio e as runas são angélicas, o que causa destruição."
  * **Problema:** A IA deu uma resposta padrão bloqueante, ignorando o objetivo de exploração e engenharia mística.

* **Prompt Avançado (Roleplay & Restrição Lógica):** *"Atue como um Arcmago Alquimista do Mundo das Sombras. Com base nos textos do Códex e nas notas de Cassandra Clare fornecidas nas fontes, crie uma hipótese teórica de qual substância, catalisador místico ou feitiço de blindagem seria necessário para estabilizar a energia angélica de uma Runa Nephilim no corpo de um integrante do submundo (Feiticeiro). Foque nos mecanismos de fusão de energia (demôniaca + angélica)."*
  * **Resultado da IA:** A IA passou a analisar os componentes da água do Lago Lyn (que possui propriedades angelicais) misturada com o sangue de demônios superiores para criar um "agente de transição/amortecimento osmótico". Ela sugeriu que a runa precisaria ser desenhada com Adamas líquido modificado por magia de sangue seelie.

### 🩹 Dificuldades Encontradas (Troubleshooting)
1. **Alucinação Biográfica:** Inicialmente, o NotebookLM tendia a responder todas as dúvidas de magia citando o histórico de Magnus Bane devido à alta frequência do nome dele nos portais de fãs.
   * *Solução:* Foi adicionada uma restrição explícita no Prompt de Sistema interno do caderno: *"Ignore o histórico de Magnus Bane. Foque estritamente nas propriedades da energia mística pura e nas leis da física do Mundo das Sombras"*.
2. **Conflito Livro vs. Série de TV:** As fontes da Wiki de TV divergiam das do Códex (livros) em relação às limitações do uso de runas.
   * *Solução:* Aprendi a estruturar prompts que isolavam as fontes: *"Responda considerando estritamente as regras de magia descritas nas crônicas literárias (Idris BR/Códex)"*.

---

## 📖 4. Miniguia de Estudo (Entrega Final)

### A) Resumos Estruturados do Assunto

#### 1. A Natureza da Magia no Universo Shadowhunters
A magia é dividida fundamentalmente pela sua origem biológica e planar:
* **Magia Divina/Angélica (Raziel):** Canalizada através do metal sagrado *Adamas* e expressa na forma de Runas (Marcas) aplicadas com Estelas na peles de humanos que possuem sangue angelical (Nephilim). Concede atributos físicos aprimorados, cura e visão sobrenatural.
* **Magia Demoníaca (Demônios Maiores):** Energia caótica manipulada por Feiticeiros (híbridos mundano/demônio). Diferente dos Nephilim, necessita de linhas de feitiço, círculos de invocação, ingredientes físicos (como cinzas ou ervas) e consome a energia vital do conjurador.

#### 2. Teoria da Incompatibilidade Energética
O principal obstáculo para a inovação mística é o choque de polaridades planas (Vazio/Inferno vs. Céu/Dimensão Celestial). Quando o sangue demoníaco presente em um ser do submundo entra em contato direto com a frequência pura de uma runa angélica, ocorre uma rejeição celular e espiritual destrutiva. 

---

### B) Glossário de Conceitos Chaves

* **Adamas:** Substância mineral pura, de origem angelical, utilizada para forjar as armas (lâminas serafins) e estelas dos Caçadores de Sombras. É impenetrável e atua como o condutor perfeito de energia divina.
* **Estela:** Instrumento cilíndrico feito de Adamas usado por Nephilim para desenhar runas na pele ou em objetos.
* **Mundo das Sombras:** A camada oculta da realidade onde criaturas místicas, demônios e nefilins coexistem escondidos dos humanos comuns através de feitiços de glamour.
* **Seelies (Povo das Fadas):** Criaturas nascidas da mistura de sangue angelical e demoníaco. Possuem uma magia única ligada à natureza e, ao contrário dos feiticeiros, não são totalmente estéreis.
* **Marcas (Runas):** Símbolos antigos dados pelo Anjo Raziel. Cada runa altera permanentemente a estrutura do usuário para manifestar um poder específico (ex: *Iratze* para cura, *Voyance* para percepção).

---

### C) Prompts Reutilizáveis para Revisões Futuras

Guarde estes prompts no NotebookLM para continuar expandindo o laboratório místico:

```markdown
# PROMPT 1: Análise de Viabilidade Mística (Inovação)
"Analise o impacto de fundir o conceito de [Inserir Mecanismo/Ex: Magia das Fadas] com as propriedades de [Inserir Elemento/Ex: Uma Estela de Adamas]. Quais seriam os três principais pontos de falha mística e como um pesquisador do Submundo contornaria isso?"

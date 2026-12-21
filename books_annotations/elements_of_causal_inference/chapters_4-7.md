# **Learning Cause-Effect Models**

Com apenas duas variáveis ($X$ e $Y$) e só dados observacionais, como descobrir quem causa quem?   

## **Identificabilidade da Estrutura**

O problema da identificabilidade se conseguimos achar uma direcao causal usando apenas os dados observacionais

### **Por que precisamos de hipóteses adicionais?**

Para qualquer distribuição conjunta $P_{X,Y}$ de duas variáveis aleatórias reais, sempre existe uma função mensurável $f_Y$ e uma variável de ruído $N_Y$ (independente de $X$) tais que o SCM:

$$Y := f_Y(X, N_Y), \qquad N_Y \perp\!\!\!\perp X$$

gera exatamente a distribuição conjunta $P_{X,Y}$.   Como o teorema não impõe nenhuma restrição sobre quem é $X$ e quem é $Y$, você pode trocar os papéis das variáveis e construir também um SCM $X := f_X(Y, N_X)$ (com $N_X \perp\!\!\!\perp Y$) que gera exatamente a mesma $P_{X,Y}$. Para contornar esse problema existem duas abordagens principais.


### **Restringir a classe de funções (Assimetria do Ruído)**

Em vez de permitir qualquer função, exigimos que o mecanismo causal pertença a uma classe específica de funcoes que nao permita que os ruidos das duas direcoes sejam independentes. Assumimos que a natureza usa mecanismos "simples", especificamente, onde o ruído é aditivo ($E = f(C) + N_E$, com $N_E \perp\!\!\!\perp C$) e quando tentamos inverter esse modelo para a direção errada, o ruído quase nunca continua independente da entrada do mecanismo causal,ou seja, a causa que pode ser X ou Y dependendo da direcao. No caso gaussiano podemos inverter o eixo ali e o formato da distribuicao continuara igual.

#### **LiNGAM, Linear Não-Gaussiano** 

Assume $Y = \alpha X + N_Y$. Se $X$ e $N_Y$ (Ruidos) forem ambos Gaussianos, a distribuição conjunta é uma elipse simétrica perfeita e dá para inverter o modelo perfeitamente (não identificável). Mas no caso de 2 variaveis se pelo menos um deles não for Gaussiano, a direção é identificável. Imagine $X$ e $N_Y$ uniformes. A nuvem de pontos forma um paralelogramo inclinado. Olhando verticalmente (para cada $X$), a faixa de ruído $N_Y$ tem sempre a mesma altura (independente de $X$). Olhando horizontalmente (para cada $Y$), perto das pontas do paralelogramo a faixa de erro encolhe, ou seja, o resíduo passa a depender de $Y$.

![alt text](imgs/ruidoXGaussiano.png)

No caso de cima (Gaussiano) como P(X,Y) é simetrico, a distribuicao dos residuos vai ser igual para ambas as direcoes X->Y e Y->X, ou seja, ambos os casos os residuos sao independentes (valido). No caso de baixo, vamos ter uma assimetria de P(X,Y) e a direcao errada vai ter residuos dependentes e isso a premissa do modelo de ruído aditivo naquela direção.

- *Algoritmo:* Ajustamos uma regressão linear nas duas direções ($Y \sim X$ e $X \sim Y$) e testamos a independência entre o resíduo e a entrada com um teste não-linear (como o HSIC, já que mínimos quadrados zera a correlação linear nas duas direções). A direção em que o resíduo permanece independente da entrada é a direção causal.


#### **ANMs, Modelos de Ruído Aditivo Não-Lineares** 

Assume $Y = f(X) + N_Y$ com $f$ não-linear. Aqui, mesmo com ruído Gaussiano, a direção é genericamente identificável. Se você pega uma curva (ex.: $Y = X^3$) e soma ruído vertical de variância constante, a distribuição fica "uniformemente espalhada" em torno da curva no eixo $Y$. Quando você inverte e tenta prever $X$ a partir de $Y$, a curva achata em certos trechos e estica em outros, fazendo a variância do erro depender do valor de $Y$, quebrando a independência do ruído e violando o modelo aditivo.

- *Algoritmo:* É a mesma lógica do LiNGAM, trocando a regressão linear por uma regressão não-linear (como Gaussian Processes ou splines)

#### **Extensões**

A mesma ideia vale para variáveis discretas (ANMs discretos) e para modelos pós-não-lineares, onde ainda passa uma função não-linear por fora: $Y = g_Y(f_Y(X) + N_Y)$.

### **Formalizar o ICM (Assimetria da Informação)**

Aqui usamos diretamente a ideia de que a distribuição da causa $P(C)$ e o mecanismo que gera $P(E \mid C)$ não carregam informação um sobre o outro (Segunda premissa), mas na direção inversa ($P(E)$ e $P(C \mid E)$), essa independência quebra.   

#### **IGCI (Information-Geometric Causal Inference)**

Aqui assumimos que o mecanismo é uma simples funcao nao linear f (portanto com curvas) em que o efeito Y é gerado por f(X). Agora olhamos para a derivada dessa funcao, onde a derivada é bem pequena, ou seja, a inclinacao é pequena e estamos em uma regiao mais plana. Significa que varios pontos da causa X estao naquela mesma regiao gerando efeitos proximos e portanto isso ira gerar um pico na distribuicao de probabilidade dos efeitos. A distribuicao com maior entropia (mais proximo de uma gaussiana com pico (entropia maxima)) é o efeito e a com menor entropia é efeito.


![alt text](imgs/IGCI.png)


### **Supervised Learning Methods**

A última abordagem transforma a descoberta causal em um problema de classificação supervisionada.

Considere dados de treinamento:
$$
(D_1,A_1),\ldots,(D_n,A_n)
$$

Cada $D_i$ é um conjunto de observações $(X,Y)$, e $A_i$ indica a direção causal conhecida.

O objetivo é treinar um classificador que aprenda características generalizadas capazes de distinguir:
$$
X\longrightarrow Y
\qquad\text{de}\qquad
X\longleftarrow Y
$$

Essas características podem incluir entropias, propriedades das distribuições e resíduos de regressões. A dificuldade é que precisamos de muitos exemplos com direções causais confiáveis, e o modelo treinado deve generalizar para novos mecanismos

### **Complexidade de Kolmogorov**

A direção causal verdadeira é aquela cuja descrição separada (causa + mecanismo) é mais curta e simples. Como medir o menor programa possível não é computável na prática, usamos aproximações (como os próprios ANMs, o IGCI e critérios de compressão) para aplicar essa lógica.

# **Connections to Machine Learning I**

A direção causal entre 2 variavel pode gerar 2 problemas diferentes em ML dependendo de quem causa quem, mesmo sendo problemas conhecidos como tarefas de regressão e classificação

## **Aprendizado Supervisionado e Semi-supervisionado**

Em aprendizado supervisionado temos N pares (x,y) sob hipotese i.i.d (independentes e da mesma distribuição) e a tarefa é aprender uma função/modelo que permita prever y a partir de x (P(y|x)). Para isso usamos uma segunda função chamada loss que quantifica o erro da predição e tentamos minimizar esse erro.

- No caso supervisionado independentemente da direção causal dessas 2 variaveis, conseguimos estimar P(Y|X) com mesma eficiência 

Em aprendizado semi-supervisionado geralmente temos além dos pares (x,y) temos também instancias de (x) sem rotulos. Essas instancias sem rotulo permitem conhecer melhor a distribuição P(X). Nesse caso:

- Se X causa Y (relação causal) então as features $X$ entram em um mecanismo físico e geram o rótulo $Y$. Pelo Princípio ICM (Independencia Causa-Mecanismo), a distribuição de entrada $P(X)$ é independente do mecanismo que gera $Y$. Como $P(X)$ não sabe nada sobre essa regra física, ela também não carrega nenhuma informação sobre $P(Y \mid X)$.

- Se Y causa X (relação anticausal) então o rótulo $Y$ entra no mecanismo físico e gera as features $X$. Como $X$ é a saída do mecanismo, a distribuição $P(X)$ carrega as "digitais" de como cada classe $Y$ fabrica suas features (por exemplo, formando clusters separados ou vales de baixa densidade entre classes). Conhecer bem $P(X)$ ajuda a enxergar a estrutura do mecanismo que gerou $X$, e, pela regra de Bayes, isso ajuda diretamente a estimar $P(Y \mid X)$ pois temos mais informacao sobre $P(X \mid Y)$. Por isso, o SSL funciona muito bem em problemas anticausais (como visão computacional e NLP).

    ![alt text](imgs/causal_vs_anticausal_ssl.png)


## **Mudança de Distribuição (Covariate Shift e Target Shift)**

Quando o ambiente muda entre o treino e o teste, a regra de ouro do ICM é: a distribuição da causa pode mudar, mas o mecanismo físico continua o mesmo. O impacto disso no seu modelo de ML (que prevê $P(Y \mid X)$) depende da direção causal. Assumindo que o mecanismo nao pode mudar temos 2 casos:

- *Cenário Causal ($X \to Y$) -> Covariate Shift:* A distribuição das entradas $P(X)$ muda no teste. O mecanismo físico que transforma solo em colheita não mudou. Logo, a distribuição condicional $P(Y \mid X)$ continua exatamente a mesma. Um modelo bem ajustado para prever $P(Y \mid X)$ continua válido no novo ambiente, sem precisar ser refeito.

- *Cenário Anticausal ($Y \to X$) -> Target Shift:* A proporção dos rótulos $P(Y)$ muda no teste. O mecanismo biológico que faz a doença causar sintomas não mudou, ou seja, $P(X \mid Y)$ continua igual. Como $P(Y \mid X)$ depende de $P(Y)$ pela regra de Bayes, a distribuição condicional $P(Y \mid X)$ muda. Um classificador treinado no ambiente antigo fica descalibrado (vai subestimar ou superestimar a chance da doença, conforme a nova prevalência) e precisa ser corrigido para a nova proporção $P(Y)$.

Assumindo que pode mudar:

- *Cenário Causal ($X \to Y$) -> Concept Drift / Definition Shift:* O mecanismo físico ou a regra que gera $Y$ a partir de $X$ muda no teste (ex.: o critério de aprovação da prova ficou mais rigoroso ou a relação entre solo e colheita mudou por uma praga). Como o mecanismo mudou, a distribuição condicional $P(Y \mid X)$ muda diretamente. O modelo antigo fica obsoleto e exige novos dados rotulados no novo ambiente para ser retreinado.

- *Cenário Anticausal ($Y \to X$) -> Covariate Shift (Anticausal):* O mecanismo que gera as features $X$ a partir de $Y$ muda no teste (ex.: uma mutação do vírus passa a causar sintomas diferentes, ou um novo aparelho de raio-X gera imagens com outro contraste para a mesma doença). Nesse caso, $P(X \mid Y)$ muda e, por consequência, $P(Y \mid X)$ também muda, exigindo reajuste ou novos rótulos para aprender como cada classe se manifesta no novo domínio.


# **Multivariate Causal Models**

Mundo além de apenas 2 variaveis 

## **SCM (Modelo Causal Estrutural)**

Cada variável $X_j$ do sistema nasce de um mecanismo próprio, que pega apenas os valores dos seus pais no grafo ($\mathbf{PA}_j$) e um ruído independente $N_j$:

$$X_j := f_j(\mathbf{PA}_j, N_j)$$

- Todos os ruídos $N_1, \dots, N_d$ são independentes entre si, ou seja, não existe nenhuma variável oculta (não medida) causando duas variáveis do grafo ao mesmo tempo.

- Existe uma seta apontando de cada pai em $\mathbf{PA}_j$ para $X_j$. Ele precisa ser acíclico (nenhuma variável pode ser causa de si mesma, direta ou indiretamente), ou seja, precisa ser um DAG.

- A Distribuição gerada do grafo vem de rodar todos esses mecanismos na ordem causal (dos pais para os filhos), eles geram a distribuição conjunta $P(X_1, \dots, X_d)$

### **Intervencao**

A intervencao aqui assim como no caso de 2 variaveis é uma modificacao isolada e local, ou seja, arrancamos fora o mecanismo original de $X_k$ e o substitui por um valor fixo (ex.: $X_k := x$) ou por uma nova regra, mantendo todos os outros mecanismos do sistema intactos (apaga todas as setas que entram em $X_k$ (porque os pais antigos de $X_k$ não mandam mais nela), mas mantém intactas todas as setas que saem de $X_k$).

Diferença entre Observar e Intervir com varias variaveis (Mesma logica):

- *Condicionar ($P(Y \mid X = x)$):* você não mexe no mundo; apenas filtra os dados observados onde $X$ aconteceu de ser $x$. Se existe um confundidor $Z$ causando $X$ e $Y$, filtrar por $X = x$ também traz informação sobre $Z$.

- *Intervir ($P(Y \mid do(X = x))$):* você força $X$ a ser $x$, cortando a ligação entre $Z$ e $X$. Agora qualquer mudança observada em $Y$ vem puramente do efeito causal de $X$

### **Contrafactual**

Continua a mesma logica do bivariado mas agora congelando/descobrindo todos os ruidos do grafo do individuo e seguindo a logica:

1. *Abdução:* Você descobre as características ocultas daquele indivíduo (ruido)

2. *Ação:* Você aplica a intervenção no SCM

3. *Predição:* Você executa o SCM modificado do Passo 2 usando os ruídos atualizados do Passo 1. O resultado é a distribuição contrafactual da variável de interesse.

### **D-Separacao, Markov e fidelidade**

Dado uma DAG G verdadeira com suas arestas direcionadas e 2 nós X e Y presentes nesse grafo, existem 3 tipos principais de caminhos entre esse 2 nós que pode acontecer no grafo. Esses caminhos nao levam em consideracao a direcao da aresta entao pode-se super que o caminho é em um grafo igual nao direcionado. Um caminho entre 2 nós pode ser bloqueado ou aberto em que bloqueado significa que informacao/correlacao nao passa entre eles e aberto significa que correlacao passa e sao dependentes (Para X e Y serem independentes todos os caminhos entre eles tem que ser bloqueados). Os exemplos tem apenas 3 variaveis mas é facil perceber que um caminho de qualquer tamanho é um conjunto de varios trios de nós.

- *Chain:* X -> Z -> Y, aqui X informacao pode fluir de X para Y (aberto) pois X afeta Z e Z afeta Y. Agr se condicionarmos a um valor fixo de Z, X e Y se tornam independentes uma vez que Z nao varia entao nenhuma informacao passa de X para Y (fechado).

- *Fork:* X <- Z -> Y, aqui Z afeta ambos X e Y, se tornando um confundidor observado e portanto isso gera uma correlacao entre eles (aberto) causada por Z. Se condicionarmos em Z, agora Z nao varia mais e portanto a correlacao some (fechado).

- *Collider:* X -> Z <- Y, aqui X e Y nao se afetam (fechado) pois apenas causam Z juntas e de forma independente. Porém, se Z (ou algum decendente) agora fica condicionado, para o valor de Z se manter igual com a alteracao de X, Y tem que mudar tbm para baixo ou cima dependendo do mecanismo f(X,Y) e isso gera uma correlacao (aberto).


#### **D-Separacao**

Dizemos que $X$ e $Y$ são d-separados por um conjunto de variáveis $S$ quando todos os caminhos entre $X$ e $Y$ no grafo ficam bloqueados ao condicionarmos em $S$. Basta existir um único caminho aberto para que eles não sejam d-separados. Vale lembrar que a d-separação é uma propriedade puramente de grafo e nao estatistica (olha apenas para as setas do DAG).

#### **Propriedade de Markov (Grafo $\implies$ Dados)**

Ela afirma que, se $X$ e $Y$ estão d-separados por $S$ no grafo, então eles são independentes dado $S$ na distribuição dos dados ($X \perp\!\!\!\perp Y \mid S$). Essa propriedade é sempre garantida em um SCM com ruídos independentes.

#### **Fidelidade / Faithfulness (Dados $\implies$ Grafo)**

Ela assume que, se $X$ e $Y$ são independentes dado $S$ nos dados, então eles obrigatoriamente estão d-separados por $S$ no grafo. Diferente de Markov, não é garantida, é uma premissa extra necessária para descartar casos raros onde dois caminhos abertos têm efeitos opostos que se cancelam perfeitamente ($+2 - 2 = 0$), criando uma independência "acidental" nos dados.

#### **Classes de Equivalência de Markov**

Como Chain ($X \to Z \to Y$), Chain invertida ($X \leftarrow Z \leftarrow Y$) e Fork ($X \leftarrow Z \to Y$) geram exatamente o mesmo padrão de independência ($X$ e $Y$ dependentes, mas independentes dado $Z$), testes estatísticos puros não conseguem diferenciá-los. Apenas o Collider sem ligação direta entre os pais ($X \to Z \leftarrow Y$) tem uma assinatura única. Logo, usando apenas dados observacionais e independências condicionais, só conseguimos descobrir o grafo até a sua classe de equivalência (grafos com as mesmas conexões e os mesmos colisores).

### **Ajuste de Covariaveis e Backdoor**

A ideia aqui é tentar calcular o efeito de uma intervencao sem precisar executar uma simulacao no mundo real e usar apenas dados observacionais. Isso é chamado de ajuste de covariaveis e a ideia é usar o grafo (e as regras de d-separação) para escolher um conjunto de variáveis $Z$ que elimine toda correlação espúria entre $X$ e $Y$, deixando passar apenas o efeito causal real.

#### **Caminho Backdoor** 

Entre $X$ e $Y$ existem dois tipos de caminhos:

- *Caminhos causais (porta da frente):* começam com uma seta saindo de $X$ e seguem até $Y$ ($X \to \dots \to Y$). É esse fluxo/efeito que queremos medir.

- *Caminhos backdoor (porta dos fundos):* começam com uma seta entrando em $X$ ($X \leftarrow \dots Y$). Eles não representam efeito de $X$ em $Y$, mas carregam correlação espúria (confundimento) vinda de causas comuns.

Quando você faz uma intervenção real ($do(X = x)$), você apaga todas as setas que entram em $X$, fechando todas as portas dos fundos fisicamente. Sem poder intervir no mundo real, você precisa fechar essas portas dos fundos estatisticamente, condicionando em um conjunto de variáveis $Z$.

#### **Criterios para validade** 

Um conjunto de variáveis $Z$ é um conjunto de ajuste válido pelo Critério Backdoor se cumprir duas condições:

- Nenhuma variável em $Z$ pode ser descendente de $X$ (ou seja, nada que seja causado por $X$, direta ou indiretamente). Se isso nao acontecer, vamos bloquear exatamente o caminho que nos interessa investigar.

- $Z$ precisa bloquear (d-separar) todos os caminhos backdoor entre $X$ e $Y$. Se isso nao acontecer, correlacoes espurias vao afetar o efeito e ele nao sera isolado.


O conjunto Z mais trivial é: se todos os pais diretos de $X$ ($\mathbf{PA}_X$) forem observados, eles sempre formam um conjunto de ajuste válido, porque nenhum pai é descendente de $X$, e condicionar neles bloqueia imediatamente toda seta que entra em $X$

#### **Fórmula do Ajuste** 

Se $Z$ satisfaz o Critério Backdoor, você consegue calcular a distribuição intervencional usando só probabilidades observacionais:

$$P(Y \mid do(X = x)) = \sum_{z} P(Y \mid X = x, Z = z)\, P(Z = z)$$


A ideia é que para cada combinacao de resultados z (valores observados) nas variaveis de Z. Dentro de cada combinacao, a porta dos fundos está trancada, então $P(Y \mid X = x, Z = z)$ mede o efeito causal limpo naquele grupo. Depois, você faz uma média ponderada desses efeitos usando o peso natural (probabilidade de z) de cada grupo na população inteira, $P(Z = z)$. É como se depois de isolar o efeito da intervercao estivessemos juntando os pedacinhos dele espalhados na condicional de Z. (Em um modelo linear, aplicar essa fórmula é simplesmente incluir $Z$ como variável de controle na regressão de $Y$ em função de $X$.) 

#### **Controlar mais variáveis pode piorar tudo**

No ML tradicional, é comum jogar todas as colunas disponíveis no modelo. Na inferência causal, isso pode destruir a estimativa.

| Tipo de variável $Z$ | Desenho | Deve controlar? | Por quê? |
| :--- | :---: | :---: | :--- |
| **Confundidor (Fork)** | $X \leftarrow Z \to Y$ | **SIM** (obrigatório) | Fecha um caminho backdoor aberto e remove o viés espúrio. |
| **Mediador (Chain)** | $X \to Z \to Y$ | **NÃO** | Viola a Regra 1: bloqueia o próprio caminho causal que você quer medir (zera ou reduz o efeito total). |
| **Colisor (Collider)** | $X \to Z \leftarrow Y$ | **NÃO** (viés de seleção) | Abre um caminho que estava fechado, criando uma correlação falsa entre $X$ e $Y$. |
| **Colisor em "M" (M-bias)** | $X \leftarrow U_1 \to Z \leftarrow U_2 \to Y$ | **NÃO** | Mesmo $Z$ acontecendo antes de $X$ no tempo, ele é um colisor num caminho backdoor fechado. Controlar $Z$ abre essa porta dos fundos! |

#### **Confundidor não observado**

Se houver uma variável oculta $U$ formando um caminho backdoor que não conseguimos bloquear (ex.: $X \leftarrow U \to Y$ sem nenhuma outra variável observada no caminho), o Critério Backdoor não resolve sozinho. É aí que entram técnicas mais avançadas.

# **Learning Multivariate Models**

## **Métodos baseados em Independência (Algoritmo PC)**

Usa d-separação, Markov e Fidelidade para descobrir a Classe de Equivalência de Markov

















    
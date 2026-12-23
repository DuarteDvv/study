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

- Todos os mecanismos continuam autonomos igual em 2 variaveis, ou seja, podemos mudar um sem afetar outro.

- Todos os ruídos $N_1, \dots, N_d$ são independentes entre si, ou seja, não existe nenhuma variável oculta (não medida) causando duas variáveis do grafo ao mesmo tempo.

- Existe uma seta apontando de cada pai em $\mathbf{PA}_j$ para $X_j$. Ele precisa ser acíclico (nenhuma variável pode ser causa de si mesma, direta ou indiretamente), ou seja, precisa ser um DAG.

- A Distribuição gerada do grafo vem de rodar todos esses mecanismos na ordem causal (dos pais para os filhos), eles geram a distribuição conjunta $P(X_1, \dots, X_d)$

A distribuicao conjunta pode ser dada por: 

$$P(X_1, \dots, X_d) = \prod_{j=1}^{d} P(X_j \mid \mathbf{PA}_j)$$

Em que cada termo/mecanismo é independente informacionalmente um do outro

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

Ela afirma que, se $X$ e $Y$ estão d-separados por $S$ no grafo, então eles são independentes dado $S$ na distribuição dos dados ($X \perp\!\!\!\perp Y \mid S$). Essa propriedade é sempre garantida em um SCM com ruídos independentes (sem confundidor latente).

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

Usa d-separação, Markov e Fidelidade para descobrir a Classe de Equivalência de Markov.

### **Algortimo**

1. Comeca com grafo completo, para todos os pares de variaveis X, Y e todos os subconjuntos S de outras variaveis além do par (inclusive o vazio) testamos se X e Y sao independentes dado S. Assumindo que a fidelidade é verdade em todos os casos e caso X e Y seja independentes entao nao pode existir uma aresta entre eles pois se existisse nenhum S seria capaz de cortar a dependencia. Ao finald dessa etapa temos nocao de onde existem arestas mas nao das direcoes.

2. Na segunda etapa testamos todos os trios que existem aresta entre si e buscamos caminhos colisores que sao os unicos que sao independentes sem condicionamento algum. Depois que os colisores forem descobertos direcionamos o restante com regras simples como nao criar ciclo e colisores falsos.

### **Problemas**

- Assume fidelidade e isso nao é sempre verdade pois os mecanismos podem cancelar a correlacao por sorte e gerar independcia.
- Entrega apenas o DAG da classe de equivalencia de markov que é parcialmente direcionado
- Usa muitos testes de independencia que podem ser falhos dependendo dos dados



## **Métodos baseados em Score (O Algoritmo GES)**

Métodos baseados em score transformam a descoberta causal em um problema de otimização: você dá uma nota (score) para cada grafo candidato e procura o grafo que tira a maior nota nos dados. Se você avaliasse um grafo apenas por "quão bem ele explica os dados", o grafo completo (todo mundo ligado em todo mundo) venceria sempre, é o equivalente ao overfitting em ML.Por isso, um bom score (como o BIC, Bayesian Information Criterion) sempre equilibra dois termos:

$$\text{Score}(G, \text{Dados}) = \underbrace{\text{Ajuste aos dados}}_{\text{Verossimilhança}} - \underbrace{\text{Penalidade de complexidade}}_{\text{Número de arestas / parâmetros}}$$

Adicionar uma seta nova só aumenta a nota se a melhora na explicação dos dados for grande o suficiente para "pagar" o custo da penalidade. A nota total do grafo é simplesmente a soma das notas de cada variável olhando apenas para os seus pais. Na prática, se você testa adicionar ou apagar uma única seta apontando para $Y$, você só precisa recalcular a nota de $Y$, o resto do grafo inteiro fica intacto.

### **Problema de busca**

Mesmo com uma nota boa, surge um obstáculo computacional: o número de DAGs possíveis explode super-exponencialmente com o número de variáveis (com apenas 10 variáveis já existem mais de $10^{18}$ DAGs). Testar todos é inviável.O GES faz uma busca gulosa (greedy) em duas fases e ele não caminha entre DAGs individuais, e sim entre Classes de Equivalência de Markov (já que grafos da mesma classe explicam os dados igualmente bem e tiram exatamente a mesma nota).

### **Algortimo**

1. Fase Forward (Adicionar setas): A cada passo, testa todas as inserções de arestas válidas e adiciona a única que mais aumenta o score. Repete até que nenhuma aresta nova consiga melhorar a nota. 

2. Fase Backward (Podar setas): Partindo do resultado da Fase 1, testa remover arestas uma por uma e apaga a que mais aumenta o score. Repete até que nenhuma remoção melhore a nota.

Apesar de ser um algoritmo guloso, se os dados forem suficientes (e valerem Markov + Fidelidade), a combinação de Forward + Backward garante encontrar a Classe de Equivalência verdadeira.

## **SCMs Restritos Multivariados (ANMs e LiNGAM em grafos)**

Tanto o PC quanto o GES esbarram no mesmo limite: olhando apenas para independências estatísticas, eles só conseguem recuperar a Classe de Equivalência de Markov (não conseguem distinguir uma cadeia de um garfo).

- *LiNGAM multivariado:* todos os mecanismos são lineares com ruídos não-gaussianos.
- *ANMs multivariados:* mecanismos não-lineares com ruído aditivo ($X_j := f_j(\mathbf{PA}_j) + N_j$).
- *Linear Gaussiano com variâncias iguais:* mecanismos lineares gaussianos onde todos os ruídos $N_j$ têm exatamente a mesma variância (variancia do efeito vai ser sempre maior pois a variancia dos ruidos é igual e vai sempre se acumulando)

Quando o mundo respeita uma dessas restrições, a assimetria entre causa e efeito quebra todos os empates e o DAG inteiro (todas as setas) se torna identificável usando apenas dados observacionais sem outras premissas. 

### **Algortimos**

Em vez de tentar adivinhar todas as setas do grafo de uma vez (o que explode combinatoriamente), os algoritmos dessa família quebram o problema em duas etapas muito mais simples:

#### **Descobrir a Ordem Causal (quem vem antes de quem no tempo/fluxo causal, uma ordenação topológica)**

- *Algoritmo RESIT (para ANMs):* 

    1. Para cada variável, faz a regressão dela em função de todas as outras e mede a independência entre o resíduo e os preditores.

    2. A variável cujo resíduo for mais independente das outras variaveis é eleita o último nó da ordem (uma folha) (Tras para frente).

    3. Você remove essa folha do conjunto de dados (já que ela não causa ninguém que sobrou) e repete o processo com as variáveis restantes para achar a penúltima, depois a antepenúltima, até chegar na raiz

- *DirectLiNGAM (para LiNGAM):* 

    1. Se $X_i$ é uma raiz, ao fazer uma regressão linear de qualquer outra variável $X_j$ em função de $X_i$, o resíduo de $X_j$ fica independente de $X_i$ (pela assimetria do LiNGAM, se você regredisse um pai em função de um filho, o resíduo ficaria dependente).
    
    2. Achou a raiz? Você coloca ela em primeiro lugar na ordem, subtrai o efeito linear dela de todas as outras variáveis (substitui as outras pelos seus resíduos) e repete o processo para achar a segunda da fila, até ordenar tudo.

#### **Podar as setas falsas (descobrir quais variáveis anteriores são realmente pais diretos)**

Depois do Passo 1, você tem a ordem completa, por exemplo: $X_1 \to X_2 \to X_3 \to X_4$. Você já sabe com certeza que nenhuma seta pode apontar para trás (por exemplo, $X_4$ jamais causa $X_2$). Agora descobrir o grafo exato vira um problema padrão de seleção de variáveis em ML:

1. Para cada variável $X_j$, você ajusta uma regressão de $X_j$ usando apenas as variáveis que vêm antes dela na ordem.

2. Aplica um método de seleção/regularização (como Lasso ou testes de significância estatística) para descartar as variáveis anteriores que têm peso zero.

3. As variáveis que sobreviverem são exatamente os pais diretos ($\mathbf{PA}_j$) de $X_j$.

### **Dificuldade**

O preço de ganhar o DAG completo é que esses métodos são sensíveis à violação da premissa sobre o mecanismo. Se no mundo real o ruído for multiplicativo, houver variáveis ocultas ou a relação for linear gaussiana com variâncias diferentes, o teste de independência dos resíduos perde a assimetria e pode ordenar as variáveis errado.

# **Connections to Machine Learning II**

## **SSL Multivariado**

No caso com apenas 2 variaveis sabemos que SSL (Self-Supervised Learning) é muito auxiliado quando nosso rotulo Y causa nossa unica variavel X, ou seja, direcao anti-causal pois se X foi gerado por Y entao X tem informacoes/padroes sobre o mecanismo que o gerou. Agora com mais de uma variavel dentro de X (conjunto de features) quando temos vantagem no SSL ? 

- Se o rotulo nao causa nenhuma variavel do conjunto X, nenhuma delas carrega informacao de Y e portanto isso nao ajuda no SSL

- Se o rotulo causa pelo menos uma variavel de X entao existe algum rastro que ajude a dividir os dados nao rotulados e isso ajuda no SSL. Além disso, se existe um confundidor nao observado que causa alguma variavel de X e de Y simultaneamente, entao existe informacao mutua entre o rotulo e as features e isso pode ajudar no SSL

## **Features para boa predicao e generalizacao**

### **Cobertor de Markov**

O melhor conjunto de features para prever um alvo $Y$ é o Cobertor de Markov. Ele é composto por:

- *Pais ($X$):* são as causas diretas. Eles já resumem toda a informação útil que vem de trás
- *Filhos ($V$) de ($Y$):* são os efeitos diretos. Carregam pistas fortes sobre o que aconteceu com ele 
- *Pais ($P$) dos filhos ($V$):* Olhar para o cônjuge serve para descontar a parte dos filhos ($V$) que não veio de $Y$

### **Mesmo ambiente (treino e teste i.i.d.)**

Se você treina e testa o modelo na mesma região e no mesmo período, o Cobertor de Markov é imbatível. Ele contém toda a informação preditiva sobre $T$ que existe no grafo inteiro (qualquer outra variável fora dele fica bloqueada por d-separação)

### **Mudança de domínio (intervenções no ambiente)**

Agora imagine que você leva esse modelo para outro estado ou para o ano seguinte, onde algum mecanismo das features mudou. O modelo continua funcionando intacto. Pelo Princípio ICM (Autonomia), mudar o mecanismo de $V$, mudar o mecanismo de $P$, ou até mudar a distribuição de altitudes das novas cidades ($P(A)$) não altera em nada o mecanismo físico de $T$ dado $A$.

















    
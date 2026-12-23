# **Estatistica e modelos causais**

## **Teorica de probabilidade X Estatisticas**

Em probabilidade já conhecemos o processo gerador, ou seja, a distribuicao verdadeira e queremos analisar os seus possiveis resultados através de experimentos com diversos parametros para gerar dados.

- Entretanto, em estatística o processo é contrário, nos temos os resultados e queremos afirmar coisas sobre o processo/distribuicao geradora em que geralmente temos tuplas ((x1,y1)...) chamadas de observacoes/linhas em que assumimos que cada uma delas sao i.i.d, ou seja, independentes e vieram da mesma distribuicao multivariada de origem chamada Pxy.
- *Joint Distribution Pxy (Ou P(x intersect y))* descreve a probabilidade de duas ou mais variáveis aleatórias ocorrerem simultaneamente dentro de intervalos ou conjuntos específicos de valores e possuem uma função de probabilidade conjunta p(x, y) = P(X = x, Y = y). 
- *Conditional Distribution* é probabilidade de uma variável assumir um valor sabendo que a outra já assumiu um valor específico ($P(Y=y \vert{} X=x) = \frac{p(x,y)}{p_X(x)}$).

### **Revisao operacoes com variavel aleatórias**

#### **Com constante**

- *Média:* 
    - $E(X \pm c) = E(X) \pm c$ (A média desloca-se pelo valor da constante).
    - $E(cX) = c \cdot E(X)$

- *Variância:* 
    - $Var(X \pm c) = Var(X)$ (Somar uma constante não muda a dispersão dos dados).
    - $Var(cX) = c^2 \cdot Var(X)$ (A constante sai da variância elevada ao quadrado).

#### **Com outra variavel**


- *Média (Sempre Linear):* A média da soma ou subtração é sempre a soma ou subtração das médias, independentemente de haver independência ou não:
    - $E(X + Y) = E(X) + E(Y)$
    - $E(X - Y) = E(X) - E(Y)$

- Variância (Depende da relação entre elas)

    - Se X e Y forem INDEPENDENTES:
	    - $Var(X + Y) = Var(X) + Var(Y)$
	    - $Var(X - Y) = Var(X) + Var(Y)$ 
        (Nota: O sinal continua positivo porque a variância mede dispersão, e subtrair duas V.A.s independentes aumenta a incerteza total).
    - Se X e Y forem DEPENDENTES:
        - $Var(X + Y) = Var(X) + Var(Y) + 2 \cdot Cov(X,Y)$
        - $Var(X - Y) = Var(X) + Var(Y) - 2 \cdot Cov(X,Y)$


## **Learning Theory**

Investiga quando um modelo treinado/adaptado com dados empiricos (amostras) consegue se sair bem na inferencia em dados novos. Para isso ele precisa de:

- *Generalizacao:* Independente de quantas amostras (tamanho finito) temos nunca vamos conseguir mapear perfeitamente todas as saidas da funcao geradora dos dados, se agarrar muito a essa amostra pode levar a problemas de generalizacao como overfitting.
- *risco real e risco empirico:* idealmente queremos minimizar o risco/probabilidade real do nosso modelo errar porém para isso seria necessária a distribuicao de origem e portanto usamos o risco empirico buscando funcoes que minimizem ambos risco empirico e verdadeiro.
- *Capacidade:* tem que ser complexo suficiente para aprender os padroes
- *Consistente:* Se mais dados chegarem ele precisa se aproximar mais ainda do menor risco real 

## **Causal Reasoning and Learning**

![alt text](imgs/causal_vs_statistical_learning.png)

Modelos causais possuem mais informacao que modelos estatisticos pois eles permitem analisarmos o efeito de alteracoes em causas. 
- *Causal Reasoning/Inference:* Já sabemos o modelo causal, ou seja, temos o grafo que mapeia as causas nas variaveis. Isso permite fazer operacoes de inferencia causal (Prever efeitos de intervencoes em variaveis) através de intervencoes nas causas. 
    - Reasoning é equivalente a probabilidade na inferencia classica uma vez que em ambos já temos os modelos e apenas queremos analisar os resultados gerados por esse modelo
- *Causal Learning/Discovery:* Nao temos a estrutura real ainda e precisamos estimar essa estrutura usando dados. Esse segundo problema é bem mais dificil uma vez que varios grafos/modelos podem gerar a mesma distribuicao empirica, ou seja, os dados que usamos e mesmo conhecendo a distribuicao real Pxy nao é trivial dizer que X causa Y pois por exemplo nao sabemos a direcao e também pode existir uma cofounder variable nao observada nos dados.
    - Learning é equivalente a statistical learning em que tentamos aprender o modelo real através de dados empiricos gerados por ele.

### **Dificuldade**

O aprendizado causal soma a dificuldade estatística (amostra finita nunca contém toda a informação da distribuição) com a dificuldade causal (mesmo conhecendo $P_{X,Y}$ perfeitamente, isso não determina o modelo causal).

### **Princípio da causa comum de Reichenbach**

- Lembrete: Ser estatisticamente independente significa que a ocorrência de um evento ou o valor de uma variável não altera, influencia ou traz nenhuma informação sobre a probabilidade de outro evento ou variável acontecer

Esse principio diz que *se duas variaveis aleatórias X e Y sao estatisticamente dependentes, existe uma causa que explica essa dependencia e essa causa pode ser uma das 2 variaveis ou ate mesmo uma terceira variavel Z (confundidora)*. Entretanto, se conhecemos essa variavel causadora Z e condicionarmos nela, a relacao de dependencia some, ou seja, se dedos amarelos é correlacionado com tosse mas a causa real na verdade é fumar que causa ambos, se condicionarmos agora em apenas pessoas que fumam, a tosse e os dedos amarelos vao ser independentes. 

Existem execoes dessa regra em que a dependencia estatistica vem de fatores externos como:
- Ruidos dos proprios dados 
- Vieses obtidos no processo de amostragem
- Instancias dos dados tem dependencia temporal (nao é i.i.d, exemplos nao vem da mesma distribuicao ou nao sao independentes)

## **Exemplos**

### **Pattern Recognition**

Imagine 2 modelos causais para um problema de digitos:

1. Rotulo -causa-> Imagem: Quem gerou os dados recebeu um rotulo e depois desenhou o digito 
    - A Imagem é gerada por uma funcao F(Rotulo, Erro)
    - Podemos intervir no rotulo e a imagem será alterada mas intervir na imagem n muda o rotulo

2. Intencao -causa-> Rotulo: quem gerou os dados pensou um pouco e decidiou ambos através de um pensamento/intencao
    L-causa-> Imagem
    - A Imagem é gerada por uma funcao G(Intencao, Erro) e o Rotulo por uma funcao H(Intencao, Erro)
    - Podemos intervir no rotulo mas isso nao altera a imagem pois ele nao causou ela

Ambos os modelos podem gerar os mesmos dados observacionais mas as intervencoes possiveis sao bem diferentes. Essa é a motivação dos modelos causais estruturais (SCMs), representar explicitamente os mecanismos que geram as variáveis, ou seja, funcoes e tudo necessário para reproduzir os dados.

### **Gene Perturbation**

Imagine agora 2 modelos causais para um problema de atividade genetica:

1. Gene A --> Fenotipo

    - Se reduzirmos experimentalmente a atividade do gene A a zero, esperamos uma mudança no fenótipo, pois existe uma relação causal direta.
2. Gene C --> Gene B

    L--> Fenotipo

    - Nesse caso, a atividade do gene B está correlacionada ao fenótipo, mas não é sua causa. Consequentemente, intervir no gene B não altera necessariamente o fenótipo.

Os dois casos podem apresentar distribuições observacionais idênticas, embora as intervenções tenham consequências diferentes.
  

![alt text](imgs/genes_intervention.png)

# **Causal Assumptions**

## **Principio de Mecanismos Causais Independentes (ICM)** 

Considere um exemplo com 2 variaveis: T -> temperatura e A -> altitude de uma cidade. Temos 2 possiveis hipoteses de causalidade:

1. A -> T, altitude causa temperatura e portanto a distribuicao conjunta P(a,t) pode ser decomposta em P(t|a) * P(a)
2. T -> A, temperatura causa altitude e portanto a distribuicao conjunta P(a,t) pode ser decomposta em P(a|t) * P(t)

È intuitivo perceber que se uma intervencao na causa for feita em ambos os modelos: No primeiro estamos mudando a altitude e devido a fatores fisicos a temperatura também vai mudar. No segundo estamos mudando a temperatura de uma cidade... isso ira fazer com que a cidade comece a voar ? ou entre debaixo da terra ? Claramente o primeiro modelo é mais representativo e isso esta ligado ao mecanismo fisico de interacao entre altitude e temperatura.

### **Premissas para a inferência causal (causal reasoning e causal learning)**

$$ 
p(a,t)=\underbrace{p(t\mid a)}_{\text{mecanismo causal     }}\underbrace{p(a)}_{\text{      mecanismo que gerou a causa }}
$$

Ambos os termos sao distribuicoes de probabilidade em que uma é condicional e outra nao, essas distribuicoes sao responsaveis pela geracao dos dados das variaveis e sao chamadas de mecanismos. O primeiro termo é o mecanismo/regra de geracao do efeito (distribuição do efeito T condicionada à causa A. Sob a hipótese causal A -> T) entre causa X e outras variaveis Y que essa causa afeta. O segundo termo é o mecanismo/regra que gerou a causa, ou seja, como essa causa é gerada ou varia. Dito isso, temos algumas premissas:

- *Autonomia/Invariancia entre mecanismos:* O mecanismo do efeito (p(E|C)) e o mecanismo que gerou a causa (P(C)) sao autonomos, ou seja, podemos modificar um mecanismo sem que o outro seja afetado. Portanto, podemos mudar a regra de geracao da causa (mudar a cidade e consequentemente as altitudes) sem isso afetar em nada o mecanismo do efeito (mesmas regras fisicas de temperatura).

    - É o que permite intervencoes uma vez que podemos alterar um mecanismo da causa, por exemplo e observar o efeito dessa alteracao na distribuicao do efeito.

- *Independência informacional entre mecanismo da causa e mecanismo do efeito:* A distribuicao da causa não fornece informações sobre o mecanismo que produz o efeito (São independentes informacionalmente e não estatisticamente, ou seja, saber sobre P(C) não necessáriamente te diz algo sobre o mecanismo que gerou P(E|C)). Por exemplo, saber que 80% das cidades tem altitude maior que x nao te diz como essa altitude vai afetar a temperatura e nem se apenas ela vai afetar a temperatura.

    - Distribuicao da causa nao te da informacao de como a causa vai afetar o efeito, ou seja, do mecanismo.

- *Erros/Ruido independente:* No modelo causal estrutural a temperatura é gerada através de um mecanismo f, com parametros A e Nt, ou seja, f(A, Nt) em que A é a altitude e Nt sao outros fatores que afetam a temperatura e ruido. A é gerado através de fatores f(Na). Idealmente Na e Nt sao independentes pois caso contrário quebra a premissa de autonomia.

    - Também chamado de suficiencia causal que equivale a assumir que não há confundidores não observados

## **Modelos Causais e processos fisicos**

### **Tempo**

O tempo fornece uma assimetria natural: causas não podem influenciar acontecimentos no passado. Entretanto, a ordem temporal não é suficiente para estabelecer causalidade. Por exemplo, mesmo que X aconteça antes de Y, isso não prova que X causa Y.

### **Ciclos**

Até aqui, consideramos principalmente estruturas causais sem ciclos:
$$
X\longrightarrow Y
$$

Entretanto, alguns sistemas apresentam retroalimentação (feedback):
$$
X\longrightarrow Y\longrightarrow X
$$

Isso pode ser representado pelas equações estruturais:
$$
X:=f_X(Y,N_X)
$$
$$
Y:=f_Y(X,N_Y)
$$

Nesse sistema, X depende de Y, enquanto Y também depende de X. O problema é que não podemos simplesmente calcular uma variável antes da outra.

Uma possibilidade é procurar um ponto de equilíbrio por iteração:
1. Escolhemos um valor inicial para Y.
2. Calculamos X a partir desse valor.
3. Utilizamos o novo X para calcular Y.
4. Repetimos o procedimento até que os valores parem de mudar.

Entretanto, a convergência não é garantida pois o sistema pode não possuir equilíbrio, possuir múltiplos equilíbrios ou não convergir pelo método iterativo.

### **Intervencoes possiveis**

O princípio dos mecanismos independentes pressupõe que podemos intervir em um mecanismo sem necessariamente modificar os demais. Na prática, algumas intervenções afetam vários mecanismos simultaneamente. Por exemplo, aumentar a temperatura de um sistema físico pode alterar também sua pressão e outras propriedades. Para determinar quais intervenções são realmente independentes, muitas vezes precisamos conhecer a estrutura causal do sistema. Porém, essa estrutura é justamente aquilo que estamos tentando descobrir. Assim, compreender os mecanismos físicos pode ser necessário para justificar nossas hipóteses causais.

# **Cause-Effect Models**

Conceitos basicos para o caso em que o modelo tem apenas duas variaveis

## **Structural Causal Models**

Um SCM com duas variáveis é definido por:

$$
\begin{aligned}
C&:=N_C\\
E&:=f_E(C,N_E)
\end{aligned}
$$

Em que C é a causa, E é o efeito, Nc e Ne sao as variaveis exogenas independentes sob suficiencia causal que influenciam essas variaveis (ruido) e f é o mecanismo/funcao que transforma a causa em efeito. No grafo causal vamos ter 2 vértices (C, E) e uma aresta direcionada de C para E. 

- O SCM descreve como a distribuicao P(C,E) é gerada. Para gerar dados com esse modelo causal comecamos gerando C usando uma amostragem de Nc, depois condicionado em C e no ruido Ne gerando a distribuicao de E para no fim termos uma distribuicao de probabilidade P(C,E). 

- Temos dois tipos de variáveis:
    - *Endógenas C, E:* são as variáveis dentro do modelo, aquelas que você está tentando entender e explicar, e que são geradas pelas equações estruturais do SCM
    - *Exógenas $N_C,N_E$:* são as variáveis fora do modelo, determinadas por fatores externos, tomadas como dadas (você não modela como elas surgem). Elas influenciam as variáveis endógenas, mas não são influenciadas por elas.
    
- Existem também variaveis chamadas confundidoras e elas podem ser:
    - *Observaveis:* Variaveis endogenas do grafo que causam 2 ou mais outras variaveis
    - *Latentes:* Variaveis exogenas que causam 2 ou mais outras variaveis

- Repare que SCMs nao é o grafo isoladamente mas a soma do grafo + todas as relacoes/equacoes causais definidas, ou seja, 2 SCMs com equacao E:=... diferentes e mesmo grafo ainda sao diferentes.

Usamos a notação $P(Y \mid X = x)$ para representar um mecanismo quando $X$ são as causas diretas de $Y$ (sem confundidores ocultos) porque ela age como uma função estocástica que recebe $x$ e devolve uma distribuição de saída para $Y$, diferente de $y = f(x)$, fixar $x$ ainda deixa variar o ruído próprio $N_Y$, gerando uma distribuição de valores em vez de um único número. No caso de uma causa raiz gerada apenas por ruído, ela continua sendo um mecanismo e pode ser vista como $P(X \mid \emptyset)$. No multivariado, a mesma ideia vale para cada nó dadas as suas causas diretas: $P(X_j \mid \mathbf{PA}_j)$



## **Interventions (Intervenções)**

Uma intervenção consiste em modificar algum mecanismo do SCMs, geralmente mantendo os demais mecanismos inalterados, no caso de uma intervenção localizada e observar os efeitos dessa alteracao na distribuicao dos dados gerados. Eis um exemplo de modelo causal em que definimos os mecanismos de como as variaveis sao geradas:

$$
C:=N_C
$$

$$
E:=4C+N_E
$$

onde:
$$
N_C,N_E\overset{iid}{\sim}\mathcal N(0,1)
$$

### **Distribuição antes da intervenção**

Como $C=N_C$:

$$
C\sim\mathcal N(0,1)
$$

E, como $E=4C+N_E$, temos:
$$
E\sim\mathcal N(0,17)
$$

Por quê? Usando a independência dos ruídos e o fato de $Var(c*X)=c^2 * Var(X)$:  $ \operatorname{Var}(E)=16\operatorname{Var}(C)+\operatorname{Var}(N_E) =16+1=17 $

Portanto, a distribuição original do efeito é $E\sim\mathcal N(0,17)$.

### **Intervenção sobre a causa**
Agora fazemos:
$
do(C:=2)
$

Substituímos o mecanismo original $C:=N_C$ por $C:=2$.

O mecanismo de $E$ permanece inalterado:
$
E=4(2)+N_E=8+N_E
$

Logo:
$
E\mid do(C:=2)\sim\mathcal N(8,1)
$

A intervenção na causa modificou a distribuição do efeito. 

#### **Sem confundidores latentes** 

$$P_E^{do(C:=c)} = P_{E \mid C=c}$$

Se nao existe confundidores o condicionamento em algum valor c na causa gera a mesma distribuicao que uma hard intervention na causa com esse mesmo valor c:

- *Observação ($P_{E \mid C=2}$):* Filtramos os dados onde $C=2$. A equação de $E$ vira $E = 4(2) + N_E = 8 + N_E$. Como $N_E$ é independente de $N_C$ e portanto independente de $C$, saber que $C=2$ não traz nenhuma informação sobre $N_E$, ele continua $\mathcal{N}(0,1)$. Resultado: $E \mid C=2 \sim \mathcal{N}(8, 1)$.

- *Intervenção ($P_E^{do(C:=2)}$):* Substituímos $C := N_C$ por $C := 2$. A equação de $E$ continua $E = 4(2) + N_E = 8 + N_E$, com $N_E \sim \mathcal{N}(0,1)$. Resultado: $E \mid do(C:=2) \sim \mathcal{N}(8, 1)$

Se existisse um confundidor latente Z que causasse C e E:

- Na observação ($P(E \mid C = c)$): A seta $Z \to C$ está intacta. Ao observar $C = c$, você acaba selecionando valores específicos de $Z$ que costumam gerar aquele $C$, ou seja, a distribuição de $Z$ é atualizada para $P(Z \mid C = c)$. Como $Z$ também afeta $E$, o resultado mistura o efeito real de $C$ em $E$ com o efeito do confundidor $Z$.

- Na intervenção ($P_E^{do(C:=c)}$): Ao forçar $C := c$, você substitui a equação de $C$ e corta a seta $Z \to C$. Agora $C$ não depende mais de $Z$, então $Z$ mantém sua distribuição original $P(Z)$ e você isola apenas o efeito causal de $C$ em $E$.

### **Intervenção sobre o efeito**
Agora fazemos:
$
do(E:=2)
$

Substituímos a equação $E:=4C+N_E$ por $E:=2$.

Mas a equação da causa permanece:
$
C:=N_C
$

Portanto:
$C\mid do(E:=2)\sim\mathcal N(0,1)$

Intervir na causa altera o efeito, mas intervir no efeito não altera a causa.

### **Intervenção versus observação**

$$P(C \mid E=2) \neq P_C^{do(E:=2)}$$

Observar $E=2$ atualiza nosso conhecimento sobre $C$: como o mecanismo $C \to E$ está intacto, o valor de $E$ carrega informação sobre a causa $C$. Intervir com $do(E:=2)$ substitui o mecanismo de $E$ por um valor fixo, quebrando a dependência entre $E$ e $C$. Assim, a intervenção não afeta $C$, que permanece com sua distribuição original ($P_C^{do(E:=2)} = P(C)$).

Se fumar ($C$) causa dentes amarelados ($E$), observar alguém com dentes brancos te dá uma pista de que a pessoa provavelmente não fuma; mas intervir clareando os dentes dela no dentista não muda o hábito de fumar dela.   



### **Hard e Soft Interventions**

- *Hard intervention:* Substitui a equação estrutural por um valor fixo, como $E:=4$.
- *Soft intervention:* Modifica o mecanismo, mas pode preservar a dependência em relação às causas. Por exemplo trocar $E:=4C+N_E$ por: $E:=2C+\widetilde N_E$.

## **Counterfactuals**

Um contrafactual consiste em determinar o que teria acontecido com uma unidade específica (instancia como paciente), sobre a qual já possuímos informações, caso uma intervenção diferente tivesse sido realizada.


### **Exemplo**

- 99% melhoram com o tratamento e pioram sem ele.
- 1% apresentam o comportamento oposto.
O modelo é:

$$
T:=N_T
$$
$$
B:=TN_B+(1-T)(1-N_B)
$$

Onde:
- T=1: paciente recebe tratamento.
- T=0: paciente não recebe tratamento.
- B=1: perda da visão.
- B=0: recuperação.
- N_B=1: paciente pertence ao grupo raro de 1%.

### **Observamos um paciente específico**

Suponha que um paciente recebeu tratamento e perdeu a visão: $ T=1, B=1 $

Substituindo na equação:
$
1=1\cdot N_B+0\cdot(1-N_B)
$

Logo: $ N_B=1$

Descobrimos que ele pertence ao grupo raro.

### **Fazemos a pergunta contrafactual**

O que teria acontecido se esse mesmo paciente não tivesse recebido tratamento?

Agora fazemos: $ do(T:=0) $

Mas mantemos a informação obtida sobre o paciente: $ N_B=1 $

Substituindo: $ B=0\cdot 1+(1-0)(1-1) = 0$

Portanto, o modelo conclui que esse paciente teria se recuperado sem o tratamento.

### **Observacao, intervenção e contrafactual**

Um contrafactual também envolve uma intervenção, mas acrescenta uma etapa anterior que é usar as evidências observadas para inferir informações sobre a unidade. Logo:

- *Intervenção:* modificamos o mecanismo causal e estudamos suas consequências na distribuicao dos efeitos, ou seja, o resultado aqui é a distribuição do efeito sob a intervenção. O resultado aqui é uma distribuicao pois usamos distribuicoes do ruido e nao valores exatos de individuos.
    - $\underbrace{P(Y\mid do(X=3))}_{\text{Intervenção}}$

- *Contrafactual:* primeiro utilizamos observações para atualizar nosso conhecimento sobre um individuo depois modificamos hipoteticamente o mecanismo e calculamos o resultado alternativo.
    - $\underbrace{P(Y_3\mid X=2,Y=7)}_{\text{Contrafactual}}$

    - O procedimento contrafactual consiste em três etapas:
        1. *Abdução:* usar as observações para atualizar as distribuições dos ruídos, ou seja, usamos dados para estimar a variavel exogena (ruido) que nao observamos (permite preservar as características ocultas do mesmo indivíduo). Essa estimacao pode ser um unico valor ou uma distribuicao também.
        2. *Ação:* modificar a equação estrutural por meio de uma intervenção em causas
        3. *Predição:* calcular o resultado no cenário alternativo na variavel efeito

- *Condicionamento observacional:* simplesmente olhar a distribuicao atual, ou seja, não alteramos nenhuma equação estrutural e somente selecionamos observações em que X=3
    - $ \underbrace{P(Y\mid X=3)}_{\text{Observação}}$

## **Representação canônica de SCMs**

Em um SCM $E := f_E(C, N_E)$, quando você fixa o ruído de um indivíduo específico ($N_E = n_E$), a equação vira uma função determinística de $C$ para $E$.   A sacada da representação canônica é parar de pensar em $N_E$ como um "número aleatório" que entra na fórmula, e passar a pensar que cada valor possível de $N_E$ já É uma função determinística. Ou seja, o ruído apenas sorteia qual função vai governar aquele indivíduo

### **Exemplo**

Considere $C,E\in\{0,1\}$, com ruídos independentes de C

**SCM A:**
$$
E:=N_E,\qquad N_E\sim Ber(0{,}5)
$$

O ruído seleciona as funções constantes 0 ou 1.

- 50% dos indivíduos: $(E_0,E_1)=(0,0)$.
- 50% dos indivíduos: $(E_0,E_1)=(1,1)$.

**SCM B:**

$$
E:=C\oplus N_E,\qquad N_E\sim Ber(0{,}5)
$$

O ruído seleciona as funções identidade ou negação (XOR).

- 50% dos indivíduos: $(E_0,E_1)=(0,1)$.
- 50% dos indivíduos: $(E_0,E_1)=(1,0)$.


Ou seja, ambos apresentam as mesmas distribuições observacionais e intervencionais: $ P(E_0=1)=P(E_1=1)=0{,}5 $

Porém, seus contrafactuais são diferentes:

- **SCM A:** mudar \(C\) nunca altera \(E\) para o mesmo indivíduo.
- **SCM B:** mudar \(C\) sempre altera \(E\) para o mesmo indivíduo.

Dois SCMs podem gerar as mesmas distribuições observacionais e intervencionais, mas contrafactuais diferentes

- **Intervenções:** dependem das distribuições marginais $P(E_0)$ e $P(E_1)$, em que $E_c$ é o efeito sob $do(C=c)$
- **Contrafactuais:** podem depender da distribuição conjunta $P(E_0,E_1)$, que descreve como os resultados potenciais se relacionam para o mesmo indivíduo

Portanto, conhecer todas as distribuições intervencionais não é necessariamente suficiente para determinar os contrafactuais.

## **Problemas**

1. Dado o modelo gerar 200 observações independentes da distribuição conjunta de (X,Y)
    $$
    X:=Y^2+N_X
    $$

    $$
    Y:=N_Y
    $$

    com:
    $$
    N_X,N_Y\overset{iid}{\sim}\mathcal N(0,1)
    $$

    - Resposta:

        ```py

            import numpy as np

            rng = np.random.default_rng(42)

            ny = rng.normal(0, 1, 200)
            nx = rng.normal(0, 1, 200)

            y = ny
            x = y**2 + nx
        ```
2. Dado 2 modelos, uma única distribuição intervencional permite distinguir os dois modelos ?

    Modelo 1:
    $$
    X:=Y+N_X,\qquad Y:=N_Y
    $$

    Portanto:
    $$
    Y\longrightarrow X
    $$

    Modelo 2:
    $$
    X:=M_X,\qquad Y:=X+M_Y
    $$

    Portanto:
    $$
    X\longrightarrow Y
    $$

    - Resposta:

        Se fixarmos X = x, sendo x um valor fixo qualquer, no modelo 1 Y:= Ny enquanto no 2 Y:= x + My, porém fazendo dessa maneira pode acontecer de Ny por sorte assumir um valor igual a x + My.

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

  
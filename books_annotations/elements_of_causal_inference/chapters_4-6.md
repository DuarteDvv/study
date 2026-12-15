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

- Se X causa Y (relação causal) então sabemos o mecanismo que gerou X é P(X) e o mecanismo que gerou Y é P(Y|X). Devido ao ICM eles são informacionalment independentes e portanto conhecer mais exemplos de causa não permite inferir nada sobre P(Y|X).

    

- Se Y causa X (relação anticausal) então sabemos que o mecanismo que gerou X é P(X|Y) e o que gerou Y é P(Y). Pelo teorema de Bayes sabemos que P(Y|X) = P(X|Y)P(Y)/P(X), ou seja, aqui ter mais informação sobre a distribuição P(X) nos da informação.

    


![alt text](imgs/causal_vs_anticausal_ssl.png)
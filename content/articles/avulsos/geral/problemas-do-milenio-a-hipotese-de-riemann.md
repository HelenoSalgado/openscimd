---
title: "Problemas do Milênio: A Hipótese de Riemann"
authors:
  - name: "Enrico Bombieri"
    affiliation: "Institute for Advanced Study, Princeton, NJ 08540"
summary: "Exposição oficial de Enrico Bombieri para os Problemas do Milênio do Clay Mathematics Institute sobre a Hipótese de Riemann. Apresenta a definição da função zeta de Riemann ζ(s), sua equação funcional e prolongamento analítico, a função ξ(t) e o enunciado preciso da conjectura quanto aos zeros não triviais na reta crítica Re(s) = 1/2. Percorre o desenvolvimento histórico de Euler, Gauss, Legendre, Dirichlet e Tchebychev até a memória fundadora de Riemann de 1859, discute a generalização às funções L globais e formas de onda de Maass, examina as evidências numéricas, os teoremas de densidade e de proporção na reta crítica, a teoria análoga das variedades algébricas sobre corpos finitos culminando no teorema de Deligne, a fórmula explícita de Weil, os teoremas do índice algébrico de Severi e Hodge, as correlações de espaçamento de matrizes aleatórias e as questões estruturais em aberto."
date: "2000-05-24"
pages: "1–11"
copyright: "Clay Mathematics Institute"
license: "CC BY 4.0"
language: "pt-BR"
originalLanguage: "en"
categories:
  - Matemática
keywords:
  - Fórmula Explícita de Weil
  - Funções L
  - Função Zeta de Riemann
  - Hipótese de Riemann
  - Problemas do Milênio
  - Teoria Analítica dos Números
  - Variedades sobre Corpos Finitos
---

## I. O Problema[^ne1]

A função zeta de Riemann é a função da variável complexa $s$, definida no semiplano[^1] $\Re(s) > 1$ pela série absolutamente convergente

$$
\zeta(s) := \sum_{n=1}^\infty \frac{1}{n^s},
$$

e em todo o plano complexo $\mathbb{C}$ por prolongamento analítico. Conforme demonstrado por Riemann, $\zeta(s)$ estende-se a $\mathbb{C}$ como uma função meromorfa com apenas um polo simples em $s = 1$, de resíduo $1$, e satisfaz a equação funcional

$$
\pi^{-s/2}\Gamma\left(\frac{s}{2}\right)\zeta(s) = \pi^{-(1-s)/2}\Gamma\left(\frac{1-s}{2}\right)\zeta(1-s). \tag{1}
$$

Em uma memória que marcou época, publicada em 1859, Riemann [Ri] obteve uma fórmula analítica para o número de primos até um limite prefixado. Essa fórmula é expressa em termos dos zeros da função zeta, isto é, das soluções $\rho \in \mathbb{C}$ da equação $\zeta(\rho) = 0$.

Nesse artigo, Riemann introduz a função da variável complexa $t$ definida por

$$
\xi(t) = \frac{1}{2} s(s-1)\pi^{-s/2}\Gamma\left(\frac{s}{2}\right)\zeta(s)
$$

com $s = \frac{1}{2} + it$, e mostra que $\xi(t)$ é uma função inteira par de $t$ cujos zeros têm parte imaginária entre $-i/2$ e $i/2$. Ele afirma ainda, esboçando uma demonstração, que no intervalo entre $0$ e $T$ a função $\xi(t)$ possui cerca de $(T/2\pi)\log(T/2\pi) - T/2\pi$ zeros. Riemann prossegue então: “Man findet nun in der That etwa so viel reelle Wurzeln innerhalb dieser Grenzen, und es ist sehr wahrscheinlich, dass alle Wurzeln reell sind.”, o que pode ser traduzido como “Com efeito, encontram-se entre esses limites aproximadamente tantas raízes reais, e é muito provável que todas as raízes sejam reais.”

A afirmação de que todos os zeros da função $\xi(t)$ são reais é a hipótese de Riemann.

A função $\zeta(s)$ possui zeros nos inteiros pares negativos $-2, -4, \dots$ e a eles se refere como os *zeros triviais*. Os demais zeros são os números complexos $\frac{1}{2} + i\alpha$, onde $\alpha$ é um zero de $\xi(t)$. Assim, em termos da função $\zeta(s)$, podemos enunciar

**Hipótese de Riemann.** *Os zeros não triviais de $\zeta(s)$ têm parte real igual a $\frac{1}{2}$.*

Na opinião de muitos matemáticos, a hipótese de Riemann, e sua extensão a classes gerais de funções $L$, é provavelmente hoje o problema aberto mais importante da matemática pura.

## II. História e Significado da Hipótese de Riemann

Para referências relativas à história inicial das funções zeta e da teoria dos números primos, remetemos a Landau [La] e Edwards [Ed].

A conexão entre os números primos e a função zeta, por meio do célebre *produto de Euler*

$$
\zeta(s) = \prod_p (1 - p^{-s})^{-1}
$$

válido para $\Re(s) > 1$, aparece pela primeira vez no livro de Euler *Introductio in Analysin Infinitorum*, publicado em 1748. Euler também estudou os valores de $\zeta(s)$ nos inteiros pares positivos e nos inteiros negativos, e pressentiu uma equação funcional, equivalente à equação funcional de Riemann, para a função estreitamente relacionada $\sum (-1)^{n-1}/n^s$ (veja-se o interessante relato da obra de Euler no livro de Hardy [Hard]).

O problema da distribuição dos números primos recebeu atenção pela primeira vez com Gauss e Legendre, no final do século XVIII. Gauss, em uma carta ao astrônomo Hencke[^nt1] em 1849, declarou ter constatado em seus primeiros anos que o número $\pi(x)$ de primos até $x$ é bem aproximado pela função[^2]

$$
\operatorname{Li}(x) = \int_0^x \frac{\mathrm{d}t}{\log t}.
$$

Em 1837, Dirichlet demonstrou seu famoso teorema da existência de infinitos primos em qualquer progressão aritmética $qn + a$, com $q$ e $a$ inteiros positivos coprimos.

Em 24 de maio de 1848, Tchebychev leu na Academia de São Petersburgo sua primeira memória sobre a distribuição dos números primos, publicada mais tarde em 1850. Ela contém o primeiro estudo da função $\pi(x)$ por métodos analíticos. Tchebychev começa tomando o logaritmo do produto de Euler, obtendo[^3]

$$
-\sum_p \log\left(1 - \frac{1}{p^s}\right) + \log(s-1) = \log\bigl((s-1)\zeta(s)\bigr), \tag{2}
$$

que é o seu ponto de partida.

Em seguida, ele demonstra a fórmula integral

$$
\zeta(s) - 1 - \frac{1}{s-1} = \frac{1}{\Gamma(s)} \int_0^\infty \left(\frac{1}{e^x - 1} - \frac{1}{x}\right) e^{-x} x^{s-1}\,\mathrm{d}x, \tag{3}
$$

da qual deduz que $(s-1)\zeta(s)$ tem limite $1$, e também possui derivadas finitas de qualquer ordem, quando $s$ tende a $1$ pela direita. Observa então que as derivadas de qualquer ordem do primeiro membro de (2) podem ser escritas como uma fração na qual o numerador é um polinômio nas derivadas de $(s-1)\zeta(s)$, e o denominador é uma potência inteira de $(s-1)\zeta(s)$, donde se segue que o primeiro membro de (2) possui derivadas finitas de qualquer ordem quando $s$ tende a $1$ pela direita. A partir disso, ele logra demonstrar que, se houver uma fórmula assintótica para $\pi(x)$ por meio de uma soma finita $\sum a_k x / (\log x)^k$, até uma ordem $O(x/(\log x)^N)$, então $a_k = (k-1)!$ para $k = 1, \dots, N-1$. Trata-se precisamente da expansão assintótica da função $\operatorname{Li}(x)$, confirmando assim a intuição de Gauss.

Um segundo artigo de Tchebychev apresentou demonstrações rigorosas de limitantes superiores e inferiores explícitos para $\pi(x)$, da ordem de grandeza correta. Nele, introduz as funções de contagem

$$
\vartheta(x) = \sum_{p \le x} \log p, \qquad \psi(x) = \vartheta(x) + \vartheta(\sqrt[2]{x}) + \vartheta(\sqrt[3]{x}) + \cdots
$$

e demonstra a identidade[^4]

$$
\sum_{n \le x} \psi\left(\frac{x}{n}\right) = \log [x]!\,.
$$

A partir dessa identidade, ele obtém finalmente limitantes numéricos superiores e inferiores para $\psi(x)$, $\vartheta(x)$ e $\pi(x)$.

Variantes populares do método de Tchebychev, baseadas na integralidade de razões adequadas de fatoriais, originam-se muito mais tarde e não podem ser atribuídas a Tchebychev.

A memória de Riemann sobre $\pi(x)$ é verdadeiramente assombrosa pela novidade das ideias introduzidas. Ele primeiramente escreve $\zeta(s)$ utilizando a fórmula integral, válida para $\Re(s) > 1$:

$$
\zeta(s) = \frac{1}{\Gamma(s)} \int_0^\infty \frac{e^{-x}}{1 - e^{-x}} x^{s-1}\,\mathrm{d}x, \tag{4}
$$

e então deforma o contorno de integração no plano complexo, de modo a obter uma representação válida para qualquer $s$. Isso fornece o prolongamento analítico e a equação funcional de $\zeta(s)$. Em seguida, dá uma segunda demonstração da equação funcional na forma simétrica (1), introduz a função $\xi(t)$ e enuncia algumas de suas propriedades como função da variável complexa $t$.

Riemann prossegue escrevendo o logaritmo do produto de Euler como uma transformada integral, válida para $\Re(s) > 1$:

$$
\frac{1}{s}\log \zeta(s) = \int_1^\infty \Pi(x) x^{-s-1}\,\mathrm{d}x \tag{5}
$$

onde

$$
\Pi(x) = \pi(x) + \frac{1}{2}\pi(\sqrt[2]{x}) + \frac{1}{3}\pi(\sqrt[3]{x}) + \cdots\,.
$$

Por inversão de Fourier, ele consegue expressar $\Pi(x)$ como uma integral complexa e calculá-la usando o cálculo dos resíduos. Os resíduos ocorrem nas singularidades de $\log \zeta(s)$ em $s = 1$ e nos zeros de $\zeta(s)$. Finalmente, uma fórmula de inversão que exprime $\pi(x)$ em termos de $\Pi(x)$ fornece a fórmula de Riemann.

Esse foi um feito notável que imediatamente atraiu muita atenção. Ainda que a linha inicial de ataque de Riemann possa ter sido influenciada por Tchebychev (encontramos várias referências explícitas a Tchebychev no *Nachlass* inédito de Riemann[^5]), sua grande contribuição foi perceber como a distribuição dos números primos é determinada pelos zeros complexos da função zeta.

À primeira vista, a hipótese de Riemann parece ser apenas uma propriedade plausível e interessante da função especial $\zeta(s)$, e o próprio Riemann parece adotar esse ponto de vista. Ele escreve: “Hiervon wäre allerdings ein strenger Beweis zu wünschen; ich habe indess die Aufsuchung desselben nach einigen flüchtigen vergeblichen Versuchen vorläufig bei Seite gelassen, da er für den nächsten Zweck meiner Untersuchung entbehrlich schien.”, o que pode ser traduzido como “Sem dúvida seria desejável ter uma demonstração rigorosa desta proposição; todavia, deixei por ora esta investigação de lado após algumas breves tentativas infrutíferas, porque ela parece desnecessária para o objetivo imediato de meu estudo.”

Por outro lado, não se deve extrair desse comentário a conclusão de que a hipótese de Riemann fosse para Riemann apenas uma observação casual de menor interesse. A validade da hipótese de Riemann equivale a dizer que o desvio do número de primos em relação à média $\operatorname{Li}(x)$ é

$$
\pi(x) = \operatorname{Li}(x) + O\bigl(\sqrt{x}\log x\bigr);
$$

o termo de erro não pode ser muito melhorado, uma vez que se sabe que ele oscila em ambas as direções até a ordem de pelo menos $\operatorname{Li}(\sqrt{x})\log\log\log x$ (Littlewood). Tendo em vista os comentários de Riemann ao final de sua memória acerca da aproximação de $\pi(x)$ por $\operatorname{Li}(x)$, é bastante provável que ele visse como sua hipótese era central para a questão de quão boa é a aproximação de $\pi(x)$ que se pode obter de sua fórmula.

A falsidade da hipótese de Riemann provocaria o caos na distribuição dos números primos. Esse fato por si só destaca a hipótese de Riemann como a principal questão em aberto da teoria dos números primos.

A hipótese de Riemann tornou-se um problema central da matemática pura, e não apenas por suas consequências fundamentais para a lei de distribuição dos números primos. Uma razão é que a função zeta de Riemann não é um objeto isolado, sendo antes o protótipo de uma classe geral de funções, denominadas *funções $L$*, associadas a objetos algébricos (representações automórficas) ou aritméticos (variedades aritméticas); referir-nos-emos a elas como *funções $L$ globais*. São séries de Dirichlet com um produto de Euler adequado, e espera-se que satisfaçam uma equação funcional apropriada e uma hipótese de Riemann. Os fatores do produto de Euler podem também ser considerados como uma espécie de funções zeta de natureza local, que também devem satisfazer uma hipótese de Riemann apropriada (a chamada propriedade de Ramanujan). As propriedades mais importantes dos objetos algébricos ou aritméticos subjacentes a uma função $L$ podem ou devem ser descritas em termos da localização de seus zeros e polos, e dos valores em pontos especiais.

As consequências de uma hipótese de Riemann para funções $L$ globais são importantes e variadas. Mencionamos aqui, para indicar a variedade de situações às quais pode ser aplicada, uma forma efetiva extremamente forte do teorema de densidade de Tchebotarev para corpos numéricos, a representabilidade não trivial de $0$ por uma forma cúbica não singular em $5$ ou mais variáveis (desde que satisfaça as condições de congruência necessárias e apropriadas para solubilidade, Hooley), e o teste determinístico de primalidade em tempo polinomial de Miller. Por outro lado, muitos resultados profundos em teoria dos números que são consequências de uma hipótese de Riemann geral podem ser demonstrados independentemente dela, acrescentando assim peso considerável à validade da conjectura.

Está fora do escopo deste artigo sequer esboçar a definição de funções $L$ globais, remetendo-se em vez disso a Iwaniec e Sarnak [IS] para um levantamento das propriedades esperadas por elas satisfeitas; basta aqui dizer que o estudo das propriedades analíticas dessas funções apresenta dificuldades extraordinárias.

Já o prolongamento analítico de funções $L$ como funções meromorfas ou inteiras só é conhecido em casos especiais. Por exemplo, a equação funcional para a função $L$ de uma curva elíptica sobre $\mathbb{Q}$ e para suas torções por caracteres de Dirichlet é uma consequência fácil da existência de uma parametrização da curva por meio de funções modulares para um grupo de Hecke $\Gamma_0(N)$, sendo a ela equivalente; a verdadeira dificuldade reside em estabelecer essa modularidade. Ninguém sabe como demonstrar essa equação funcional por métodos analíticos. Contudo, a modularidade de curvas elípticas sobre $\mathbb{Q}$ foi estabelecida diretamente, primeiramente no caso semiestável no espetacular trabalho de Wiles [Wi] e de Taylor e Wiles [TW], que conduziu à solução do Último Teorema de Fermat, e depois no caso geral em um *preprint* recente de Breuil, Conrad, Diamond e Taylor.

Nem todas as funções $L$ estão diretamente associadas a objetos aritméticos ou geométricos. O exemplo mais simples de funções $L$ que não têm natureza aritmético-geométrica são as que provêm de formas de onda de Maass para uma superfície de Riemann $X$ uniformizada por um subgrupo aritmético $\Gamma$ de $\operatorname{PGL}(2, \mathbb{R})$. Elas são *pull-backs* $f(z)$, para o espaço de recobrimento universal $\Im(z) > 0$ de $X$, de autofunções simultâneas para a ação do laplaciano hiperbólico e dos operadores de Hecke sobre $X$.

O caso mais importante é novamente o grupo $\Gamma_0(N)$. Nesse caso pode-se introduzir uma noção de *forma de onda primitiva*, análoga à noção de caráter de Dirichlet primitivo, significando que a forma de onda não é induzida a partir de outra forma de onda para um $\Gamma_0(N')$ com $N'$ divisor próprio de $N$. Para uma forma de onda primitiva, a ação dos operadores de Hecke $T_n$ é definida para todo $n$ e a função $L$ pode ser definida como $\sum \lambda_f(n) n^{-s}$, onde $\lambda_f(n)$ é o autovalor de $T_n$ atuando sobre a forma de onda $f(z)$. Tal função $L$ possui um produto de Euler e satisfaz uma equação funcional análoga à de $\zeta(s)$. Espera-se também que satisfaça uma hipótese de Riemann.

Não se conhece até esta data um único exemplo de validade ou falsidade de uma hipótese de Riemann para uma função $L$. A hipótese de Riemann para $\zeta(s)$ não parece ser mais fácil do que para funções $L$ de Dirichlet (exceto possivelmente quanto a zeros reais não triviais), o que leva à visão de que sua solução pode exigir o ataque a problemas muito mais gerais, por meio de ideias inteiramente novas.

## III. Evidências em Favor da Hipótese de Riemann

Não obstante certo ceticismo manifestado no passado, baseado talvez mais no número de tentativas fracassadas de demonstração do que em heurísticas sólidas, é justo dizer que hoje há bastante evidência em seu favor. Já enfatizamos que a hipótese de Riemann geral é coerente com o nosso conhecimento atual da teoria dos números. Há também evidências específicas de natureza mais direta, que passaremos agora a examinar.

Em primeiro lugar, fortes evidências numéricas.

Curiosamente, o primeiro cômputo numérico dos primeiros poucos zeros da função zeta já aparece no *Nachlass* de Riemann. Uma verificação rigorosa da hipótese de Riemann em um intervalo dado pode ser feita numericamente como segue. O número $N(T)$ de zeros de $\zeta(s)$ no retângulo $\mathcal{R}$ com vértices em $-1 - iT$, $2 - iT$, $2 + iT$, $-1 + iT$ é dado pela integral de Cauchy

$$
N(T) - 1 = \frac{1}{2\pi i} \int_{\partial\mathcal{R}} -\frac{\zeta'}{\zeta}(s)\,\mathrm{d}s,
$$

desde que $T$ não seja a parte imaginária de um zero (o $-1$ no primeiro membro dessa fórmula deve-se ao polo simples de $\zeta(s)$ em $s = 1$). A função zeta e sua derivada podem ser computadas com precisão arbitrariamente alta usando a fórmula de somação de MacLaurin ou a fórmula de Riemann-Siegel [Sie]; a quantidade $N(T) - 1$, que é um número inteiro, é então calculada exatamente dividindo-se por $2\pi i$ a avaliação numérica da integral e arredondando-se sua parte real para o inteiro mais próximo (isso tem apenas interesse teórico, e métodos muito melhores estão disponíveis na prática para computar $N(T)$ exatamente). Por outro lado, como $\xi(t)$ é contínua e real para $t$ real, haverá um zero de ordem ímpar entre quaisquer dois pontos nos quais $\xi(t)$ muda de sinal. Escolhendo criteriosamente pontos amostrais, podem-se detectar mudanças de sinal de $\xi(t)$ no intervalo $[-T, T]$. Se o número de mudanças de sinal for igual a $N(T)$, conclui-se que todos os zeros de $\zeta(s)$ em $\mathcal{R}$ são simples e satisfazem a hipótese de Riemann. Desse modo, foi demonstrado por van de Lune, te Riele e Winter [LRW] que os primeiros 1,5 bilhão de zeros de $\zeta(s)$, ordenados por parte imaginária positiva crescente, são simples e satisfazem a hipótese de Riemann.

A hipótese de Riemann é equivalente à afirmação de que todos os máximos locais de $\xi(t)$ são positivos e todos os mínimos locais são negativos, e sugeriu-se que, se existir um contraexemplo, ele deverá estar na vizinhança de picos extraordinariamente grandes de $|\zeta(\frac{1}{2} + it)|$. O intervalo acima para $T$ é $T \cong 5 \times 10^8$ e não é grande o bastante para que $|\zeta(\frac{1}{2} + it)|$ exiba esses picos, os quais se sabe que acabam por ocorrer. Contudo, cálculos adicionais feitos por Odlyzko [Od] em intervalos selecionados mostram que a hipótese de Riemann vale para mais de $3 \times 10^8$ zeros em alturas até[^6] $2 \times 10^{20}$. Esses cálculos também apoiam fortemente conjecturas independentes de Dyson e Montgomery [Mo] concernentes à distribuição dos espaçamentos entre zeros.

Computar zeros de funções $L$ é mais difícil, mas isso foi feito em vários casos, os quais incluem exemplos de funções $L$ de Dirichlet, funções $L$ de curvas elípticas, funções $L$ de Maass e funções $L$ de Artin não abelianas provenientes de corpos numéricos de grau pequeno. Nenhuma exceção a uma hipótese de Riemann generalizada foi encontrada dessa maneira.

Em segundo lugar, sabe-se que eventuais exceções hipotéticas à hipótese de Riemann devem ser raras se nos afastarmos da reta $\Re(s) = \frac{1}{2}$.

Seja $N(\alpha, T)$ o número de zeros de $\zeta(s)$ no retângulo $\alpha \le \Re(s) \le 2$, $0 \le \Im(s) \le T$. O resultado prototípico remonta a Bohr e Landau em 1914, a saber, $N(\alpha, T) = O(T)$ para qualquer $\alpha$ fixo com $\frac{1}{2} < \alpha < 1$. Uma melhoria significativa do resultado de Bohr e Landau foi obtida por Carlson em 1920, obtendo o *teorema de densidade* $N(\alpha, T) = O(T^{4\alpha(1-\alpha)+\varepsilon})$ para qualquer $\varepsilon > 0$ fixo. O fato de o expoente aqui ser estritamente menor do que $1$ é importante para aplicações aritméticas, por exemplo no estudo dos primos em intervalos curtos. O expoente no teorema de Carlson passou por vários refinamentos sucessivos para diferentes faixas de $\alpha$, em particular no intervalo $\frac{3}{4} < \alpha < 1$. Curiosamente, o melhor expoente conhecido até hoje no intervalo $\frac{1}{2} < \alpha \le \frac{3}{4}$ continua sendo o expoente de Ingham $3(1-\alpha)/(2-\alpha)$, obtido em 1940. Para referências a esses resultados, o leitor pode consultar a recente revisão feita por Heath-Brown da clássica monografia de Titchmarsh [Ti], e o livro de Ivic [Iv].

Em terceiro lugar, sabe-se que mais de 40% dos zeros não triviais de $\zeta(s)$ são simples e satisfazem a hipótese de Riemann (Selberg [Sel], Levinson [Le], Conrey [Conr]). A maior parte desses resultados foi estendida a outras funções $L$, incluindo todas as funções $L$ de Dirichlet e funções $L$ associadas a formas modulares ou formas de onda de Maass.

## IV. Evidências Adicionais: Variedades sobre Corpos Finitos

Pode-se dizer que a melhor evidência em favor da hipótese de Riemann provém da teoria correspondente que foi desenvolvida no contexto das variedades algébricas sobre corpos finitos. A situação mais simples é a seguinte.

Seja $C$ uma curva projetiva não singular sobre um corpo finito $\mathbb{F}_q$ com $q = p^a$ elementos, de característica $p$. Seja $\operatorname{Div}(C)$ o grupo aditivo dos divisores sobre $C$ definidos sobre $\mathbb{F}_q$, em outras palavras somas formais finitas $\mathfrak{a} = \sum a_i P_i$ com $a_i \in \mathbb{Z}$ e $P_i$ pontos de $C$ definidos sobre uma extensão finita de $\mathbb{F}_q$, tais que $\phi(\mathfrak{a}) = \mathfrak{a}$, onde $\phi$ é o endomorfismo de Frobenius em $C$ que eleva as coordenadas à $q$-ésima potência. A quantidade $\deg(\mathfrak{a}) = \sum a_i$ é o grau do divisor $\mathfrak{a}$. O divisor $\mathfrak{a}$ é dito efetivo se todo $a_i$ for um inteiro positivo; nesse caso, escrevemos $\mathfrak{a} > 0$. Finalmente, um divisor primo $\mathfrak{p}$ é um divisor positivo que não pode ser expresso como soma de dois divisores positivos. Por definição, a norma de um divisor $\mathfrak{a}$ é $N\mathfrak{a} = q^{\deg(\mathfrak{a})}$.

A função zeta da curva $C$, tal como definida por E. Artin, H. Hasse e F.K. Schmidt, é

$$
\zeta(s, C) = \sum_{\mathfrak{a} > 0} \frac{1}{N\mathfrak{a}^s}.
$$

Essa função possui um produto de Euler

$$
\zeta(s, C) = \prod_{\mathfrak{p}} (1 - N\mathfrak{p}^{-s})^{-1}
$$

e uma equação funcional

$$
q^{(g-1)s}\zeta(s, C) = q^{(g-1)(1-s)}\zeta(1-s, C)
$$

onde $g$ é o gênero da curva $C$; trata-se de uma consequência do teorema de Riemann-Roch. A função $\zeta(s, C)$ é uma função racional da variável $t = q^{-s}$, sendo portanto periódica[^7] com período $2\pi i / \log q$, e tem polos simples nos pontos $s = 2\pi i m / \log q$ e $s = 1 + 2\pi i m / \log q$ para $m \in \mathbb{Z}$. Expressa em termos da variável $t$, a função zeta torna-se uma função racional $Z(t, C)$ de $t$, com polos simples em $t = 1$ e $t = q^{-1}$. O uso da variável $t$, em vez de $q^{-s}$, é mais natural no caso geométrico e referimo-nos a funções Zeta, com Z maiúsculo, para indicar os objetos correspondentes.

A hipótese de Riemann para $\zeta(s, C)$ é a afirmação de que todos os seus zeros têm parte real igual a $\frac{1}{2}$; em termos da função Zeta $Z(t, C)$, a qual tem um numerador de grau $2g$, possui zeros de valor absoluto $q^{-\frac{1}{2}}$.

Isso é fácil de verificar se $g = 0$, pois o numerador é $1$. Se $g = 1$, uma demonstração foi obtida por Hasse em 1934. O caso geral de gênero $g$ arbitrário foi finalmente resolvido por Weil no início da década de 1940 (veja-se sua carta a E. Artin de 10 de julho de 1942, na qual apresenta um esboço completo da teoria das correspondências sobre uma curva [We1]); seus resultados foram posteriormente publicados em forma de livro em 1948 [We2].

Por meio de suas pesquisas, Weil foi conduzido à formulação de conjecturas abrangentes sobre funções Zeta de variedades algébricas gerais sobre corpos finitos, relacionando suas propriedades à estrutura topológica da variedade algébrica subjacente. Aqui a hipótese de Riemann, em forma simplificada, é a afirmação de que os recíprocos dos zeros e polos da função Zeta (as chamadas *raízes características*) têm valor absoluto $q^{d/2}$, com $d$ um inteiro positivo ou $0$, e são interpretados como autovalores do automorfismo de Frobenius atuando na cohomologia da variedade. Depois de M. Artin, A. Grothendieck e J.-L. Verdier terem desenvolvido a ferramenta fundamental da *cohomologia étale*, a demonstração da hipótese de Riemann correspondente para funções Zeta de variedades arbitrárias sobre corpos finitos foi finalmente obtida por Deligne [Del1], [Del2]. O teorema de Deligne certamente figura entre as conquistas culminantes da matemática do século XX. Suas numerosas aplicações à solução de problemas de longa data em teoria dos números, geometria algébrica e matemática discreta testemunham o significado dessas hipóteses de Riemann gerais.

Em nossa opinião, esses resultados no contexto geométrico não podem ser ignorados como irrelevantes para a compreensão da hipótese de Riemann clássica; as analogias são convincentes demais para serem descartadas sumariamente.

## V. Evidências Adicionais: A Fórmula Explícita

Uma generalização conceitualmente importante da fórmula explícita de Riemann para $\pi(x)$, obtida por Weil [We3] em 1952, oferece uma pista sobre o que ainda pode permanecer oculto por trás do problema.

Considere-se a classe $\mathcal{W}$ das funções complexas $f(x)$ na semirreta positiva $\mathbb{R}_+$, contínuas e continuamente diferenciáveis exceto em finitos pontos nos quais tanto $f(x)$ quanto $f'(x)$ têm no máximo uma descontinuidade de primeira espécie, e nos quais o valor de $f(x)$ e de $f'(x)$ é definido como a média dos limites laterais à direita e à esquerda ali tomados. Suponha-se também que exista $\delta > 0$ tal que $f(x) = O(x^\delta)$ quando $x \to 0+$ e $f(x) = O(x^{-1-\delta})$ quando $x \to +\infty$.

Seja $\widetilde{f}(s)$ a transformada de Mellin

$$
\widetilde{f}(s) = \int_0^\infty f(x) x^s\,\frac{\mathrm{d}x}{x},
$$

que é uma função analítica de $s$ para $-\delta < \Re(s) < 1 + \delta$.

Para a função zeta de Riemann, a fórmula de Weil pode ser enunciada como segue. Seja $\Lambda(n) = \log p$ se $n = p^a$ for uma potência de um primo $p$, e $0$ caso contrário. Temos

**Fórmula Explícita.** *Para $f \in \mathcal{W}$ temos*

$$
\begin{aligned}
\widetilde{f}(0) - \sum_\rho \widetilde{f}(\rho) + \widetilde{f}(1) &= \sum_{n=1}^\infty \Lambda(n)\left\{f(n) + \frac{1}{n}f\left(\frac{1}{n}\right)\right\} + (\log 4\pi + \gamma)f(1) \\
&\quad + \int_1^\infty \left\{f(x) + \frac{1}{x}f\left(\frac{1}{x}\right) - \frac{2}{x}f(1)\right\} \frac{\mathrm{d}x}{x - x^{-1}}.
\end{aligned}
$$

Aqui a primeira soma percorre todos os zeros não triviais de $\zeta(s)$ e é entendida como

$$
\lim_{T \to +\infty} \sum_{|\Im(\rho)| < T} \widetilde{f}(\rho).
$$

Em seu artigo, Weil mostrou que há uma fórmula correspondente para funções zeta e funções $L$ de corpos numéricos, bem como para funções Zeta de curvas sobre corpos finitos. Os termos no segundo membro da equação podem ser escritos como uma soma de termos de natureza local, associados aos valores absolutos do corpo numérico subjacente, ou do corpo de funções no caso de curvas sobre um corpo de característica positiva. Ademais, nesse último caso, a fórmula explícita pode ser deduzida da fórmula do ponto fixo de Lefschetz, aplicada ao endomorfismo de Frobenius na curva $C$. Os três termos no primeiro membro, a saber, $\widetilde{f}(0)$, $\sum \widetilde{f}(\rho)$, $\widetilde{f}(1)$, correspondem agora ao traço do automorfismo de Frobenius na cohomologia $l$-ádica de $C$ (o termo interessante $\sum \widetilde{f}(\rho)$ corresponde ao traço em $H^1$), ao passo que o segundo membro corresponde ao número de pontos fixos do endomorfismo de Frobenius, isto é, os divisores primos de grau $1$ em $C$.

Weil também demonstrou que a hipótese de Riemann é equivalente à negatividade do segundo membro para todas as funções $f(x)$ do tipo

$$
f(x) = \int_0^\infty g(xy)\overline{g(y)}\,\mathrm{d}y,
$$

sempre que $g \in \mathcal{W}$ satisfaz as condições adicionais

$$
\int_0^\infty g(x)\,\frac{\mathrm{d}x}{x} = \int_0^\infty g(x)\,\mathrm{d}x = 0.
$$

No caso geométrico de curvas sobre um corpo finito, essa negatividade é uma consequência bastante fácil do *teorema do índice algébrico* para superfícies, a saber:

**Teorema do Índice Algébrico.** *Seja $X$ uma superfície projetiva não singular definida sobre um corpo algebricamente fechado. Então a forma quadrática de autointerseção $(D \cdot D)$, restrita ao grupo dos divisores $D$ sobre $X$ de grau $0$ no mergulho projetivo de $X$, é semidefinida negativa.*

O teorema do índice algébrico para superfícies deve-se essencialmente a Severi[^8] em 1906 [Sev,§2,Teo.I]. A demonstração usa o teorema de Riemann-Roch sobre $X$ e a finitude das famílias de curvas sobre $X$ de um grau dado; nenhuma outra demonstração por métodos algébricos é conhecida até o presente, embora muito mais tarde vários autores tenham redescoberto independentemente o argumento de Severi.

O teorema do índice algébrico para variedades projetivas não singulares de dimensão par sobre os números complexos foi formulado e demonstrado pela primeira vez por Hodge, como consequência de sua teoria das formas harmônicas. Nenhuma demonstração algébrica do teorema de Hodge é conhecida, e permanece um problema aberto fundamental estendê-lo ao caso de variedades sobre corpos de característica positiva.

O trabalho de Montgomery [Mo], Odlyzko [Od] e Rudnick e Sarnak [RS] sobre correlações para espaçamentos de zeros de $\xi(t)$ sugere que as funções $L$ podem ser agrupadas em algumas poucas famílias, em cada uma das quais a correlação de espaçamento é universal; a correlação de espaçamento conjecturada é a mesma que a da distribuição limite dos autovalores de matrizes aleatórias ortogonais, unitárias ou simpléticas em famílias universais adequadas, quando a dimensão tende a $\infty$. Tudo isso é compatível com a visão expressa por Hilbert e Pólya de que os zeros de $\xi(t)$ poderiam ser os autovalores de um operador linear autoadjunto em um espaço de Hilbert apropriado. Deve-se também notar que uma teoria incondicional correspondente para as correlações de espaçamento de raízes características de funções Zeta de famílias de variedades algébricas sobre um corpo finito foi desenvolvida por Katz e Sarnak [KS], utilizando métodos introduzidos por Deligne em sua demonstração da hipótese de Riemann para variedades sobre corpos finitos. Assim, o problema das correlações de espaçamento para zeros de funções $L$ revela-se muito profundo.

Tudo isso conduz a várias questões básicas.

Há uma teoria no caso global que desempenhe o mesmo papel que a cohomologia desempenha para funções Zeta de variedades sobre um corpo de característica positiva? Há um análogo de um automorfismo de Frobenius no caso clássico? Há um teorema geral do índice mediante o qual se possa demonstrar a hipótese de Riemann clássica? Estamos aqui no domínio das conjecturas e da especulação. No cenário adélico proposto por Tate e Weil, os artigos [Conn], [Den], [Hara] oferecem vislumbres de uma possível formulação para esses problemas básicos.

Por outro lado, há funções $L$, tais como aquelas ligadas às formas de onda de Maass, que não parecem originar-se da geometria e para as quais ainda esperamos que uma hipótese de Riemann seja válida. Para elas, não dispomos de modelos algébricos e geométricos que orientem nosso pensamento, e ideias inteiramente novas podem ser necessárias para estudar esses objetos intrigantes.

## Referências

**[Conn]** A. Connes, Trace formula in noncommutative geometry and the zeros of the Riemann zeta function, *Selecta Math. (NS)* **5** (1999), 29–106.

**[Conr]** J.B. Conrey, More than two fifths of the zeros of the Riemann zeta function are on the critical line, *J. reine angew. Math.* **399** (1989), 1–26.

**[Del1]** P. Deligne, La Conjecture de Weil I, *Publications Math. IHES* **43** (1974), 273–308.

**[Del2]** P. Deligne, La Conjecture de Weil II, *Publications Math. IHES* **52** (1980), 137–252.

**[Den]** C. Deninger, Some analogies between number theory and dynamical systems on foliated spaces, *Proc. Int. Congress Math. Berlin 1998*, Vol. I, 163–186.

**[Ed]** H.M. Edwards, *Riemann’s Zeta Function*, Academic Press, New York – London 1974.

**[Hara]** S. Haran, Index theory, potential theory, and the Riemann hypothesis, *L-functions and Arithmetic, Durham 1990*, LMS Lecture Notes **153** (1991), 257–270.

**[Hard]** G.H. Hardy, *Divergent Series*, Oxford Univ. Press 1949, Ch. II, 23–26.

**[IS]** H. Iwaniec and P. Sarnak, Perspectives on the Analytic Theory of $L$-Functions, to appear in proceedings of the conference *Visions 2000*, Tel Aviv.

**[Iv]** A. Ivič, *The Riemann Zeta-Function - The Theory of the Riemann Zeta-Function with Applications*, John Wiley & Sons Inc., New York - Chichester - Brisbane - Toronto - Singapore 1985.

**[KS]** N.M. Katz and P. Sarnak, Random matrices, Frobenius eigenvalues and monodromy, *Amer. Math. Soc. Coll. Publ.* **49**, Amer. Math. Soc., Providence RI 1999.

**[La]** E. Landau, *Primzahlen*, Zwei Bd., IInd ed., with an Appendix by Dr. Paul T. Bateman, Chelsea, New York 1953.

**[Le]** N. Levinson, More than one-third of the zeros of the Riemann zeta-function are on $\sigma = 1/2$, *Adv. Math.* **13** (1974), 383–436.

**[LRW]** J. van de Lune, J.J. te Riele and D.T. Winter, On the zeros of the Riemann zeta function in the critical strip, IV, *Math. of Comp.* **46** (1986), 667–681.

**[Mo]** H.L. Montgomery, Distribution of the Zeros of the Riemann Zeta Function, *Proceedings Int. Cong. Math. Vancouver 1974*, Vol. I, 379–381.

**[Od]** A.M. Odlyzko, Supercomputers and the Riemann zeta function, *Supercomputing 89: Supercomputing Structures & Computations*, Proc. 4-th Intern. Conf. on Supercomputing, L.P. Kartashev and S.I. Kartashev (eds.), International Supercomputing Institute 1989, 348–352.

**[Ri]** B. Riemann, Ueber die Anzahl der Primzahlen unter einer gegebenen Grösse, *Monat. der Königl. Preuss. Akad. der Wissen. zu Berlin aus der Jahre 1859* (1860), 671–680; also, *Gesammelte math. Werke und wissensch. Nachlass*, 2. Aufl. 1892, 145–155.

**[RS]** Z. Rudnick and P. Sarnak, Zeros of principal $L$-functions and random matrix theory, *Duke Math. J.* **82** (1996), 269–322.

**[Sel]** A. Selberg, On the zeros of the zeta-function of Riemann, *Der Kong. Norske Vidensk. Selsk. Forhand.* **15** (1942), 59–62; also, *Collected Papers*, Springer-Verlag, Berlin - Heidelberg - New York 1989, Vol. I, 156–159.

**[Sev]** F. Severi, Sulla totalità delle curve algebriche tracciate sopra una superficie algebrica, *Math. Annalen* **62** (1906), 194–225.

**[Sie]** C.L. Siegel, Über Riemanns Nachlaß zur analytischen Zahlentheorie, *Quellen und Studien zur Geschichte der Mathematik, Astronomie und Physik* **2** (1932), 45–80; also *Gesammelte Abhandlungen*, Springer-Verlag, Berlin - Heidelberg - New York 1966, Bd. I, 275–310.

**[Ti]** E.C. Titchmarsh, *The Theory of the Riemann Zeta Function*, 2nd ed. revised by R.D. Heath-Brown, Oxford Univ. Press 1986.

**[TW]** R. Taylor and A. Wiles, Ring theoretic properties of certain Hecke algebras, *Annals of Math.* **141** (1995), 553–572.

**[We1]** A. Weil, *Œuvres Scientifiques–Collected Papers*, corrected 2nd printing, Springer-Verlag, New York - Berlin 1980, Vol. I, 280–298.

**[We2]** A. Weil, *Sur les Courbes Algébriques et les Variétés qui s’en déduisent*, Hermann & Cie, Paris 1948.

**[We3]** A. Weil, Sur les “formules explicites” de la théorie des nombres premiers, *Meddelanden Från Lunds Univ. Mat. Sem.* (dédié à M. Riesz), (1952), 252–265; also, *Œuvres Scientifiques–Collected Papers*, corrected 2nd printing, Springer-Verlag, New York - Berlin 1980, Vol. II, 48–61.

**[Wi]** A. Wiles, Modular elliptic curves and Fermat’s Last Theorem, *Annals of Math.* **141** (1995), 443–551.

---

### Notas Editoriais

[^ne1]: **Proveniência e Afiliação**: Texto oficial da exposição do problema para os *Millennium Prize Problems* do Clay Mathematics Institute (2000), intitulado originalmente *Problems of the Millennium: the Riemann Hypothesis*. Ao final do corpo do artigo original registra-se a afiliação institucional do autor: *Institute for Advanced Study, Princeton, NJ 08540*.

### Notas do Tradutor

[^nt1]: Mantém-se aqui a grafia *Hencke* tal como figura no texto-fonte de Bombieri (referindo-se historicamente ao astrônomo Johann Franz Encke).

### Notas do Autor

[^1]: Denotamos por $\Re(s)$ e $\Im(s)$ as partes real e imaginária da variável complexa $s$. O uso da variável $s$ já se encontra no célebre trabalho de Dirichlet de 1837 sobre primos em progressão aritmética.

[^2]: A integral é um valor principal no sentido de Cauchy.

[^3]: Tchebychev usa $1 + \rho$ em lugar do nosso $s$. Escrevemos suas fórmulas em notação moderna.

[^4]: Aqui $[x]$ denota a parte inteira de $x$.

[^5]: O *Nachlass* consiste nas notas inéditas de Riemann e é conservado na biblioteca matemática da Universidade de Göttingen. A parte relativa à função zeta foi analisada em profundidade por C.L. Siegel [Sie].

[^6]: Os cálculos mais recentes de Odlyzko, que estão próximos da conclusão, explorarão completamente o intervalo $[10^{22}, 10^{22} + 10^{10}]$.

[^7]: Da mesma forma, $\zeta(s)$ é quase periódica em qualquer semiplano $\Re(s) \ge 1 + \delta$, $\delta > 0$.

[^8]: Severi mostrou que um divisor $D$ sobre $X$ é algebricamente equivalente a $0$ a menos de torção, se tiver grau $0$ e $(D \cdot D) = 0$. Sua demonstração vale, sem modificações, sob a hipótese mais fraca $(D \cdot D) \ge 0$, o que fornece o teorema do índice.

---
title: "Sobre o Número de Números Primos Menores do que uma Quantidade Dada"
authors:
  - name: "Bernhard Riemann"
summary: "Memória clássica de Bernhard Riemann apresentada à Academia de Berlim em novembro de 1859 sobre a distribuição dos números primos menores do que uma grandeza dada. Partindo da identidade do produto de Euler e definindo a função zeta ζ(s) da variável complexa s, Riemann estabelece seu prolongamento analítico para todo o plano complexo por meio de uma integral de contorno, demonstra a equação funcional simétrica envolvendo Π(s/2 − 1)π^(−s/2)ζ(s) mediante a identidade da função teta de Jacobi e introduz a função inteira par ξ(t) com s = 1/2 + ti. Estima o número de raízes de ξ(t) = 0 no retângulo crítico até a altura T, enuncia a célebre conjectura de que todas essas raízes são reais, expressa log ξ(t) em produto sobre as raízes e, por inversão de Fourier e integração por partes, deduz a fórmula explícita para a função de contagem ponderada f(x) e, por inversão de Möbius, para a função de contagem de primos F(x), analisando finalmente seus termos periódicos e a aproximação por Li(x)."
date: "1859-11-10"
pages: "1–9"
copyright: "Clay Mathematics Institute"
license: "CC BY 4.0"
language: "pt-BR"
originalLanguage: "en"
categories:
  - Matemática
keywords:
  - Função Zeta de Riemann
  - Hipótese de Riemann
  - Números Primos
  - Teoria Analítica dos Números
  - Teoria dos Números
---

## Comunicação à Academia de Berlim[^ne1][^ne2]

Creio poder exprimir do melhor modo o meu agradecimento pela honra que a Academia em certa medida me conferiu, mediante a minha admissão como um de seus correspondentes, se fizer pronto uso da permissão assim recebida para comunicar uma investigação acerca da acumulação dos números primos; tema que talvez não pareça de todo indigno de tal comunicação, dado o interesse que o próprio *Gauss* e *Dirichlet* nele demonstraram ao longo de um dilatado período.

Para esta investigação, meu ponto de partida é fornecido pela observação de *Euler* de que o produto

$$
\prod \frac{1}{1 - \frac{1}{p^s}} = \sum \frac{1}{n^s},
$$

se substituirmos para $p$ todos os números primos, e para $n$ todos os números inteiros. A função da variável complexa $s$ representada por essas duas expressões, onde quer que convirjam, denoto-a por $\zeta(s)$. Ambas as expressões convergem apenas quando a parte real de $s$ é maior do que $1$; ao mesmo tempo, pode-se encontrar facilmente uma expressão para a função que permanece sempre válida. Fazendo uso da equação

$$
\int_0^\infty e^{-nx} x^{s-1}\,dx = \frac{\Pi(s-1)}{n^s}
$$

vê-se primeiramente que

$$
\Pi(s-1)\zeta(s) = \int_0^\infty \frac{x^{s-1}\,dx}{e^x - 1}.
$$

Se considerarmos agora a integral

$$
\int \frac{(-x)^{s-1}\,dx}{e^x - 1}
$$

de $+\infty$ a $+\infty$, tomada em sentido positivo ao redor de um domínio que inclua o valor $0$, mas nenhum outro ponto de descontinuidade do integrando em seu interior, vê-se facilmente que ela é igual a

$$
(e^{-\pi s i} - e^{\pi s i}) \int_0^\infty \frac{x^{s-1}\,dx}{e^x - 1},
$$

contanto que, na função multívoca $(-x)^{s-1} = e^{(s-1)\log(-x)}$, o logaritmo de $-x$ seja determinado de modo a ser real quando $x$ é negativo. Daí

$$
2 \sin \pi s \, \Pi(s-1)\zeta(s) = i \int_\infty^\infty \frac{(-x)^{s-1}\,dx}{e^x - 1},
$$

onde a integral tem o significado recém-especificado.

Esta equação fornece agora o valor da função $\zeta(s)$ para todos os números complexos $s$ e mostra que essa função é unívoca e finita para todos os valores finitos de $s$, com exceção de $1$, e também que é zero se $s$ for igual a um número inteiro par negativo.

Se a parte real de $s$ for negativa, então, em vez de ser tomada em sentido positivo ao redor do domínio especificado, essa integral também pode ser tomada em sentido negativo ao redor daquele domínio que contém todas as demais quantidades complexas, uma vez que a integral tomada através de valores de módulo infinitamente grande é então infinitamente pequena. Contudo, no interior desse domínio, o integrando possui descontinuidades somente onde $x$ se torna igual a um múltiplo inteiro de $\pm 2\pi i$, e a integral é, assim, igual à soma das integrais tomadas em sentido negativo ao redor desses valores. Mas a integral ao redor do valor $n2\pi i$ é $= (-n2\pi i)^{s-1}(-2\pi i)$; obtém-se disso

$$
2 \sin \pi s \, \Pi(s-1)\zeta(s) = (2\pi)^s \sum n^{s-1} \bigl((-i)^{s-1} + i^{s-1}\bigr),
$$

portanto uma relação entre $\zeta(s)$ e $\zeta(1-s)$, a qual, mediante o uso de propriedades conhecidas da função $\Pi$, pode ser expressa da seguinte maneira:

$$
\Pi\left(\frac{s}{2} - 1\right)\pi^{-\frac{s}{2}}\zeta(s)
$$

permanece inalterada quando $s$ é substituído por $1 - s$.

Essa propriedade da função induziu-me a introduzir, no lugar de $\Pi(s-1)$, a integral $\Pi\left(\frac{s}{2} - 1\right)$ no termo geral da série $\sum \frac{1}{n^s}$, pelo que se obtém uma expressão muito conveniente para a função $\zeta(s)$. Com efeito,

$$
\frac{1}{n^s} \Pi\left(\frac{s}{2} - 1\right)\pi^{-\frac{s}{2}} = \int_0^\infty e^{-nn\pi x} x^{\frac{s}{2}-1}\,dx,
$$

assim, se pusermos

$$
\sum_1^\infty e^{-nn\pi x} = \psi(x)
$$

então

$$
\Pi\left(\frac{s}{2} - 1\right)\pi^{-\frac{s}{2}}\zeta(s) = \int_0^\infty \psi(x) x^{\frac{s}{2}-1}\,dx,
$$

ou, uma vez que[^nt1]

$$
2\psi(x) + 1 = x^{-\frac{1}{2}} \left(2\psi\left(\frac{1}{x}\right) + 1\right), \quad (\text{Jacobi, Fund. S. 184})
$$

$$
\begin{aligned}
\Pi\left(\frac{s}{2} - 1\right)\pi^{-\frac{s}{2}}\zeta(s) &= \int_1^\infty \psi(x) x^{\frac{s}{2}-1}\,dx + \int_1^\infty \psi\left(\frac{1}{x}\right) x^{\frac{s-3}{2}}\,dx \\
&\quad + \frac{1}{2} \int_0^1 \left(x^{\frac{s-3}{2}} - x^{\frac{s}{2}-1}\right) dx \\
&= \frac{1}{s(s-1)} + \int_1^\infty \psi(x) \left(x^{\frac{s}{2}-1} + x^{-\frac{1+s}{2}}\right) dx.
\end{aligned}
$$

Ponho agora $s = \frac{1}{2} + ti$ e

$$
\Pi\left(\frac{s}{2}\right)(s-1)\pi^{-\frac{s}{2}}\zeta(s) = \xi(t),
$$

de modo que

$$
\xi(t) = \frac{1}{2} - \left(tt + \frac{1}{4}\right) \int_1^\infty \psi(x) x^{-\frac{3}{4}} \cos\left(\frac{1}{2} t \log x\right) dx
$$

ou, adicionalmente,

$$
\xi(t) = 4 \int_1^\infty \frac{d\left(x^{\frac{3}{2}}\psi'(x)\right)}{dx} x^{-\frac{1}{4}} \cos\left(\frac{1}{2} t \log x\right) dx.
$$

Essa função é finita para todos os valores finitos de $t$, e deixa-se desenvolver em potências de $tt$ como uma série muito rapidamente convergente. Visto que, para um valor de $s$ cuja parte real é maior do que $1$, $\log \zeta(s) = -\sum \log(1 - p^{-s})$ permanece finito, e visto que o mesmo vale para os logaritmos dos outros fatores de $\xi(t)$, segue-se que a função $\xi(t)$ somente pode anular-se se a parte imaginária de $t$ estiver compreendida entre $\frac{1}{2}i$ e $-\frac{1}{2}i$. O número de raízes de $\xi(t) = 0$ cujas partes reais estão compreendidas entre $0$ e $T$ é aproximadamente

$$
= \frac{T}{2\pi}\log \frac{T}{2\pi} - \frac{T}{2\pi};
$$

pois a integral $\int d\log \xi(t)$, tomada em sentido positivo ao redor da região que consiste nos valores de $t$ cujas partes imaginárias estão compreendidas entre $\frac{1}{2}i$ e $-\frac{1}{2}i$ e cujas partes reais estão compreendidas entre $0$ e $T$, é (a menos de uma fração da ordem de grandeza da quantidade $\frac{1}{T}$) igual a $\left(T\log \frac{T}{2\pi} - T\right)i$; essa integral, porém, é igual ao número de raízes de $\xi(t) = 0$ situadas no interior dessa região, multiplicado por $2\pi i$. Encontra-se com efeito aproximadamente esse número de raízes reais dentro desses limites, e é muito provável que todas as raízes sejam reais. Certamente seria de desejar aqui uma demonstração mais rigorosa; pus contudo de lado provisoriamente a busca desta após algumas tentativas fugazes e infrutíferas, pois parece desnecessária para o próximo objetivo de minha investigação.

Se denotarmos por $\alpha$ todas as raízes da equação $\xi(\alpha) = 0$, pode-se exprimir $\log \xi(t)$ como

$$
\sum \log\left(1 - \frac{tt}{\alpha\alpha}\right) + \log \xi(0);
$$

pois, visto que a densidade das raízes da quantidade $t$ cresce com $t$ apenas como $\log \frac{t}{2\pi}$, segue-se que essa expressão converge e torna-se para um $t$ infinito apenas infinita como $t \log t$; assim, ela difere de $\log \xi(t)$ por uma função de $tt$ que para um $t$ finito permanece contínua e finita e, quando dividida por $tt$, torna-se infinitamente pequena para $t$ infinito. Essa diferença é consequentemente uma constante, cujo valor pode ser determinado pondo $t = 0$.

Com o auxílio desses métodos, o número de números primos que são menores do que $x$ pode agora ser determinado.

Seja $F(x)$ igual a esse número quando $x$ não é exatamente igual a um número primo; mas seja ele maior por $\frac{1}{2}$ quando $x$ é um número primo, de modo que, para qualquer $x$ no qual haja um salto no valor de $F(x)$,

$$
F(x) = \frac{F(x+0) + F(x-0)}{2}.
$$

Se na identidade

$$
\log \zeta(s) = -\sum \log(1 - p^{-s}) = \sum p^{-s} + \frac{1}{2}\sum p^{-2s} + \frac{1}{3}\sum p^{-3s} + \cdots
$$

substituirmos agora[^nt2]

$$
p^{-s} \text{ por } s \int_p^\infty x^{-s-1}\,dx, \quad p^{-2s} \text{ por } s \int_{p^2}^\infty x^{-s-1}\,dx, \dots,
$$

obtém-se

$$
\frac{\log \zeta(s)}{s} = \int_1^\infty f(x) x^{-s-1}\,dx,
$$

se denotarmos

$$
F(x) + \frac{1}{2} F\left(x^{\frac{1}{2}}\right) + \frac{1}{3} F\left(x^{\frac{1}{3}}\right) + \cdots
$$

por $f(x)$.

Esta equação é válida para cada valor complexo $a + bi$ de $s$ para o qual $a > 1$. Se, todavia, a equação

$$
g(s) = \int_0^\infty h(x) x^{-s}\,d\log x
$$

vale dentro desse intervalo, então, fazendo uso do teorema de *Fourier*, pode-se exprimir a função $h$ em termos da função $g$. A equação decompõe-se, se $h(x)$ for real e

$$
g(a + bi) = g_1(b) + i g_2(b),
$$

nas duas seguintes:

$$
g_1(b) = \int_0^\infty h(x) x^{-a} \cos(b \log x)\,d\log x,
$$

$$
i g_2(b) = -i \int_0^\infty h(x) x^{-a} \sin(b \log x)\,d\log x.
$$

Se multiplicarmos ambas as equações por

$$
(\cos(b \log y) + i \sin(b \log y))\,db
$$

e as integrarmos de $-\infty$ a $+\infty$, obtém-se então $\pi h(y) y^{-a}$ no segundo membro em ambas, em virtude dos teoremas de *Fourier*; assim, se somarmos ambas as equações e as multiplicarmos por $iy^a$, obtém-se[^nt3]

$$
2\pi i h(y) = \int_{a - \infty i}^{a + \infty i} g(s) y^s\,ds,
$$

onde a integração é efetuada de modo que a parte real de $s$ permaneça constante.

Para um valor de $y$ no qual há um salto no valor de $h(y)$, a integral assume a média dos valores da função $h$ de ambos os lados do salto. Pela maneira como a função $f$ foi definida, vemos que ela possui a mesma propriedade e, portanto, em plena generalidade,

$$
f(y) = \frac{1}{2\pi i} \int_{a - \infty i}^{a + \infty i} \frac{\log \zeta(s)}{s} y^s\,ds.
$$

Pode-se substituir por $\log \zeta$ a expressão

$$
\frac{s}{2}\log \pi - \log(s-1) - \log \Pi\left(\frac{s}{2}\right) + \sum^\alpha \log\left(1 + \frac{\left(s - \frac{1}{2}\right)^2}{\alpha\alpha}\right) + \log \xi(0)
$$

encontrada anteriormente; contudo, as integrais dos termos individuais dessa expressão não convergem quando estendidas ao infinito, razão pela qual convém converter a equação anterior por meio de integração por partes em

$$
f(x) = -\frac{1}{2\pi i} \frac{1}{\log x} \int_{a - \infty i}^{a + \infty i} \frac{d\frac{\log \zeta(s)}{s}}{ds} x^s\,ds
$$

Visto que

$$
-\log \Pi\left(\frac{s}{2}\right) = \lim \left(\sum_{n=1}^{n=m} \log\left(1 + \frac{s}{2n}\right) - \frac{s}{2}\log m\right),
$$

para $m = \infty$ e, portanto,

$$
-\frac{d\frac{1}{s}\log \Pi\left(\frac{s}{2}\right)}{ds} = \sum_1^\infty \frac{d\frac{1}{s}\log\left(1 + \frac{s}{2n}\right)}{ds},
$$

segue-se então que todos os termos da expressão de $f(x)$, com exceção de

$$
\frac{1}{2\pi i} \frac{1}{\log x} \int_{a - \infty i}^{a + \infty i} \frac{1}{ss} \log \xi(0) x^s\,ds = \log \xi(0),
$$

assumem a forma

$$
\pm \frac{1}{2\pi i} \frac{1}{\log x} \int_{a - \infty i}^{a + \infty i} \frac{d\left(\frac{1}{s}\log\left(1 - \frac{s}{\beta}\right)\right)}{ds} x^s\,ds.
$$

Mas agora

$$
\frac{d\left(\frac{1}{s}\log\left(1 - \frac{s}{\beta}\right)\right)}{d\beta} = \frac{1}{(\beta - s)\beta},
$$

e, se a parte real de $s$ for maior do que a parte real de $\beta$,

$$
-\frac{1}{2\pi i} \int_{a - \infty i}^{a + \infty i} \frac{x^s\,ds}{(\beta - s)\beta} = \frac{x^\beta}{\beta} = \int_\infty^x x^{\beta - 1}\,dx,
$$

ou

$$
= \int_0^x x^{\beta - 1}\,dx,
$$

conforme a parte real de $\beta$ seja negativa ou positiva. Tem-se como resultado

$$
\begin{aligned}
\frac{1}{2\pi i} \frac{1}{\log x} \int_{a - \infty i}^{a + \infty i} \frac{d\left(\frac{1}{s}\log\left(1 - \frac{s}{\beta}\right)\right)}{ds} x^s\,ds &= -\frac{1}{2\pi i} \int_{a - \infty i}^{a + \infty i} \frac{1}{s}\log\left(1 - \frac{s}{\beta}\right) x^s\,ds \\
&= \int_\infty^x \frac{x^{\beta - 1}}{\log x}\,dx + \text{const.}
\end{aligned}
$$

no primeiro caso, e

$$
= \int_0^x \frac{x^{\beta - 1}}{\log x}\,dx + \text{const.}
$$

no segundo caso.

No primeiro caso, a constante de integração é determinada fazendo-se a parte real de $\beta$ tornar-se infinitamente negativa; no segundo caso, a integral de $0$ a $x$ assume valores separados por $2\pi i$, conforme a integração seja tomada através de valores complexos com argumento positivo ou negativo, e torna-se infinitamente pequena, para o primeiro caminho, quando o coeficiente de $i$ no valor de $\beta$ se torna infinitamente positivo, mas, para o último, quando esse coeficiente se torna infinitamente negativo. Disso se vê como, no primeiro membro, $\log\left(1 - \frac{s}{\beta}\right)$ deve ser determinado a fim de que as constantes de integração desapareçam.

Mediante a inserção desses valores na expressão de $f(x)$, obtém-se

$$
f(x) = Li(x) - \sum^\alpha \left(Li\left(x^{\frac{1}{2} + \alpha i}\right) + Li\left(x^{\frac{1}{2} - \alpha i}\right)\right) + \int_x^\infty \frac{1}{x^2 - 1} \frac{dx}{x \log x} + \log \xi(0),
$$

se em $\sum^\alpha$ substituirmos para $\alpha$ todas as raízes positivas (ou raízes que têm parte real positiva) da equação $\xi(\alpha) = 0$, ordenadas segundo sua grandeza. Pode-se mostrar facilmente, por meio de uma discussão mais aprofundada da função $\xi$, que com essa ordenação dos termos o valor da série

$$
\sum \left(Li\left(x^{\frac{1}{2} + \alpha i}\right) + Li\left(x^{\frac{1}{2} - \alpha i}\right)\right) \log x
$$

concorda com o valor limite para o qual

$$
\frac{1}{2\pi i} \int_{a - bi}^{a + bi} \frac{d \frac{1}{s} \sum \log\left(1 + \frac{\left(s - \frac{1}{2}\right)^2}{\alpha\alpha}\right)}{ds} x^s\,ds
$$

converge à medida que a quantidade $b$ cresce sem limite; todavia, quando reordenada, pode assumir qualquer valor real arbitrário.

A partir de $f(x)$ obtém-se $F(x)$ por inversão da relação

$$
f(x) = \sum \frac{1}{n} F\left(x^{\frac{1}{n}}\right),
$$

para obter a equação

$$
F(x) = \sum (-1)^\mu \frac{1}{m} f\left(x^{\frac{1}{m}}\right),
$$

na qual se substitui para $m$ a série constituída por aqueles números naturais que não são divisíveis por nenhum quadrado além de $1$, e na qual $\mu$ denota o número de fatores primos de $m$.

Se restringirmos $\sum^\alpha$ a um número finito de termos, então a derivada da expressão de $f(x)$ ou, a menos de uma parte que diminui muito rapidamente com o crescimento de $x$,

$$
\frac{1}{\log x} - 2 \sum^\alpha \frac{\cos(\alpha \log x) x^{-\frac{1}{2}}}{\log x}
$$

dá uma expressão aproximada para a densidade do número primo $+$ metade da densidade dos quadrados dos números primos $+$ um terço da densidade dos cubos dos números primos etc. na grandeza $x$.

A conhecida expressão aproximada $F(x) = Li(x)$ é, portanto, válida até quantidades da ordem $x^{\frac{1}{2}}$ e fornece um valor um tanto grande demais; pois os termos não periódicos na expressão de $F(x)$ são, aparte quantidades que não crescem infinitas com $x$:

$$
Li(x) - \frac{1}{2} Li\left(x^{\frac{1}{2}}\right) - \frac{1}{3} Li\left(x^{\frac{1}{3}}\right) - \frac{1}{5} Li\left(x^{\frac{1}{5}}\right) + \frac{1}{6} Li\left(x^{\frac{1}{6}}\right) - \frac{1}{7} Li\left(x^{\frac{1}{7}}\right) + \cdots
$$

Com efeito, na comparação de $Li(x)$ com o número de números primos menores do que $x$, empreendida por *Gauss* e *Goldschmidt* e levada até $x = \text{três milhões}$, esse número mostrou-se, nos primeiros cem mil, sempre menor do que $Li(x)$; de fato, a diferença cresce, com muitas flutuações, gradualmente com $x$. Mas também o aumento e a diminuição na densidade dos primos de um lugar para outro, que depende dos termos periódicos, já despertou atenção, sem que contudo se tenha observado qualquer lei que reja esse comportamento. Em qualquer contagem futura seria interessante acompanhar a influência dos termos periódicos individuais na expressão da densidade dos números primos. Um comportamento mais regular do que o de $F(x)$ seria exibido pela função $f(x)$, que já no primeiro cento se vê muito distintamente concordar em média com $Li(x) + \log \xi(0)$.

---

### Notas Editoriais

[^ne1]: **Proveniência e Matriz**: Tradução para o português baseada na versão inglesa de David R. Wilkins, *On the Number of Prime Numbers less than a Given Quantity*, dezembro de 1998, traduzida do original alemão *Ueber die Anzahl der Primzahlen unter einer gegebenen Grösse* (*Monatsberichte der Berliner Akademie*, novembro de 1859, pp. 671–680), disponibilizada pelo Clay Mathematics Institute, com cotejo pontual do manuscrito autógrafo de Riemann.

[^ne2]: **Notação Histórica**: Preserva-se a notação original de Riemann empregada na matriz de Wilkins, nomeadamente $\Pi(s-1)$ para a função gama deslocada $\Gamma(s)$, $\log$ para o logaritmo natural, $tt$, $\alpha\alpha$ e $ss$ para os quadrados $t^2$, $\alpha^2$ e $s^2$, bem como $Li(x)$ para a função logaritmo integral.

### Notas do Tradutor

[^nt1]: Trata-se da referência abreviada de Riemann a C. G. J. Jacobi, *Fundamenta Nova Theoriae Functionum Ellipticarum* (1829), p. 184 (*S.* = *Seite*, página, em alemão).

[^nt2]: Na página 5 da tradução de Wilkins, ocorre o lapso tipográfico de imprimir $ds$ em vez de $dx$ nas integrais $s \int_p^\infty x^{-s-1}\,ds$ e $s \int_{p^2}^\infty x^{-s-1}\,ds$. O manuscrito autógrafo de Riemann (f. 2) traz claramente a variável de integração $x$ ($dx$), que aqui se restabelece.

[^nt3]: Na mesma página 5 da tradução de Wilkins, lê-se $\pi h(y) y^{-\alpha}$ e $iy^\alpha$ em lugar de $\pi h(y) y^{-a}$ e $iy^a$. Conforme atesta o manuscrito autógrafo de Riemann (f. 2), trata-se da parte real $a$ de $s = a + bi$ (não da raiz $\alpha$), razão pela qual se restabelece $a$ no texto.

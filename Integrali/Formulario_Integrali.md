# Formulario integrali

Versione compatta di [Integrali.md](Integrali.md). Tutte le primitive vanno intese $+\thinspace c$.

## 1. Primitive immediate

| $f$ | $\int f$ | $f$ | $\int f$ | $f$ | $\int f$ |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $k$ | $kx$ | $x^\alpha\ (\alpha\ne-1)$ | $\dfrac{x^{\alpha+1}}{\alpha+1}$ | $\dfrac1x$ | $\log\lvert x\rvert$ |
| $e^x$ | $e^x$ | $a^x$ | $\dfrac{a^x}{\log a}$ | $\log x$ | $x\log x-x$ |
| $\sin x$ | $-\cos x$ | $\cos x$ | $\sin x$ | $\tan x$ | $-\log\lvert\cos x\rvert$ |
| $\dfrac{1}{\cos^2x}$ | $\tan x$ | $\dfrac{1}{\sin^2x}$ | $-\dfrac{1}{\tan x}$ | $\dfrac{1}{\tan x}$ | $\log\lvert\sin x\rvert$ |
| $\dfrac{1}{1+x^2}$ | $\arctan x$ | $\dfrac{1}{a^2+x^2}$ | $\dfrac1a\arctan\dfrac xa$ | $\dfrac{1}{\sqrt{1-x^2}}$ | $\arcsin x$ |
| $\sqrt x$ | $\dfrac23x^{3/2}$ | $\dfrac{1}{\sqrt x}$ | $2\sqrt x$ | $\dfrac{1}{x^2}$ | $-\dfrac1x$ |

**Potenze:** integrando l'esponente **sale** di 1 (è derivando che scende): $\int x^{-2}=\frac{x^{-1}}{-1}$.

## 2. Derivata nascosta: $\int f(\varphi)\cdot\varphi'\thinspace dx=F(\varphi)$

| Integranda | Primitiva | Integranda | Primitiva | Integranda | Primitiva |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $\varphi^\alpha\varphi'$ | $\dfrac{\varphi^{\alpha+1}}{\alpha+1}$ | $\dfrac{\varphi'}{\varphi}$ | $\log\lvert\varphi\rvert$ | $e^\varphi\varphi'$ | $e^\varphi$ |
| $\varphi'\sin\varphi$ | $-\cos\varphi$ | $\varphi'\cos\varphi$ | $\sin\varphi$ | $\dfrac{\varphi'}{1+\varphi^2}$ | $\arctan\varphi$ |
| $\dfrac{\varphi'}{\sqrt{1-\varphi^2}}$ | $\arcsin\varphi$ | $\dfrac{\varphi'}{\cos^2\varphi}$ | $\tan\varphi$ | $f(ax+b)$ | $\dfrac1aF(ax+b)$ |

- Tutto ciò che sta dentro l'integrale deve avere la forma $f(\varphi)\cdot\varphi'$.
- Se a $\varphi'$ manca **una costante**: moltiplichi dentro e dividi fuori, e (fuori)·(dentro) deve dare 1.
- Se manca **una $x$**: non si può, serve un altro metodo.

## 3. Sostituzione

| Da $t=g(x)$ | Da $x=\varphi(t)$ | Estremi |
| :---: | :---: | :---: |
| $dt=g'(x)\thinspace dx\ \Rightarrow\ dx=\dfrac{dt}{g'(x)}$ | $dx=\varphi'(t)\thinspace dt$ | $a\to g(a)$, $\ b\to g(b)$ |

Trasforma **tre cose**: l'integranda, $dx$ e gli estremi. Poi non tornare in $x$.

| Se c'è… | Sostituzione | Se c'è… | Sostituzione |
| :---: | :---: | :---: | :---: |
| $\sqrt[m]{x},\ \sqrt[n]{x}$ | $t=x^{1/\mathrm{mcm}(m,n)}$, $\ x=t^{\mathrm{mcm}}$ | $e^x$ | $t=e^x$, $\ dx=\dfrac{dt}{t}$ |
| $\log x$ e $\dfrac1x$ | $t=\log x$, $\ dt=\dfrac{dx}{x}$ | $\sqrt{a^2-x^2}$ | $x=a\sin t$ |
| $\sqrt{ax+b}$ | $t=\sqrt{ax+b}$ | solo $\sin x,\cos x$ | $t=\tan\dfrac x2$ |

Con $t=\tan\frac x2$: $\ \sin x=\dfrac{2t}{1+t^2}$, $\ \cos x=\dfrac{1-t^2}{1+t^2}$, $\ dx=\dfrac{2\thinspace dt}{1+t^2}$.

## 4. Per parti: $\int f\cdot g'=f\cdot g-\int g\cdot f'$

| Prodotto | Derivi ($f$) | Integri ($g'$) |
| :--- | :---: | :---: |
| polinomio $\times$ $e^x$, $\sin x$, $\cos x$ | il polinomio | l'altro |
| polinomio $\times$ $\log x$, $\arctan x$ | $\log x$ / $\arctan x$ | il polinomio |
| $\log x$ o $\arctan x$ da soli | $\log x$ / $\arctan x$ | $g'=1$ |
| $e^x\sin x$, $e^x\cos x$ | uno qualsiasi, **due volte** | ritorna l'integrale di partenza: risolvi come un'equazione |

- $g$ si calcola **una volta** e si usa in tutti e due i termini.
- Il meno davanti a $\int g\thinspace f'$ va moltiplicato per tutto: se $f'$ è negativa, i segni si annullano.

## 5. Frazioni di polinomi

1. Grado del numeratore $\ge$ grado del denominatore: prima fai la **divisione** (Ruffini se il divisore è $x-a$), $\dfrac{N}{D}=Q+\dfrac{R}{D}$.
2. **Fratti semplici:** $\dfrac{N}{(x-a)(x-b)}=\dfrac{A}{x-a}+\dfrac{B}{x-b}$, con $N=A(x-b)+B(x-a)$. Trovi $A$ con $x=a$ e $B$ con $x=b$.
3. Ogni addendo dà un logaritmo: $\displaystyle\int\frac{A}{ax+b}\thinspace dx=\frac Aa\log\lvert ax+b\rvert$.

| Denominatore | Risultato |
| :---: | :---: |
| $x^2+a^2$ | $\dfrac1a\arctan\dfrac xa$ |
| $(x-a)^2$ | $-\dfrac{1}{x-a}$ |

**Ruffini:** coefficienti in riga, con lo $0$ per le potenze mancanti. Abbassi il primo, poi ripeti "moltiplica per $a$ e somma". L'ultimo numero è il resto.

## 6. Integrali definiti e funzione integrale

| Formula | Significato |
| :---: | :--- |
| $\int_a^bf=F(b)-F(a)$ | **sopra** meno **sotto**; il $+c$ non si scrive |
| $\int_a^bf=-\int_b^af$ | scambiando gli estremi cambia segno |
| $\int_a^bf=\int_a^cf+\int_c^bf$ | additività: si spezza dove cambia segno il modulo |
| $\dfrac{d}{dx}\int_a^xf(t)\thinspace dt=f(x)$ | teorema fondamentale del calcolo |
| $\dfrac{d}{dx}\int_{\alpha(x)}^{\beta(x)}f(t)\thinspace dt=f(\beta)\thinspace\beta'-f(\alpha)\thinspace\alpha'$ | con gli estremi variabili |
| $\int_a^bf=f(c)\thinspace(b-a)$ | media integrale, per qualche $c\in[a,b]$ |

## 7. Trucchi

| Trucco | Formula |
| :--- | :---: |
| Dispari su $[-a,a]$ | $\int_{-a}^af=0$ |
| Pari su $[-a,a]$ | $\int_{-a}^af=2\int_0^af$ |
| Periodo $T$ | $\int_a^{a+T}f=\int_0^Tf$ |
| Seni e coseni al quadrato | $\sin^2x=\frac{1-\cos2x}{2}$, $\ \cos^2x=\frac{1+\cos2x}{2}$ |
| Su un periodo intero | $\int_0^{2\pi}\sin^2x\thinspace dx=\int_0^{2\pi}\cos^2x\thinspace dx=\pi$ |
| Area di mezzo cerchio | $\int_{-r}^r\sqrt{r^2-x^2}\thinspace dx=\frac{\pi r^2}{2}$ |
| Riflessione degli estremi | $\int_a^bf(x)\thinspace dx=\int_a^bf(a+b-x)\thinspace dx$ |
| Seno e coseno "si scambiano" | $\int_0^{\pi/2}\sin^nx\thinspace dx=\int_0^{\pi/2}\cos^nx\thinspace dx$ |
| Tangente | riscrivi $\tan x=\frac{\sin x}{\cos x}$, così ottieni la forma $\frac{\varphi'}{\varphi}$ |
| Integrali impropri | $\int_1^{\infty}\frac{dx}{x^p}$ converge se $p>1$; $\ \int_0^1\frac{dx}{x^p}$ converge se $p<1$ |
| Controllo | deriva il risultato: devi ritrovare l'integranda |

**Werner** (prodotti di seni e coseni con frequenze diverse):

| Prodotto | Somma |
| :---: | :---: |
| $\sin a\cos b$ | $\frac12[\sin(a+b)+\sin(a-b)]$ |
| $\sin a\sin b$ | $\frac12[\cos(a-b)-\cos(a+b)]$ |
| $\cos a\cos b$ | $\frac12[\cos(a-b)+\cos(a+b)]$ |

## 8. Errori da non fare

| Sbagliato | Giusto |
| :---: | :---: |
| $\int x^{-2}=\dfrac{x^{-3}}{-3}$ | $\int x^{-2}=\dfrac{x^{-1}}{-1}=-\dfrac1x$ |
| $\int\dfrac1{g}=\dfrac{1}{\int g}$ | non esiste una regola del genere |
| $\int f\cdot g=\int f\cdot\int g$ | si spezzano solo le **somme** |
| $F(a)-F(b)$ | $F(b)-F(a)$ |
| sostituzione con estremi o $dx$ non trasformati | trasforma integranda, $dx$ ed estremi |
| fuori $4$, dentro $\frac12$ | (fuori)·(dentro) $=1$ |
| $\log(-a)=-\log a$ | $\log\frac1a=-\log a$ |
| $\cos(-a)=-\cos a$ | $\cos(-a)=\cos a$ (pari); $\ \sin(-a)=-\sin a$ (dispari) |
| fratti semplici con grado del numeratore $\ge$ grado del denominatore | prima la divisione |

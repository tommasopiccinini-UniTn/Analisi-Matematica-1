# Mappa degli integrali

Da usare come formulario per gli esercizi: parti dalla mappa, rispondi alle domande e scendi fino alla sezione con le formule. Ogni sezione rimanda alla spiegazione completa in [Integrali.md](Integrali.md). Tutte le primitive vanno intese $+\thinspace c$.

## Mappa

```mermaid
flowchart TD
    S["Che integrale ho davanti?"] --> D{"Ha gli estremi?<br/>(definito)"}
    S --> FI["C'è x in un estremo?<br/>Funzione integrale → sez. 2"]
    D -- sì --> V["Controlli veloci → sez. 1<br/>simmetrico? modulo? periodo? improprio?"]
    V -- "risolto senza calcoli" --> FINE["Fine"]
    V -- "serve la primitiva" --> P
    D -- "no (indefinito)" --> P["Trova la primitiva"]
    P --> T{"È in tabella?<br/>(spezza le somme, porta fuori le costanti)"}
    T -- sì --> TAB["Tabella → sez. 3"]
    T -- no --> C{"Funzione composta con la derivata<br/>dell'interna (a meno di costante)?"}
    C -- sì --> DN["Derivata nascosta → sez. 4"]
    C -- no --> R{"Frazione di polinomi?"}
    R -- sì --> FR["Divisione e fratti semplici → sez. 5"]
    R -- no --> SO{"Radici di x, e^x, log x,<br/>sqrt(a²−x²)?"}
    SO -- sì --> SOS["Sostituzione → sez. 6"]
    SO -- no --> PP{"Prodotto di funzioni<br/>di tipo diverso? log o arctan?"}
    PP -- sì --> PAR["Per parti → sez. 7"]
    PP -- no --> TR["Seni e coseni → sez. 8"]
    TAB --> CHK["Alla fine → sez. 9<br/>F(b) − F(a), controllo derivando"]
    DN --> CHK
    FR --> CHK
    SOS --> CHK
    PAR --> CHK
    TR --> CHK
```

## Percorso

- **Ha gli estremi?** Prima i [controlli veloci](#1-controlli-veloci-sui-definiti), che spesso danno il risultato senza calcoli.
- **C'è $x$ in un estremo?** È una [funzione integrale](#2-funzione-integrale).
- **Serve la primitiva?** Prova in quest'ordine:
  1. [tabella](#3-tabella-delle-primitive), dopo aver spezzato le somme e portato fuori le costanti;
  2. [derivata nascosta](#4-derivata-nascosta);
  3. [frazione di polinomi](#5-frazioni-di-polinomi);
  4. [sostituzione](#6-sostituzione);
  5. [per parti](#7-per-parti);
  6. [seni e coseni](#8-seni-e-coseni).
- **Alla fine:** [valuta e controlla](#9-alla-fine).

## 1. Controlli veloci sui definiti

| Se… | Allora |
| :--- | :--- |
| intervallo simmetrico $[-a,a]$ e integranda **dispari** | $\int_{-a}^af=0$ |
| intervallo simmetrico e integranda **pari** | $\int_{-a}^af=2\int_0^af$ |
| c'è un **modulo** | spezza dove l'argomento cambia segno, togli il modulo con il segno giusto in ogni pezzo |
| intervallo lungo un **periodo** $T$ | $\int_a^{a+T}f=\int_0^Tf$ |
| $\sin^2$ o $\cos^2$ su $[0,2\pi]$ | vale $\pi$ |
| $\sqrt{r^2-x^2}$ su $[-r,r]$ | mezzo cerchio: $\frac{\pi r^2}{2}$ |
| $\sin^n$ o $\cos^n$ su $[0,\frac\pi2]$ | i due integrali sono uguali |
| la funzione cambia rispetto a $a+b-x$ in modo comodo | $\int_a^bf(x)\thinspace dx=\int_a^bf(a+b-x)\thinspace dx$ |
| estremo infinito o funzione che esplode | **improprio**: $\int_1^\infty\frac{dx}{x^p}$ converge se $p>1$, $\ \int_0^1\frac{dx}{x^p}$ converge se $p<1$ |

| Combinazione | Parità |
| :---: | :---: |
| pari · pari, dispari · dispari | pari |
| pari · dispari, dispari dentro dispari | dispari |

Dettagli: [Integrali.md, sezione 9](Integrali.md#9-trucchi-da-test).

## 2. Funzione integrale

| Formula | Quando |
| :---: | :--- |
| $\dfrac{d}{dx}\displaystyle\int_a^xf(t)\thinspace dt=f(x)$ | estremo superiore $x$ |
| $\dfrac{d}{dx}\displaystyle\int_{\alpha(x)}^{\beta(x)}f(t)\thinspace dt=f(\beta)\thinspace\beta'-f(\alpha)\thinspace\alpha'$ | estremi funzioni di $x$ |
| $\int_a^af=0$ | valore nel punto in cui gli estremi coincidono |

Non serve trovare la primitiva: spesso non esiste in forma elementare, come per $e^{-t^2}$. Dettagli: [Integrali.md, sezione 8](Integrali.md#8-funzione-integrale-e-teorema-fondamentale).

## 3. Tabella delle primitive

| $f$ | $\int f$ | $f$ | $\int f$ | $f$ | $\int f$ |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $k$ | $kx$ | $x^\alpha\ (\alpha\ne-1)$ | $\dfrac{x^{\alpha+1}}{\alpha+1}$ | $\dfrac1x$ | $\log\lvert x\rvert$ |
| $e^x$ | $e^x$ | $a^x$ | $\dfrac{a^x}{\log a}$ | $\log x$ | $x\log x-x$ |
| $\sin x$ | $-\cos x$ | $\cos x$ | $\sin x$ | $\tan x$ | $-\log\lvert\cos x\rvert$ |
| $\dfrac{1}{\cos^2x}$ | $\tan x$ | $\dfrac{1}{\sin^2x}$ | $-\dfrac{1}{\tan x}$ | $\dfrac{1}{\tan x}$ | $\log\lvert\sin x\rvert$ |
| $\dfrac{1}{1+x^2}$ | $\arctan x$ | $\dfrac{1}{a^2+x^2}$ | $\dfrac1a\arctan\dfrac xa$ | $\dfrac{1}{\sqrt{1-x^2}}$ | $\arcsin x$ |
| $\sqrt x$ | $\dfrac23x^{3/2}$ | $\dfrac{1}{\sqrt x}$ | $2\sqrt x$ | $\dfrac{1}{x^2}$ | $-\dfrac1x$ |

- **Linearità:** le somme si spezzano e le costanti escono. I prodotti **non** si spezzano.
- **Potenze:** integrando, l'esponente **sale** di 1.

Dettagli: [Integrali.md, sezione 2](Integrali.md#2-tabella-delle-primitive).

## 4. Derivata nascosta

**Forma richiesta:** tutto ciò che sta dentro l'integrale deve essere $f(\varphi(x))\cdot\varphi'(x)$, e il risultato è $F(\varphi(x))$.

| Integranda | Primitiva | Integranda | Primitiva | Integranda | Primitiva |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $\varphi^\alpha\varphi'$ | $\dfrac{\varphi^{\alpha+1}}{\alpha+1}$ | $\dfrac{\varphi'}{\varphi}$ | $\log\lvert\varphi\rvert$ | $e^\varphi\varphi'$ | $e^\varphi$ |
| $\varphi'\sin\varphi$ | $-\cos\varphi$ | $\varphi'\cos\varphi$ | $\sin\varphi$ | $\dfrac{\varphi'}{1+\varphi^2}$ | $\arctan\varphi$ |
| $\dfrac{\varphi'}{\sqrt{1-\varphi^2}}$ | $\arcsin\varphi$ | $\dfrac{\varphi'}{\cos^2\varphi}$ | $\tan\varphi$ | $f(ax+b)$ | $\dfrac1aF(ax+b)$ |

1. Trova la funzione interna $\varphi$ e calcola $\varphi'$.
2. Se a $\varphi'$ manca **una costante**: moltiplichi dentro e dividi fuori, e (fuori)·(dentro) deve dare 1.
3. Se manca **una $x$**: questo metodo non va, passa alle sezioni 6 o 7.

Dettagli: [Integrali.md, sezione 3](Integrali.md#3-la-derivata-nascosta).

## 5. Frazioni di polinomi

| Se… | Allora |
| :--- | :--- |
| grado del numeratore $\ge$ grado del denominatore | **divisione** (Ruffini se il divisore è $x-a$): $\frac ND=Q+\frac RD$ |
| il numeratore è la derivata del denominatore | $\log\lvert D\rvert$ (sezione 4) |
| denominatore $(x-a)(x-b)$ | **fratti semplici**: $\frac{A}{x-a}+\frac{B}{x-b}$ |
| denominatore $x^2+a^2$ | $\frac1a\arctan\frac xa$ |
| denominatore $(x-a)^2$ | $-\frac{1}{x-a}$ |

**Fratti semplici:** uguagli i numeratori, $N=A(x-b)+B(x-a)$, e trovi $A$ con $x=a$ e $B$ con $x=b$. Poi integri ogni **addendo**: $\int\frac{A}{ax+b}\thinspace dx=\frac Aa\log\lvert ax+b\rvert$.

**Ruffini:** scrivi i coefficienti in riga, con lo $0$ per le potenze mancanti. Abbassi il primo, poi ripeti "moltiplica per $a$ e somma". L'ultimo numero è il resto.

Dettagli: [Integrali.md, sezione 6](Integrali.md#6-fratti-semplici).

## 6. Sostituzione

| Da $t=g(x)$ | Da $x=\varphi(t)$ | Estremi |
| :---: | :---: | :---: |
| $dt=g'(x)\thinspace dx\ \Rightarrow\ dx=\dfrac{dt}{g'(x)}$ | $dx=\varphi'(t)\thinspace dt$ | $a\to g(a)$, $\ b\to g(b)$ |

Trasforma **tre cose**: l'integranda, $dx$ e gli estremi.

| Se c'è… | Sostituzione |
| :--- | :--- |
| $\sqrt[m]x$ e $\sqrt[n]x$ | $t=x^{1/\mathrm{mcm}(m,n)}$, $\ x=t^{\mathrm{mcm}}$ |
| $e^x$ | $t=e^x$, $\ dx=\frac{dt}{t}$ |
| $\log x$ e $\frac1x$ | $t=\log x$, $\ dt=\frac{dx}{x}$ |
| $\sqrt{ax+b}$ | $t=\sqrt{ax+b}$ |
| $\sqrt{a^2-x^2}$ | $x=a\sin t$ |
| solo $\sin x$ e $\cos x$ | $t=\tan\frac x2$: $\ \sin x=\frac{2t}{1+t^2}$, $\ \cos x=\frac{1-t^2}{1+t^2}$, $\ dx=\frac{2\thinspace dt}{1+t^2}$ |

Dopo la sostituzione di solito esce una frazione di polinomi (sezione 5). Dettagli: [Integrali.md, sezione 4](Integrali.md#4-sostituzione).

## 7. Per parti

**Formula:** $\displaystyle\int f\cdot g'\thinspace dx=f\cdot g-\int g\cdot f'\thinspace dx$

| Prodotto | Derivi ($f$) | Integri ($g'$) |
| :--- | :---: | :---: |
| polinomio · $e^x$, $\sin x$, $\cos x$ | il polinomio | l'altro |
| polinomio · $\log x$, $\arctan x$ | $\log x$ / $\arctan x$ | il polinomio |
| $\log x$ o $\arctan x$ da soli | $\log x$ / $\arctan x$ | $g'=1$ |
| $e^x\sin x$, $e^x\cos x$ | uno qualsiasi, **due volte** | ritorna l'integrale di partenza: risolvi come un'equazione |

- $g$ si calcola **una volta** e si usa in tutti e due i termini.
- Il meno davanti a $\int g\thinspace f'$ moltiplica tutto.
- Una costante davanti a un integrale moltiplica **tutti** i pezzi in cui lo sviluppi.

Dettagli: [Integrali.md, sezione 5](Integrali.md#5-integrazione-per-parti).

## 8. Seni e coseni

| Se c'è… | Allora |
| :--- | :--- |
| $\tan x$ o $\frac{1}{\tan x}$ | riscrivi come $\frac{\sin x}{\cos x}$ o $\frac{\cos x}{\sin x}$: è la forma $\frac{\varphi'}{\varphi}$ |
| $\sin^2x$, $\cos^2x$ | $\sin^2x=\frac{1-\cos2x}{2}$, $\ \cos^2x=\frac{1+\cos2x}{2}$ |
| potenza di uno per l'altro, es. $\cos^kx\sin x$ | derivata nascosta con $\varphi=\cos x$ |
| prodotti con frequenze diverse | **Werner** (tabella sotto) |
| solo seni e coseni, nient'altro funziona | $t=\tan\frac x2$ (sezione 6) |

| Prodotto | Somma |
| :---: | :---: |
| $\sin a\cos b$ | $\frac12[\sin(a+b)+\sin(a-b)]$ |
| $\sin a\sin b$ | $\frac12[\cos(a-b)-\cos(a+b)]$ |
| $\cos a\cos b$ | $\frac12[\cos(a-b)+\cos(a+b)]$ |

Parità: $\cos(-a)=\cos a$ (pari), $\ \sin(-a)=-\sin a$ (dispari).

## 9. Alla fine

| Cosa | Come |
| :--- | :--- |
| definito | $F(b)-F(a)$: **sopra** meno **sotto**, senza $+c$ |
| con la sostituzione | estremi già trasformati: valuti in $t$, senza tornare in $x$ |
| controllo | deriva la primitiva: devi ritrovare l'integranda |
| integrale di un modulo | deve venire positivo |

**Errori da non fare**

| Sbagliato | Giusto |
| :---: | :---: |
| $\int x^{-2}=\dfrac{x^{-3}}{-3}$ | $\int x^{-2}=\dfrac{x^{-1}}{-1}=-\dfrac1x$ |
| $\int\dfrac1{g}=\dfrac{1}{\int g}$ | non esiste una regola del genere |
| $\int f\cdot g=\int f\cdot\int g$ | si spezzano solo le **somme** |
| $F(a)-F(b)$ | $F(b)-F(a)$ |
| sostituzione con $dx$ o estremi non trasformati | trasforma integranda, $dx$ ed estremi |
| fuori $4$, dentro $\frac12$ | (fuori)·(dentro) $=1$ |
| $\log(-a)=-\log a$ | $\log\frac1a=-\log a$ |
| fratti semplici con grado del numeratore $\ge$ grado del denominatore | prima la divisione |

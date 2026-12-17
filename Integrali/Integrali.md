# Integrali

Appunti di **Analisi Matematica 1** — taglio pratico: regole, scorciatoie e trucchi da test per gli integrali. Basati sulle lezioni del 25/11, 30/11 e 01/12.

> Versione essenziale: [Formulario_Integrali.md](Formulario_Integrali.md).

> Integrare è **derivare al contrario**. Nessuna dimostrazione: solo quello che serve per fare i conti e rispondere ai test.

## Indice

1. [Le due idee base](#1-le-due-idee-base)
2. [Tabella delle primitive](#2-tabella-delle-primitive)
3. [La derivata nascosta](#3-la-derivata-nascosta)
4. [Sostituzione](#4-sostituzione)
5. [Integrazione per parti](#5-integrazione-per-parti)
6. [Fratti semplici](#6-fratti-semplici)
7. [Quale metodo usare](#7-quale-metodo-usare)
8. [Funzione integrale e teorema fondamentale](#8-funzione-integrale-e-teorema-fondamentale)
9. [Trucchi da test](#9-trucchi-da-test)
10. [Proprietà dell'integrale](#10-proprietà-dellintegrale)
11. [Prossimi argomenti](#11-prossimi-argomenti)

## 1. Le due idee base

**Integrale indefinito.** $\int f(x)\thinspace dx$ è una **primitiva** $F$, cioè una funzione con $F'=f$, più una costante:

```math
\int f(x)\,dx=F(x)+c\qquad\text{con }F'(x)=f(x).
```

La $+c$ va **sempre** scritta: derivando, una costante sparisce, quindi le primitive di $f$ sono infinite e differiscono per una costante.

**Integrale definito.** $\int_a^b f(x)\thinspace dx$ è un **numero**: l'area con segno sotto il grafico di $f$ fra $a$ e $b$. Si calcola con la **formula fondamentale del calcolo integrale**:

```math
\int_a^b f(x)\,dx=F(b)-F(a).
```

Qui la costante $c$ non serve: in $F(b)-F(a)$ si cancella.

**$dx$ e $dt$.** Indicano la **variabile rispetto a cui integri**. La lettera non conta: $\int_a^b f(t)\thinspace dt=\int_a^b f(x)\thinspace dx$. Si cambia lettera quando quella solita è già occupata, per esempio nella funzione integrale $\int_a^x f(t)\thinspace dt$.

## 2. Tabella delle primitive

È la **tabella delle derivate letta al contrario**. Attenzione a segni e costanti: la derivata di $\cos x$ è $-\sin x$, quindi $\int\sin x\thinspace dx=-\cos x+c$.

| $f(x)$ | $\int f(x)\thinspace dx$ |
| :--- | :--- |
| $x^\alpha$, $\alpha\ne-1$ | $\dfrac{x^{\alpha+1}}{\alpha+1}+c$ |
| $\dfrac1x$ | $\log\lvert x\rvert+c$ |
| $e^x$ | $e^x+c$ |
| $\sin x$ | $-\cos x+c$ |
| $\cos x$ | $\sin x+c$ |
| $\dfrac{1}{\cos^2x}$ | $\tan x+c$ |
| $\dfrac{1}{1+x^2}$ | $\arctan x+c$ |
| $\dfrac{1}{\sqrt{1-x^2}}$ | $\arcsin x+c$ |

**Tassativo: argomento $x$ con coefficiente $1$.** Ogni riga della tabella vale con $x$ da solo. Se al posto di $x$ c'è $ax+b$ si divide per $a$ ($\int\cos(5x)\thinspace dx=\frac15\sin(5x)$); se c'è un $\varphi(x)$ qualsiasi serve $\varphi'$ (sezione 3). Per $\frac{1}{a^2+kx^2}$ si raccoglie prima $k$, così resta $x^2$ con coefficiente $1$:

```math
\int\frac{dx}{3x^2+2}=\frac13\int\frac{dx}{\frac23+x^2},\qquad a=\sqrt{\tfrac23}.
```

**Linearità.** Costanti fuori, somme spezzate:

```math
\int\big(\alpha f+\beta g\big)\,dx=\alpha\int f\,dx+\beta\int g\,dx.
```

Esempio: $\int(3x^2+\cos x)\thinspace dx=x^3+\sin x+c$.

Le **regole** di derivazione (prodotto, funzione composta) non si invertono leggendo una tabella: per questo servono la derivata nascosta, la sostituzione e l'integrazione per parti.

## 3. La derivata nascosta

**Funzione composta.** È una funzione dentro un'altra, $f(\varphi(x))$. In $\cos(x^2)$ la funzione **esterna** è $\cos$, quella **interna** è $\varphi(x)=x^2$. Si deriva con la regola della catena:

```math
\big(f(\varphi(x))\big)'=f'(\varphi(x))\cdot\varphi'(x).
```

**La regola generale.** Prendi una qualsiasi primitiva $F$ della tabella (sezione 2) e metti dentro $\varphi$ al posto di $x$:

```math
\int f(\varphi(x))\cdot\varphi'(x)\,dx=F(\varphi(x))+c.
```

Vale per **ogni** riga della tabella: tutte le forme qui sotto sono casi particolari di questa regola.

**Quella a sinistra è la forma che deve avere tutto ciò che sta dentro l'integrale** per usare la derivata nascosta: la funzione composta $f(\varphi(x))$ **moltiplicata per** la derivata della funzione interna, $\varphi'(x)$. La funzione composta da sola non basta. Per arrivare a questa forma puoi aggiungere solo **costanti**; se ti servirebbe aggiungere una $x$, questo metodo non funziona.

**La scorciatoia** è la stessa regola letta al contrario. $\varphi$ è una funzione qualsiasi, quella **interna**. Se nell'integrale c'è anche la sua derivata $\varphi'$ come fattore, si integra subito la funzione **esterna**:

| Forma | Risultato | Esempio |
| :--- | :--- | :--- |
| $\sin(\varphi)\thinspace\varphi'$ | $-\cos\varphi+c$ | $\int3x^2\sin(x^3)\thinspace dx=-\cos(x^3)+c$ |
| $\dfrac{\varphi'}{\cos^2\varphi}$ | $\tan\varphi+c$ | $\int\dfrac{2x}{\cos^2(x^2)}\thinspace dx=\tan(x^2)+c$ |
| $\dfrac{\varphi'}{\sqrt{1-\varphi^2}}$ | $\arcsin\varphi+c$ | $\int\dfrac{e^x}{\sqrt{1-e^{2x}}}\thinspace dx=\arcsin(e^x)+c$ |
| $\dfrac{\varphi'}{\varphi}$ | $\log\lvert\varphi\rvert+c$ | $\int\tan x\thinspace dx=\int\dfrac{\sin x}{\cos x}\thinspace dx=-\log\lvert\cos x\rvert+c$ |
| $\varphi^\alpha\thinspace \varphi'$ | $\dfrac{\varphi^{\alpha+1}}{\alpha+1}+c$ | $\int\sin^2x\cos x\thinspace dx=\dfrac{\sin^3x}{3}+c$ |
| $e^{\varphi}\thinspace \varphi'$ | $e^{\varphi}+c$ | $\int2x\thinspace e^{x^2}dx=e^{x^2}+c$ |
| $\cos(\varphi)\thinspace \varphi'$ | $\sin(\varphi)+c$ | $\int2x\cos(x^2)\thinspace dx=\sin(x^2)+c$ |
| $\dfrac{\varphi'}{1+\varphi^2}$ | $\arctan\varphi+c$ | $\int\dfrac{e^x}{1+e^{2x}}\thinspace dx=\arctan(e^x)+c$ |
| $f(ax+b)$ | $\dfrac{F(ax+b)}{a}+c$ | $\int e^{3x}dx=\dfrac{e^{3x}}{3}+c$ |

**Attenzione.** Quasi mai l'integrale è già scritto nella forma $f(\varphi(x))\cdot\varphi'(x)$. Spesso c'è solo $f(\varphi(x))$, oppure c'è $\varphi'$ ma con una costante diversa. La procedura serve a **portarlo** in quella forma.

**Procedura.**

1. **Trova la funzione interna** $\varphi(x)$: è quella "dentro" (sotto la radice, alla base della potenza, dentro $\sin$, all'esponente di $e$…). La funzione esterna $f$ è quella che le sta intorno.
2. **Calcola** $\varphi'(x)$.
3. **Guarda se $\varphi'(x)$ è moltiplicata nell'integrale:**
   - c'è tutta → vai al passo 4;
   - c'è **a meno di una costante**, oppure non c'è ma è una costante → moltiplica **dentro** e dividi **fuori** per quella costante, così compare;
   - manca un pezzo con la $x$ → questo metodo non funziona: sostituzione (sezione 4) o per parti (sezione 5).
4. Ora l'integrale è $\int f(\varphi(x))\cdot\varphi'(x)\thinspace dx$. **Integra solo la funzione esterna** con la tabella, come se $\varphi$ fosse $x$, e lascia $\varphi$ dentro: risultato $F(\varphi(x))+c$.
5. **Verifica derivando.**

**Esempio 1 — $\varphi'$ non si vede:** $\displaystyle\int\cos(5x)\thinspace dx$.

1. Interna: $\varphi(x)=5x$. Esterna: $f=\cos$.
2. $\varphi'(x)=5$.
3. Il $5$ non c'è: è una costante, quindi lo faccio comparire moltiplicando dentro e dividendo fuori:

```math
\int\cos(5x)\,dx=\frac15\int\cos(5x)\cdot5\,dx.
```

4. Adesso è nella forma $\int f(\varphi)\thinspace\varphi'$ con $f=\cos$, quindi $F=\sin$:

```math
\frac15\int\cos(5x)\cdot5\,dx=\frac15\sin(5x)+c.
```

5. Verifica: $\big(\tfrac15\sin(5x)\big)'=\tfrac15\cos(5x)\cdot5=\cos(5x)$ ✓

**Esempio 2 — $\varphi'$ c'è a meno di una costante:** $\displaystyle\int x\cos(x^2)\thinspace dx$.

1. Interna: $\varphi(x)=x^2$. Esterna: $f=\cos$.
2. $\varphi'(x)=2x$.
3. C'è $x$, manca il $2$: moltiplico dentro e divido fuori per $2$.
4. Integro la funzione esterna:

```math
\int x\cos(x^2)\,dx=\frac12\int\cos(x^2)\cdot2x\,dx=\frac12\sin(x^2)+c.
```

5. Verifica: $\big(\tfrac12\sin(x^2)\big)'=\tfrac12\cos(x^2)\cdot2x=x\cos(x^2)$ ✓

**Perché solo una costante.** Una costante può entrare e uscire dall'integrale ($\int k\thinspace g=k\int g$), una $x$ no. Per esempio in $\int\cos(x^2)\thinspace dx$ servirebbe un $2x$ che non c'è e non si può aggiungere: il metodo non funziona.

## 4. Sostituzione

È il **cambio di variabile**: dai un nome nuovo, $t$, a un pezzo dell'integrale per ricondurlo alla tabella.

**Cosa sono $dx$ e $dt$.** $dx$ è un "pezzettino" di $x$: l'integrale somma rettangoli sottilissimi di altezza $f(x)$ e base $dx$. Quando sostituisci, **non basta cambiare il pezzo con $t$**: va trasformato anche $dx$, altrimenti resti con un integrale misto, metà in $t$ e metà in $x$, che non si può integrare.

**Come si trasforma $dx$.** La derivata dice quanto cambia $t$ quando $x$ cambia di poco: $\dfrac{dt}{dx}=t'(x)$. Girando:

```math
dx=\frac{dt}{t'(x)}.
```

Con $t=x^2$ si ha $t'(x)=2x$, quindi $dx=\dfrac{dt}{2x}$. Controllo con i numeri: a $x=3$ si ha $t=9$; spostando $x$ di $0{,}01$, $t=3{,}01^2=9{,}0601$ cambia di circa $0{,}06=2\cdot3\cdot0{,}01$.

**Procedura.**

1. Scegli il pezzo scomodo e poni $t=\varphi(x)$.
2. Calcola $t'(x)$ e sostituisci $dx=\dfrac{dt}{t'(x)}$.
3. Guarda cosa succede alle $x$ rimaste: se **si semplificano** o si **riscrivono in funzione di $t$**, la sostituzione funziona. Se no, prova un'altra sostituzione o un altro metodo.
4. Integri in $t$ e rimetti $x$.

**Esempio:** $\displaystyle\int 2x\thinspace e^{x^2}dx$ con $t=x^2$ e $dx=\dfrac{dt}{2x}$:

```math
\int e^{t}\cdot 2x\cdot\frac{dt}{2x}=\int e^t\,dt=e^t+c=e^{x^2}+c.
```

Il $2x$ dell'integrale si semplifica con il $2x$ di $dx$: per questo "sparisce" il $2$.

**I tre casi possibili**, sempre con $t=x^2$ e $dx=\dfrac{dt}{2x}$:

| Integrale | Cosa succede | Risultato |
| :--- | :--- | :--- |
| $\int x\thinspace e^{x^2}dx$ | $x\cdot\dfrac{dt}{2x}=\dfrac12dt$: la $x$ si semplifica, resta $\frac12$ | $\frac12e^{x^2}+c$ ✓ |
| $\int x^3e^{x^2}dx$ | $x^3=t\cdot x$, quindi $t\thinspace x\cdot\dfrac{dt}{2x}=\dfrac12t\thinspace dt$ | $\frac12\int t\thinspace e^t\thinspace dt$, poi per parti ✓ |
| $\int e^{x^2}dx$ | resta $\dfrac{1}{2x}=\dfrac{1}{2\sqrt t}$: non si semplifica | non funziona ✗ |

L'ultimo non ha proprio una primitiva scritta con funzioni elementari: per questo negli esami $e^{-t^2}$ compare solo dentro una **funzione integrale** (sezione 8).

**Integrali definiti.** Puoi cambiare anche gli **estremi**, da $a,b$ a $\varphi(a),\varphi(b)$, e non tornare a $x$:

```math
\int_a^b f(\varphi(x))\,\varphi'(x)\,dx=\int_{\varphi(a)}^{\varphi(b)}f(t)\,dt.
```

**Esempio con cambio di estremi:** $\displaystyle\int_0^2 2x\thinspace e^{x^2}dx$.

1. Stessa sostituzione: $t=x^2$, $dt=2x\thinspace dx$.
2. Gli estremi erano valori di $x$; li trasformo in valori di $t$ con $t=x^2$:
   - $x=0\ \Rightarrow\ t=0^2=0$;
   - $x=2\ \Rightarrow\ t=2^2=4$.
3. Integro in $t$ con i nuovi estremi, senza tornare a $x$:

```math
\int_0^2 2x\,e^{x^2}dx=\int_0^4 e^t\,dt=e^4-e^0=e^4-1.
```

Controllo con l'altra strada: la primitiva è $e^{x^2}$, quindi $e^{2^2}-e^{0^2}=e^4-1$. Stesso risultato.

## 5. Integrazione per parti

Serve per integrare un **prodotto di due funzioni** quando non c'è una derivata nascosta, per esempio $x\sin x$.

**La ricetta.** Dei due fattori:

- uno lo **derivi**: si chiama $f$;
- l'altro lo **integri**: si chiama $g'$, e la sua primitiva è $g$.

```math
\int f\cdot g'\,dx=\underbrace{f\cdot g}_{f\ \text{originale}}-\int g\cdot\underbrace{f'}_{f\ \text{derivata}}\,dx.
```

**Attenzione:** $f$ compare **due volte**. Nel primo pezzo, $f\cdot g$, resta **così com'è**; la sua derivata $f'$ compare **solo dentro il nuovo integrale**. "Scelgo $f$ per derivarla" vuol dire che sarà $f'$ a finire nell'integrale che resta, e lì deve semplificarsi.

**Come scegliere.** Derivi il fattore che **si semplifica** derivando ($x\to1$, $\log x\to\frac1x$, $\arctan x\to\frac{1}{1+x^2}$) e integri quello che **sai integrare** ($\sin x$, $\cos x$, $e^x$, $1$). Se il nuovo integrale è più complicato di prima, hai scelto al contrario.

| Prodotto | Deriva ($f$) | Integra ($g'$) |
| :--- | :--- | :--- |
| polinomio $\times\ e^x,\sin x,\cos x$ | il polinomio | $e^x,\sin x,\cos x$ |
| polinomio $\times\ \log x,\arctan x$ | $\log x$ o $\arctan x$ | il polinomio |

**Esempio 1:** $\displaystyle\int x\sin x\thinspace dx$.

1. Scelgo $f=x$ (da derivare) e $g'=\sin x$ (da integrare).
2. Calcolo $f'=1$ e $g=-\cos x$.
3. Formula: nel primo pezzo $f$ originale, nell'integrale $f'$:

```math
\int x\sin x\,dx=\underbrace{x\cdot(-\cos x)}_{f\cdot g}-\int\underbrace{(-\cos x)\cdot1}_{g\cdot f'}\,dx=-x\cos x+\int\cos x\,dx.
```

4. L'ultimo integrale è in tabella: $-x\cos x+\sin x+c$.

Con la scelta opposta ($f=\sin x$, $g'=x$) avrei dovuto integrare $x$ in $\frac{x^2}{2}$ e il nuovo integrale sarebbe peggiorato.

**Esempio 2:** $\displaystyle\int\log x\thinspace dx$. Non sembra un prodotto, ma si scrive $1\cdot\log x$.

1. Scelgo $f=\log x$ (non so integrarlo, ma so derivarlo) e $g'=1$.
2. Calcolo $f'=\frac1x$ e $g=x$.
3. Formula:

```math
\int\log x\,dx=\underbrace{x\log x}_{f\cdot g}-\int\underbrace{x\cdot\frac1x}_{g\cdot f'}\,dx=x\log x-\int1\,dx.
```

4. Risultato: $x\log x-x+c$.

**Verifica.** Derivando il risultato devi ritrovare la funzione di partenza: $\big(-x\cos x+\sin x\big)'=-\cos x+x\sin x+\cos x=x\sin x$. ✓

## 6. Fratti semplici

**A cosa servono.** Per integrare una **frazione di polinomi** la si spezza in una **somma** di frazioni semplici, $\frac{A}{x-x_1}+\frac{B}{x-x_2}$, ognuna delle quali dà un logaritmo. Qui c'è il caso più comune: il denominatore si scompone in **due fattori di primo grado diversi**.

### Procedura

**Passo 1 · Confronta i gradi.** Se il grado del numeratore è **maggiore o uguale** a quello del denominatore, prima fai la **divisione**: ottieni quoziente $+\frac{\text{resto}}{\text{denominatore}}$. Il quoziente è un polinomio e si integra subito. I fratti si fanno solo sul resto.
- Se il divisore è di primo grado ($x-a$), puoi usare **Ruffini**.
- Altrimenti usa il trucco **"aggiungi e togli"**: riscrivi il numeratore come denominatore + qualcosa, poi spezza la frazione.

**Passo 2 · Scomponi il denominatore.** Risolvi denominatore $=0$ con la formula: con radici $x_1$ e $x_2$, il denominatore è $(x-x_1)(x-x_2)$.

**Passo 3 · Scrivi la somma.** Una frazione per ogni fattore, con sopra un numero da trovare:

```math
\frac{\text{resto}}{(x-x_1)(x-x_2)}=\frac{A}{x-x_1}+\frac{B}{x-x_2}.
```

$A$ e $B$ sono **numeri** (non contengono $x$) che non conosci ancora.

**Passo 4 · Togli i denominatori.** Moltiplica tutti e due i lati per $(x-x_1)(x-x_2)$. Resta un'uguaglianza senza frazioni:

```math
\text{resto}=A(x-x_2)+B(x-x_1).
```

**Passo 5 · Trova $A$ e $B$.** Questa uguaglianza vale **per ogni $x$**, quindi puoi sostituire i valori che vuoi.
- Metti $x=x_1$: il termine con $B$ diventa $0$ e resta un'equazione con solo $A$, che risolvi dividendo.
- Metti $x=x_2$: sparisce il termine con $A$ e trovi $B$.

**Passo 6 · Integra ogni pezzo.** Ognuno è un logaritmo (derivata nascosta $\frac{\varphi'}{\varphi}$):

```math
\int\frac{A}{x-x_1}\,dx=A\log|x-x_1|+c.
```

Se il fattore è $ax+b$, dividi anche per $a$: $\int\frac{A}{ax+b}\thinspace dx=\frac Aa\log\lvert ax+b\rvert$.

**Passo 7 · Controlla.** Deriva il risultato: devi ritrovare la frazione di partenza.

### Esempio svolto: $\displaystyle\int\frac{x^2}{x^2-3x-4}\thinspace dx$ (VII tutoraggio, 1.(20))

**Passo 1.** Numeratore e denominatore hanno lo **stesso grado** ($2$), quindi serve la divisione. Con il trucco "aggiungi e togli":

```math
x^2=(x^2-3x-4)+(3x+4)\quad\Rightarrow\quad\frac{x^2}{x^2-3x-4}=\frac{x^2-3x-4}{x^2-3x-4}+\frac{3x+4}{x^2-3x-4}=1+\frac{3x+4}{x^2-3x-4}.
```

Quoziente $1$, resto $3x+4$, che ha grado $1<2$: ora si possono fare i fratti.

**Passo 2.** $x^2-3x-4=0$ dà $x=\frac{3\pm5}{2}$, cioè $x=4$ e $x=-1$. Quindi $x^2-3x-4=(x+1)(x-4)$.

**Passo 3.**

```math
\frac{3x+4}{(x+1)(x-4)}=\frac{A}{x+1}+\frac{B}{x-4}.
```

**Passo 4.** Moltiplicando per $(x+1)(x-4)$:

```math
3x+4=A(x-4)+B(x+1).
```

**Passo 5.**
- Con $x=-1$: a sinistra $3(-1)+4=1$; a destra $A(-1-4)+B\cdot0=-5A$. Quindi $1=-5A$, cioè $A=-\frac15$.
- Con $x=4$: a sinistra $3\cdot4+4=16$; a destra $A\cdot0+B(4+1)=5B$. Quindi $16=5B$, cioè $B=\frac{16}5$.

**Passo 6.**

```math
\int\frac{x^2}{x^2-3x-4}\,dx=\int\left(1-\frac{1/5}{x+1}+\frac{16/5}{x-4}\right)dx=x-\frac15\log|x+1|+\frac{16}5\log|x-4|+c.
```

**Passo 7.** Derivando: $1-\frac{1}{5(x+1)}+\frac{16}{5(x-4)}=1+\frac{-(x-4)+16(x+1)}{5(x+1)(x-4)}=1+\frac{3x+4}{(x+1)(x-4)}$ ✓

### Da ricordare

- **Addendi, non fattori.** Si integra un pezzo alla volta solo quando i pezzi sono **sommati**. Se sono **moltiplicati** non si può: $\int f\cdot g\thinspace dx\ne\left(\int f\thinspace dx\right)\cdot g$.
- **Numeratore di grado troppo alto:** sempre prima la divisione, altrimenti i fratti non tornano.
- **Altri casi** (fattori ripetuti, fattori di secondo grado senza radici reali): si aggiungeranno quando servono.

## 7. Quale metodo usare

1. **È in tabella**, magari dopo averlo spezzato con la linearità? Integri direttamente.
2. **C'è una funzione composta** e la derivata della parte interna come fattore? Derivata nascosta o sostituzione.
3. **Non c'è una parte interna**, ma un prodotto di funzioni di tipo diverso? Per parti.
4. **È una frazione di polinomi** con il denominatore che si scompone? Fratti semplici (sezione 6).

## 8. Funzione integrale e teorema fondamentale

Se $f$ è continua, la **funzione integrale**

```math
H(x)=\int_a^x f(t)\,dt
```

è derivabile e vale il **teorema fondamentale del calcolo integrale**:

```math
H'(x)=f(x).
```

Basta mettere $x$ al posto di $t$, **senza calcolare l'integrale**. Esempio (appello 14/07/26): $H(x)=\int_0^xe^{-t^2}dt$ dà $H'(0)=e^{0}=1$.

**Estremo variabile.** Se l'estremo superiore è una funzione $g(x)$, si moltiplica per $g'(x)$:

```math
\frac{d}{dx}\int_a^{g(x)}f(t)\,dt=f(g(x))\cdot g'(x).
```

Esempio (test del 22/01/25): $F(s)=\int_0^{s^2}g(t)\thinspace dt$ dà $F'(s)=2s\thinspace g(s^2)$.

## 9. Trucchi da test

**Pari e dispari.** Si controlla $f(-x)$:

- $f(-x)=f(x)$: $f$ è **pari**, grafico simmetrico rispetto all'asse $y$;
- $f(-x)=-f(x)$: $f$ è **dispari**, grafico simmetrico rispetto all'origine. Per esempio $\sin(-x)=-\sin x$ per ogni $x$.

| Combinazione | Risultato |
| :--- | :--- |
| pari $\cdot$ pari | pari |
| dispari $\cdot$ dispari | pari |
| pari $\cdot$ dispari | dispari |
| dispari dentro dispari, es. $\arctan(\sin x)$ | dispari |

**Intervallo simmetrico** $[-a,a]$:

```math
f\ \text{dispari}\ \Rightarrow\ \int_{-a}^{a}f(x)\,dx=0,\qquad
f\ \text{pari}\ \Rightarrow\ \int_{-a}^{a}f(x)\,dx=2\int_0^{a}f(x)\,dx.
```

Esempio (appello 07/02/24): $\int_{-2}^{2}x^{2024}\arctan(\sin x)\thinspace dx=0$, perché $x^{2024}$ è pari, $\arctan(\sin x)$ è dispari e il prodotto è dispari.

**Modulo.** Con $\lvert\cdot\rvert$ nell'integranda si divide l'intervallo nei punti in cui l'argomento **cambia segno**, e in ogni pezzo si toglie il modulo: con il segno $+$ dove l'argomento è positivo, con il segno $-$ dove è negativo. Si usa l'additività (sezione 10).

**Esempio (lezione 01/12):** $\displaystyle\int_0^2\lvert x^2+2x-3\rvert\thinspace dx$.

1. **Dove cambia segno l'argomento.** $x^2+2x-3=(x+3)(x-1)$ si annulla in $x=-3$ e $x=1$. Dentro $[0,2]$ c'è solo $x=1$: si spezza lì.
2. **Segno nei due pezzi.** È una parabola rivolta verso l'alto, negativa fra le radici: in $[0,1]$ è $\le0$, in $[1,2]$ è $\ge0$.
3. **Tolgo il modulo** (cambiando segno dove è negativo) e integro. Una primitiva di $x^2+2x-3$ è $F(x)=\frac{x^3}{3}+x^2-3x$:

```math
\int_0^2\lvert x^2+2x-3\rvert\,dx=\int_0^1-(x^2+2x-3)\,dx+\int_1^2(x^2+2x-3)\,dx.
```

Ogni integrale definito si calcola con la formula fondamentale, $F(b)-F(a)$: valore della primitiva nell'estremo **superiore** meno valore nell'estremo **inferiore**. Calcolo prima $F$ nei tre punti che servono:

```math
F(0)=0,\qquad
F(1)=\frac13+1-3=\frac13-\frac63=-\frac53,\qquad
F(2)=\frac83+4-6=\frac83-\frac63=\frac23.
```

Primo pezzo, da $a=0$ a $b=1$ (con il segno $-$ davanti, perché lì l'argomento è negativo):

```math
\int_0^1-(x^2+2x-3)\,dx=-\big(F(1)-F(0)\big)=-\Big(-\frac53-0\Big)=\frac53.
```

Secondo pezzo, da $a=1$ a $b=2$:

```math
\int_1^2(x^2+2x-3)\,dx=F(2)-F(1)=\frac23-\Big(-\frac53\Big)=\frac23+\frac53=\frac73.
```

4. **Sommo:** $\dfrac53+\dfrac73=4$.

Controllo: l'integrale di un modulo è un'area, quindi deve venire **positivo**. Senza modulo avresti ottenuto $F(2)-F(0)=\frac23$, un numero diverso: le parti negative si sarebbero sottratte.

## 10. Proprietà dell'integrale

- **Additività:** $\displaystyle\int_a^b f=\int_a^c f+\int_c^b f$.
- **Confronto:** se $f\le g$ allora $\displaystyle\int_a^b f\le\int_a^b g$.
- **Valore assoluto:** $\displaystyle\Big\lvert\int_a^b f\Big\rvert\le\int_a^b\lvert f\rvert$.
- **Media integrale:** se $f$ è continua, esiste $c\in[a,b]$ con $\displaystyle\int_a^b f(x)\thinspace dx=f(c)\thinspace (b-a)$.

## 11. Prossimi argomenti

Negli appelli escono anche gli **integrali impropri** (estremi infiniti o funzione illimitata) e gli altri casi delle **funzioni razionali** (fattori ripetuti, fattori di secondo grado). Non sono ancora nelle lezioni caricate: si aggiungeranno qui quando arriveranno.

# Integrali

> **Come leggerlo.** Ogni sezione inizia con **In breve**. Le procedure sono tabelle da seguire riga per riga. Versione con caratteri grandi e riquadri: [pagina leggibile](https://tommasopiccinini-unitn.github.io/Analisi-Matematica-1/Integrali/). Versione essenziale: [Formulario_Integrali.md](Formulario_Integrali.md).

**Indice** · [1 Idee base](#1-idee-base) · [2 Primitive](#2-tabella-delle-primitive) · [3 Derivata nascosta](#3-la-derivata-nascosta) · [4 Sostituzione](#4-sostituzione) · [5 Per parti](#5-integrazione-per-parti) · [6 Frazioni di polinomi](#6-frazioni-di-polinomi) · [7 Quale metodo](#7-quale-metodo-usare) · [8 Funzione integrale](#8-funzione-integrale) · [9 Trucchi](#9-trucchi-da-test) · [10 Proprietà](#10-proprietà) · [11 Prossimi argomenti](#11-prossimi-argomenti)

---

## 1. Idee base

> **In breve:** integrare è derivare al contrario.

| | |
| :--- | :--- |
| **Indefinito** | $\int f(x)\thinspace dx=F(x)+c$ con $F'=f$ · il $+c$ va **sempre** scritto |
| **Definito** | $\int_a^bf(x)\thinspace dx=F(b)-F(a)$ · è un **numero** (area con segno) · **sopra** meno **sotto** · niente $+c$ |
| **$dx$, $dt$** | dicono **rispetto a quale variabile** integri · la lettera non conta: $\int_a^bf(t)\thinspace dt=\int_a^bf(x)\thinspace dx$ |

---

## 2. Tabella delle primitive

> **In breve:** la tabella delle derivate letta al contrario. Vale solo con argomento $x$ e coefficiente $1$.

| $f$ | $\int f$ | $f$ | $\int f$ |
| :---: | :---: | :---: | :---: |
| $x^\alpha$ ($\alpha\ne-1$) | $\dfrac{x^{\alpha+1}}{\alpha+1}$ | $\dfrac1x$ | $\log\lvert x\rvert$ |
| $e^x$ | $e^x$ | $\sin x$ | $-\cos x$ |
| $\cos x$ | $\sin x$ | $\dfrac{1}{\cos^2x}$ | $\tan x$ |
| $\dfrac{1}{1+x^2}$ | $\arctan x$ | $\dfrac{1}{a^2+x^2}$ | $\dfrac1a\arctan\dfrac xa$ |
| $\dfrac{1}{\sqrt{1-x^2}}$ | $\arcsin x$ | $\log x$ | $x\log x-x$ |

| Regola | |
| :--- | :--- |
| **Coefficiente $1$ (tassativo)** | argomento $ax+b$ → dividi per $a$: $\int\cos(5x)\thinspace dx=\frac15\sin(5x)$ · argomento $\varphi(x)$ qualsiasi → serve $\varphi'$ (sez. 3) · $\frac{1}{a^2+kx^2}$ → raccogli $k$: $\int\frac{dx}{3x^2+2}=\frac13\int\frac{dx}{\frac23+x^2}$, $a=\sqrt{\tfrac23}$ |
| **Linearità** | le costanti escono, le somme si spezzano: $\int(3x^2+\cos x)\thinspace dx=x^3+\sin x+c$ · i **prodotti non** si spezzano |

---

## 3. La derivata nascosta

> **In breve:** se dentro l'integrale c'è $f(\varphi(x))\cdot\varphi'(x)$, il risultato è $F(\varphi(x))$.

```math
\int f(\varphi(x))\cdot\varphi'(x)\,dx=F(\varphi(x))+c
```

| | |
| :--- | :--- |
| **Forma richiesta** | **tutto** l'integrando deve essere la composta $f(\varphi)$ **moltiplicata per** $\varphi'$ · la composta da sola non basta |
| **Cosa puoi aggiungere** | solo **costanti** (moltiplichi dentro, dividi fuori: fuori·dentro $=1$) · una $x$ **no** |

| Forma | Risultato | Esempio |
| :--- | :--- | :--- |
| $\varphi^\alpha\thinspace\varphi'$ | $\dfrac{\varphi^{\alpha+1}}{\alpha+1}$ | $\int\sin^2x\cos x\thinspace dx=\dfrac{\sin^3x}{3}$ |
| $\dfrac{\varphi'}{\varphi}$ | $\log\lvert\varphi\rvert$ | $\int\tan x\thinspace dx=\int\dfrac{\sin x}{\cos x}\thinspace dx=-\log\lvert\cos x\rvert$ |
| $e^\varphi\thinspace\varphi'$ | $e^\varphi$ | $\int2x\thinspace e^{x^2}dx=e^{x^2}$ |
| $\sin(\varphi)\thinspace\varphi'$ | $-\cos\varphi$ | $\int3x^2\sin(x^3)\thinspace dx=-\cos(x^3)$ |
| $\cos(\varphi)\thinspace\varphi'$ | $\sin\varphi$ | $\int2x\cos(x^2)\thinspace dx=\sin(x^2)$ |
| $\dfrac{\varphi'}{\cos^2\varphi}$ | $\tan\varphi$ | $\int\dfrac{2x}{\cos^2(x^2)}\thinspace dx=\tan(x^2)$ |
| $\dfrac{\varphi'}{1+\varphi^2}$ | $\arctan\varphi$ | $\int\dfrac{e^x}{1+e^{2x}}\thinspace dx=\arctan(e^x)$ |
| $\dfrac{\varphi'}{\sqrt{1-\varphi^2}}$ | $\arcsin\varphi$ | $\int\dfrac{e^x}{\sqrt{1-e^{2x}}}\thinspace dx=\arcsin(e^x)$ |
| $f(ax+b)$ | $\dfrac1aF(ax+b)$ | $\int e^{3x}dx=\dfrac{e^{3x}}{3}$ |

### Procedura

| Passo | Cosa fai |
| :---: | :--- |
| **1** | trova la funzione **interna** $\varphi$ (sotto radice, dentro $\sin$, all'esponente…) |
| **2** | calcola $\varphi'$ |
| **3** | $\varphi'$ c'è? **Sì** → passo 4 · **manca una costante** → moltiplica dentro e dividi fuori · **manca una $x$** → sostituzione o per parti |
| **4** | integra **solo la funzione esterna**, lasciando $\varphi$ dentro: $F(\varphi)$ |
| **5** | verifica derivando |

### Esempi

| Integrale | Passi | Risultato |
| :--- | :--- | :--- |
| $\int\cos(5x)\thinspace dx$ | $\varphi=5x$, $\varphi'=5$ non c'è → $\frac15\int\cos(5x)\cdot5\thinspace dx$ | $\frac15\sin(5x)+c$ |
| $\int x\cos(x^2)\thinspace dx$ | $\varphi=x^2$, $\varphi'=2x$, manca il $2$ → $\frac12\int\cos(x^2)\cdot2x\thinspace dx$ | $\frac12\sin(x^2)+c$ |
| $\int\cos(x^2)\thinspace dx$ | servirebbe $2x$: manca una $x$ | non si fa così ✗ |

---

## 4. Sostituzione

> **In breve:** dai un nome nuovo $t$ a un pezzo. Trasformi **tre cose**: l'integrando, $dx$ e (se definito) gli estremi.

```math
t=g(x)\ \Rightarrow\ dx=\frac{dt}{g'(x)}\qquad\qquad x=\varphi(t)\ \Rightarrow\ dx=\varphi'(t)\,dt
```

### Procedura

| Passo | Cosa fai |
| :---: | :--- |
| **1** | scegli il pezzo scomodo: $t=g(x)$ |
| **2** | trasforma $dx=\dfrac{dt}{g'(x)}$ |
| **3** | le $x$ rimaste si **semplificano** o si **riscrivono in $t$**? Sì → avanti · No → altro metodo |
| **4** | nell'integrale **non deve restare nessuna $x$** |
| **5** | integra in $t$ · indefinito: rimetti $t=g(x)$ · definito: usa gli estremi trasformati $g(a)$, $g(b)$ |

### Esempi (con $t=x^2$, $dx=\frac{dt}{2x}$)

| Integrale | Cosa succede | Risultato |
| :--- | :--- | :--- |
| $\int2x\thinspace e^{x^2}dx$ | $2x\cdot\frac{dt}{2x}=dt$ | $e^{x^2}+c$ ✓ |
| $\int x\thinspace e^{x^2}dx$ | $x\cdot\frac{dt}{2x}=\frac12dt$ | $\frac12e^{x^2}+c$ ✓ |
| $\int x^3e^{x^2}dx$ | $x^3=t\cdot x$ → $\frac12\int t\thinspace e^t\thinspace dt$ | poi per parti ✓ |
| $\int e^{x^2}dx$ | resta $\frac{1}{2\sqrt t}$ | non si fa ✗ (compare solo nelle funzioni integrali) |
| $\int_0^22x\thinspace e^{x^2}dx$ | estremi: $x=0\to t=0$, $x=2\to t=4$ | $\int_0^4e^t\thinspace dt=e^4-1$ |

---

## 5. Integrazione per parti

> **In breve:** per un **prodotto**. Un fattore lo **derivi** ($f$), l'altro lo **integri** ($g'$).

```math
\int f\cdot g'\,dx=\underbrace{f\cdot g}_{f\ \text{originale}}-\int g\cdot\underbrace{f'}_{f\ \text{derivata}}\,dx
```

| Regola | |
| :--- | :--- |
| **Fuori / dentro** | fuori $f$ resta **originale** · dentro l'integrale c'è $f'$ · $g$ si calcola **una volta** e va in tutti e due i pezzi |
| **Segni e costanti** | il $-$ e ogni costante davanti moltiplicano **tutto** |
| **Scelta sbagliata?** | se il nuovo integrale è più difficile, inverti $f$ e $g'$ |

| Prodotto | Derivi ($f$) | Integri ($g'$) |
| :--- | :---: | :---: |
| polinomio · $e^x$, $\sin x$, $\cos x$ | il polinomio | l'altro |
| polinomio · $\log x$, $\arctan x$ | $\log x$ / $\arctan x$ | il polinomio |
| $\log x$ o $\arctan x$ da soli | $\log x$ / $\arctan x$ | $g'=1$ |
| polinomio di grado $2$ o $\log^2x$ | come sopra | **due volte** per parti |

| Esempio | Passi | Risultato |
| :--- | :--- | :--- |
| $\int x\sin x\thinspace dx$ | $f=x$, $g=-\cos x$ → $-x\cos x+\int\cos x\thinspace dx$ | $-x\cos x+\sin x+c$ |
| $\int\log x\thinspace dx$ | $f=\log x$, $g'=1$, $g=x$ → $x\log x-\int1\thinspace dx$ | $x\log x-x+c$ |

---

## 6. Frazioni di polinomi

> **In breve:** $\dfrac{N(x)}{D(x)}$. **1)** se serve, dividi · **2)** guarda il $\Delta$ del denominatore: $\Delta>0$ → **fratti semplici**, $\Delta<0$ → **logaritmo + arcotangente**.

### 6A · Divisione (se $\deg N\ge\deg D$)

| | |
| :--- | :--- |
| **Risultato** | $\dfrac ND=Q+\dfrac RD$ · $Q$ (quoziente) è un polinomio: si integra subito · su $\frac RD$ si continua |
| **Trucco "aggiungi e togli"** | scrivi il numeratore come **denominatore + qualcosa**: $\frac{x^2}{x^2+1}=\frac{(x^2+1)-1}{x^2+1}=1-\frac{1}{x^2+1}$ |
| **In colonna** | ripeti: **1** dividi i termini di grado più alto · **2** moltiplica il pezzo trovato per tutto il divisore · **3** sottrai · ti fermi quando il resto ha grado più basso del divisore |
| **Ruffini** | solo con divisore $x-a$ · coefficienti in riga, $0$ per le potenze mancanti · abbassi il primo, poi "moltiplica per $a$ e somma" · l'ultimo numero è il resto |

### 6B · Fratti semplici ($\Delta>0$: due fattori diversi)

| Passo | Cosa fai |
| :---: | :--- |
| **1** | scomponi: $D=(x-x_1)(x-x_2)$, con $x_1$, $x_2$ radici di $D=0$ |
| **2** | scrivi $\dfrac{R}{(x-x_1)(x-x_2)}=\dfrac{A}{x-x_1}+\dfrac{B}{x-x_2}$ · $A$, $B$ sono **numeri** da trovare |
| **3** | togli i denominatori: $R=A(x-x_2)+B(x-x_1)$ · vale **per ogni $x$** |
| **4** | $x=x_1$ → sparisce $B$ → equazione in $A$ · $x=x_2$ → sparisce $A$ → equazione in $B$ |
| **5** | integra ogni **addendo**: $\int\frac{A}{x-x_1}\thinspace dx=A\log\lvert x-x_1\rvert$ (con $ax+b$: $\frac Aa\log\lvert ax+b\rvert$) |

**Esempio** (VII tutoraggio 1.(20)): $\displaystyle\int\frac{x^2}{x^2-3x-4}\thinspace dx$

| Passo | Calcolo |
| :---: | :--- |
| **Divisione** | gradi uguali: $x^2=(x^2-3x-4)+(3x+4)$ → $1+\dfrac{3x+4}{x^2-3x-4}$ |
| **1** | $x^2-3x-4=0$ → $x=\frac{3\pm5}{2}=4,\ -1$ → $(x+1)(x-4)$ |
| **2–3** | $\dfrac{3x+4}{(x+1)(x-4)}=\dfrac{A}{x+1}+\dfrac{B}{x-4}$ → $3x+4=A(x-4)+B(x+1)$ |
| **4** | $x=-1$: sinistra $1$, destra $-5A$ → $A=-\frac15$ · $x=4$: sinistra $16$, destra $5B$ → $B=\frac{16}{5}$ |
| **5** | $\int\left(1-\dfrac{1/5}{x+1}+\dfrac{16/5}{x-4}\right)dx=x-\frac15\log\lvert x+1\rvert+\frac{16}{5}\log\lvert x-4\rvert+c$ |

### 6C · Denominatore con $\Delta<0$ (non si scompone)

> **In breve:** niente fratti. Il resto $Mx+N$ si spezza in **due pezzi**: uno dà un **logaritmo**, l'altro un'**arcotangente**. Per farlo devi **trovare due costanti**, $\alpha$ e $\beta$.

| Simbolo | Cos'è |
| :---: | :--- |
| $Mx+N$ | il numeratore (il resto dopo la divisione), di primo grado: $M$ è il **coefficiente di $x$**, $N$ il **termine noto** · es. in $x+6$: $M=1$, $N=6$ |
| $x^2+bx+c$ | il denominatore (con coefficiente di $x^2$ uguale a $1$; se no, raccoglilo prima) |
| $\alpha$, $\beta$ | le **due costanti da trovare**: $Mx+N=\alpha\thinspace (2x+b)+\beta$ |
| $k$ | da $x^2+bx+c=\left(x+\frac b2\right)^2+k^2$, cioè $k^2=c-\frac{b^2}{4}$ |

| Passo | Cosa fai |
| :---: | :--- |
| **1** | se $\deg N\ge2$, fai prima la divisione (6A) |
| **2** | ⚠️ **trova $\alpha$ e $\beta$** con $Mx+N=\alpha(2x+b)+\beta$, dove $2x+b$ è la derivata del denominatore · $\alpha=\frac M2$ (per far tornare la $x$) · $\beta=N-\alpha b$ (quello che avanza, **senza $x$**) |
| **3** | primo pezzo: $\alpha\displaystyle\int\frac{2x+b}{x^2+bx+c}\thinspace dx=\alpha\log(x^2+bx+c)$ (niente modulo: con $\Delta<0$ è sempre positivo) |
| **4** | completa il quadrato: $x^2+bx+c=\left(x+\frac b2\right)^2+k^2$ |
| **5** | secondo pezzo: $\beta\displaystyle\int\frac{dx}{\left(x+\frac b2\right)^2+k^2}=\frac\beta k\arctan\frac{x+\frac b2}{k}$ (argomento lineare con coefficiente $1$: nessun $\varphi'$ da aggiungere) |

**Esempio** (VII tutoraggio 1.(21)): $\displaystyle\int\frac{x^3-2x^2-x+3}{x^2+x+1}\thinspace dx$

| Passo | Calcolo |
| :---: | :--- |
| **Divisione** | $x^3:x^2=x$ · $x(x^2+x+1)=x^3+x^2+x$ · sottrai → $-3x^2-2x+3$ · $-3x^2:x^2=-3$ · $-3(x^2+x+1)=-3x^2-3x-3$ · sottrai → $x+6$ · **quoziente $x-3$, resto $x+6$** |
| **$\Delta$** | $1-4=-3<0$: non si scompone → metodo 6C |
| **Costanti** ⚠️ | $M=1$, $N=6$, $b=1$ · $\alpha=\frac12$, $\beta=6-\frac12=\frac{11}{2}$ · cioè $x+6=\frac12(2x+1)+\frac{11}{2}$ |
| **Logaritmo** | $\frac12\displaystyle\int\frac{2x+1}{x^2+x+1}\thinspace dx=\frac12\log(x^2+x+1)$ |
| **Quadrato** | $x^2+x+1=\left(x+\frac12\right)^2+\frac34$ → $k=\frac{\sqrt3}{2}$ |
| **Arcotangente** | $\frac{11}{2}\cdot\frac{2}{\sqrt3}\arctan\dfrac{x+\frac12}{\frac{\sqrt3}{2}}=\dfrac{11}{\sqrt3}\arctan\dfrac{2x+1}{\sqrt3}$ |
| **Totale** | $\dfrac{x^2}{2}-3x+\dfrac12\log(x^2+x+1)+\dfrac{11}{\sqrt3}\arctan\dfrac{2x+1}{\sqrt3}+c$ |

| Da ricordare | |
| :--- | :--- |
| **Addendi, non fattori** | si integra un pezzo alla volta solo se i pezzi sono **sommati** |
| **Errore tipico** | in $\alpha\int\frac{2x+1}{\dots}$ la $2x+1$ è la $\varphi'$: **sparisce**, non resta davanti al logaritmo |
| **Altri casi** | fattori ripetuti, $(x-a)^2$ → $-\frac{1}{x-a}$: si aggiungeranno quando servono |

---

## 7. Quale metodo usare

| Domanda | Metodo |
| :--- | :--- |
| È in tabella (dopo aver spezzato le somme)? | tabella (sez. 2) |
| C'è una composta con la derivata dell'interna? | derivata nascosta (sez. 3) |
| Radici di $x$, $e^x$, $\log x$, pezzo scomodo? | sostituzione (sez. 4) |
| Prodotto di funzioni di tipo diverso, $\log$, $\arctan$? | per parti (sez. 5) |
| Frazione di polinomi? | divisione, poi fratti ($\Delta>0$) o log + arctan ($\Delta<0$) (sez. 6) |

---

## 8. Funzione integrale

> **In breve:** la derivata di $\int_a^x f(t)\thinspace dt$ è $f(x)$. **Non** serve calcolare l'integrale.

| Formula | Esempio |
| :--- | :--- |
| $H(x)=\int_a^xf(t)\thinspace dt$ → $H'(x)=f(x)$ | $H=\int_0^xe^{-t^2}dt$ → $H'(0)=e^0=1$ (14/07/26) |
| $\dfrac{d}{dx}\displaystyle\int_a^{g(x)}f(t)\thinspace dt=f(g(x))\cdot g'(x)$ | $F(s)=\int_0^{s^2}g(t)\thinspace dt$ → $F'(s)=2s\thinspace g(s^2)$ (22/01/25) |
| $H(a)=\int_a^af=0$ | valore nel punto in cui gli estremi coincidono |

---

## 9. Trucchi da test

> **In breve:** prima di calcolare, controlla **parità** e **modulo**.

| Parità | |
| :--- | :--- |
| **Pari** | $f(-x)=f(x)$ · simmetrica rispetto all'asse $y$ |
| **Dispari** | $f(-x)=-f(x)$ · simmetrica rispetto all'origine |
| **Prodotti** | pari·pari e dispari·dispari = pari · pari·dispari = dispari · dispari dentro dispari = dispari |
| **Su $[-a,a]$** | dispari → $\int_{-a}^af=0$ · pari → $\int_{-a}^af=2\int_0^af$ · es. $\int_{-2}^2x^{2024}\arctan(\sin x)\thinspace dx=0$ (07/02/24) |

**Modulo** · esempio $\int_0^2\lvert x^2+2x-3\rvert\thinspace dx$ (lezione 01/12)

| Passo | Calcolo |
| :---: | :--- |
| **1 · Dove cambia segno** | $x^2+2x-3=(x+3)(x-1)$ → in $[0,2]$ solo $x=1$ |
| **2 · Segni** | in $[0,1]$ negativo, in $[1,2]$ positivo |
| **3 · Spezza** | $\int_0^1-(x^2+2x-3)\thinspace dx+\int_1^2(x^2+2x-3)\thinspace dx$, con $F=\frac{x^3}{3}+x^2-3x$ |
| **4 · Valori** | $F(0)=0$, $F(1)=-\frac53$, $F(2)=\frac23$ |
| **5 · Calcola** | $-\big(F(1)-F(0)\big)+\big(F(2)-F(1)\big)=\frac53+\frac73=4$ · un modulo dà sempre un risultato **positivo** |

---

## 10. Proprietà

| | |
| :--- | :--- |
| **Additività** | $\int_a^bf=\int_a^cf+\int_c^bf$ |
| **Confronto** | $f\le g$ ⇒ $\int_a^bf\le\int_a^bg$ |
| **Modulo** | $\left\lvert\int_a^bf\right\rvert\le\int_a^b\lvert f\rvert$ |
| **Media integrale** | $f$ continua ⇒ $\int_a^bf=f(c)\thinspace(b-a)$ per qualche $c\in[a,b]$ |

---

## 11. Prossimi argomenti

**Integrali impropri** (estremi infiniti o funzione che esplode) e altri casi delle frazioni di polinomi: si aggiungeranno quando arriveranno nelle lezioni.

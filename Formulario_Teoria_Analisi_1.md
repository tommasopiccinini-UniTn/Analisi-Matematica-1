# Analisi 1 · Formulario per la teoria (crocette)

Basato sulla statistica delle domande di teoria di tutte le prove 2019–2026. Lo *zoccolo duro* (sezione 4) sono i tipi che escono ogni anno.

## 0 · Strategia per le domande "quale è sicuramente vera"

| Passo | Cosa fai |
| :--- | :--- |
| **1 · Testo** | evidenzia cosa ti dà dopo "Sia…": continua? derivabile? intervallo chiuso o aperto? valori? limiti? |
| **2 · Risposte** | in ogni risposta evidenzia cosa **non** ti dà il testo |
| **3 · Scarta** | parti da quelle: se trovi un controesempio (sez. 1), la risposta è falsa |
| **4 · Conferma** | per quella che resta chiediti **quale teorema** la garantisce (sez. 3); se ne hai scartate tre, è quella |

Una cosa che il testo non dice può essere vera solo se la ricavi con un teorema dalle ipotesi. Per le domande di calcolo (limiti, integrali, complessi) non serve: fai il conto.

## 1 · Controesempi e domande in cui servono

| Controesempio | Domanda (prova) | Opzione falsa che smentisce |
| :--- | :--- | :--- |
| $\lvert x\rvert$ | "$f$ limitata su $[0,1]$: quale è corretta?" (27/06/24) | continua ⇒ derivabile |
| $x^4$ | "$f\in C^2$, $x_0$ unico punto di minimo relativo" (27/06/24) | $f''(x_0)>0$ |
| $\frac1x$ | "$f$ continua e illimitata su $(0,+\infty)$" (10/02/26) | se il limite a $+\infty$ esiste, non è finito |
| $1-e^{-x}$ | "$f$ continua su $[0,+\infty)$, $f(0)=0$, limite $1$" (22/01/25) | ha massimo e minimo |
| $e^{-x^2}$ | "$f$ continua, limiti $0$ a $\pm\infty$" (18/02/25) | $f(x)=0$ ha una soluzione |
| $\cos x$ | "$f$ pari, limitata, non costante" (06/11/26) | esiste il limite a $\infty$ |
| costante | "$f:[0,1]\to[0,1]$ non invertibile" (27/06/24) | $f$ non è continua |
| gradino | "$f$ limitata e monotona" (31/10/25) | $f$ è continua |
| $x^2$ sui razionali, $0$ altrove | "$\lvert f(x)\rvert\le x^2$ su $(-1,1)$" (22/01/25) | $f$ continua o derivabile su $(-1,1)$ |
| $(-1)^n$ | "$a_n$ convergente, $b_n\to+\infty$: come è $(-1)^na_nb_n$?" (15/07/24) | che non possa essere limitata e non convergente |
| $\frac1n$ | "$a_n>0$: quale è vera?" (27/06/24) | $\sum a_n^2$ converge ⇒ $\sum a_n$ converge |

## 2 · Controlli veloci

| | |
| :--- | :--- |
| **Valore comodo** nelle opzioni: $x=0$, $n=1$, $z=1$, $z=i$ | **Segno:** integrale di una funzione positiva, quadrato e modulo sono $\ge0$ |
| **Parità:** dispari su $[-a,a]$ ⇒ integrale $0$ | **Complessi:** prima modulo e argomento; $\lvert z^n\rvert=\lvert z\rvert^n$ |

## 3 · Teoremi: a parole e in formula

| Teorema | A parole | In formula | Controesempio se manca un'ipotesi |
| :--- | :--- | :--- | :--- |
| **Zeri** | se $f$ è continua e agli estremi ha segni opposti, si annulla almeno una volta in mezzo | $f$ continua su $[a,b]$, $f(a)\thinspace f(b)<0$ ⇒ $\exists c\in(a,b):\ f(c)=0$ | gradino: $-1$ per $x<0$, $1$ per $x\ge0$ (non continua: salta lo zero) · $e^{-x^2}$ (nessun cambio di segno) |
| **Valori intermedi** | una funzione continua su un intervallo prende tutti i valori compresi fra due suoi valori | $f$ continua, $f(a)<y<f(b)$ ⇒ $\exists c:\ f(c)=y$ | — |
| **Zeri + monotonia** | se in più è strettamente monotona, lo zero è uno solo | $f'>0$ (o $<0$) ⇒ al massimo uno zero | — |
| **Weierstrass** | continua su un intervallo chiuso e limitato ⇒ ha il punto più alto e il più basso | $f$ continua su $[a,b]$ ⇒ $\exists\max,\ \exists\min$ | $\frac1x$ su $(0,1)$ (intervallo non chiuso) |
| **Weierstrass generalizzato** | se agli estremi $f$ tende a valori più bassi di un valore che assume, il massimo c'è (con "più alti", il minimo) | $\lim_{\text{estremi}}f<f(x_0)$ ⇒ $\exists\max$ | $1-e^{-x}$ (il limite $1$ non è raggiunto) |
| **Fermat** | in un massimo o minimo interno la tangente è orizzontale | $x_0$ estremo interno, $f$ derivabile ⇒ $f'(x_0)=0$ | $\lvert x\rvert$ (non derivabile in $0$) |
| **Rolle** | se agli estremi vale lo stesso, in mezzo c'è un punto a tangente orizzontale | $f$ continua su $[a,b]$, derivabile in $(a,b)$, $f(a)=f(b)$ ⇒ $\exists c:\ f'(c)=0$ | $\lvert x\rvert$ su $[-1,1]$ |
| **Lagrange** | in mezzo c'è un punto in cui la pendenza è quella della retta fra gli estremi | stesse ipotesi senza $f(a)=f(b)$ ⇒ $\exists c:\ f'(c)=\frac{f(b)-f(a)}{b-a}$ | $\lvert x\rvert$ |
| **Monotonia** | il segno della derivata dice se sale o scende | $f'>0$ su un intervallo ⇒ $f$ strettamente crescente | — |
| **Derivabile ⇒ continua** | se ha la derivata è anche continua, ma non viceversa | derivabile ⇒ continua | $\lvert x\rvert$: continua ma non derivabile |
| **Fondamentale del calcolo** | la derivata della funzione integrale è la funzione dentro | $f$ continua ⇒ $\left(\int_a^xf(t)\thinspace dt\right)'=f(x)$; con estremo $g(x)$: $f(g(x))\thinspace g'(x)$ | gradino: integrabile ma non continua |
| **Stima con $x^2$** | se $f$ è schiacciata fra $-x^2$ e $x^2$, in $0$ vale $0$ e ha derivata $0$; altrove non si sa niente | $\lvert f(x)\rvert\le x^2$ ⇒ $f(0)=0$, $f'(0)=0$ | $x^2$ sui razionali, $0$ altrove |

### Integrali

| Regola | Ipotesi | Cosa dice | Trabocchetto |
| :--- | :--- | :--- | :--- |
| **Linearità** | $f,g$ integrabili | somme e costanti si separano: $\int_a^b(\alpha f+\beta g)=\alpha\int_a^bf+\beta\int_a^bg$ | col prodotto no: $\int_0^1x\cdot x=\frac13$, ma $\int_0^1x\cdot\int_0^1x=\frac14$ |
| **Additività** | $f$ integrabile, $a<r<b$ | si può spezzare: $\int_a^bf=\int_a^rf+\int_r^bf$ | — |
| **Estremi scambiati** | $f$ integrabile | cambia il segno: $\int_b^af=-\int_a^bf$, e $\int_a^af=0$ | — |
| **Positività** | $f\ge0$, $a<b$ | $\int_a^bf\ge0$ | non al contrario: $\int_{-1}^2x=\frac32>0$, ma $x$ non è sempre $\ge0$ |
| **Monotonia** | $f\ge g$, $a<b$ | funzione più grande, integrale più grande: $\int_a^bf\ge\int_a^bg$ | non al contrario |
| **Modulo** | $f$ integrabile, $a<b$ | $\left\lvert\int_a^bf\right\rvert\le\int_a^b\lvert f\rvert$ | non è un uguale: $\int_{-1}^1x=0$, ma $\int_{-1}^1\lvert x\rvert=1$ |
| **Media** | $f$ **continua** su $[a,b]$ | $f$ prende il suo valore medio: $\exists x_0\in[a,b]:\ f(x_0)=\frac1{b-a}\int_a^bf$ | gradino su $[-1,1]$: media $0$, ma vale solo $-1$ e $1$ |
| **Confronto** (impropri) | $0\le f\le g$ | $\int g$ converge ⇒ $\int f$ converge<br>$\int f$ diverge ⇒ $\int g$ diverge | $\int g$ diverge o $\int f$ converge: nessuna conclusione |
| **Confronto asintotico** (impropri) | $f,g>0$ e $f\sim g$ nel punto problematico | $\int f$ converge ⇔ $\int g$ converge | se cambia segno non vale |
| **Convergenza assoluta** (impropri) | $\int\lvert f\rvert$ converge | $\int f$ converge | non al contrario: $\int_1^{+\infty}\frac{\sin x}{x}dx$ converge, col modulo no |

## 4 · Zoccolo duro

| Limiti di funzioni | | Limiti di successioni | |
| :--- | :--- | :--- | :--- |
| non indeterminata | sostituisci | gerarchia | $\log n\ll n^a\ll b^n\ll n!\ll n^n$ |
| $\frac00$ con prodotti | $\sin u\sim u$, $1-\cos u\sim\frac{u^2}2$, $e^u-1\sim u$, $\log(1+u)\sim u$ | fattoriali | $\frac{(n+k)!}{n!}=(n+1)\cdots(n+k)$ |
| $\frac00$ con somme che si cancellano | Taylor fino al primo termine non nullo | rapporto | $\frac{a_{n+1}}{a_n}\to L$: $L<1$ ⇒ $0$, $L>1$ ⇒ $\infty$ |
| $\frac\infty\infty$ | termini dominanti | $1^\infty$ | $\left(1+\frac an\right)^n\to e^a$ |
| $\infty-\infty$ con radici | $\sqrt A-\sqrt B=\frac{A-B}{\sqrt A+\sqrt B}$ | argomento $\frac1n\to0$ | $n\sin\frac1n\to1$ (equivalenze) |
| $f^g$, $1^\infty$ | $e^{g\log f}$, $\;e^{\lim g(f-1)}$ | binomiali | $\binom nk\sim\frac{n^k}{k!}$ |
| parametro $\alpha$ | $f\sim cx^k$: $\frac{f}{x^\alpha}\to0$ se $\alpha<k$, $c$ se $\alpha=k$, $\infty$ se $\alpha>k$ | oscillanti | $(-1)^n\cdot(\text{qualcosa}\to0)\to0$ |

| Complessi: potenze | | Complessi: equazioni | |
| :--- | :--- | :--- | :--- |
| forma esponenziale | $z=\rho e^{i\theta}$, $\ \rho=\sqrt{x^2+y^2}$, $\theta$ dal quadrante | secondo grado | $z=\frac{-b\pm\sqrt\Delta}{2a}$, con $\Delta<0$: $\sqrt\Delta=i\sqrt{\lvert\Delta\rvert}$ |
| De Moivre | $z^n=\rho^ne^{in\theta}$ | $z^n=w$ | $n$ radici $\sqrt[n]{\lvert w\rvert}\thinspace e^{i\frac{\theta+2k\pi}{n}}$, somma $0$ |
| argomento | riporta in $[0,2\pi)$ con $\pm2k\pi$ | con $\bar z$, $\lvert z\rvert$, Re, Im | $z=x+iy$: uguagli parti reali e parti immaginarie |
| $i^n$ | resto di $n$ diviso $4$: $1,\ i,\ -1,\ -i$ | identità | $z\bar z=\lvert z\rvert^2$, $\ z+\bar z=2\thinspace\mathrm{Re}\thinspace z$ |
| frazioni | moltiplica per il coniugato: $\frac1z=\frac{\bar z}{\lvert z\rvert^2}$ | luoghi | $\lvert z-a\rvert=r$ circonferenza, $\lvert z-a\rvert=\lvert z-b\rvert$ retta |
| prodotti | moduli moltiplicati, argomenti sommati; $\bar z$ ha argomento $-\theta$ | grado $2k$ | $w=z^k$, poi risolvi in $w$ |

| Carattere di una serie | | Numero di soluzioni | |
| :--- | :--- | :--- | :--- |
| prima di tutto | $a_n\not\to0$ ⇒ diverge | prima di tutto | $g(x)=\text{sinistra}-\text{destra}=0$ |
| termini positivi | confronto con $\frac1{n^p}$ (converge se $p>1$) o con $q^n$ (converge se $\lvert q\rvert<1$) | estremi | dominio, valori o limiti agli estremi |
| fattoriali, esponenziali | rapporto; con potenze alla $n$ radice: $L<1$ converge, $L>1$ diverge, $L=1$ non decide | monotonia | segno di $g'$ |
| segni alterni | prima $\sum\lvert a_n\rvert$, poi Leibniz ($b_n$ decrescente, $b_n\to0$) | valori chiave | $g$ nei massimi e minimi locali |
| seni e coseni non alterni | $\lvert a_n\rvert\le\dots$ e confronto | conteggio | un tratto monotono con cambio di segno = una soluzione |
| semplice / assoluta | semplice: converge $\sum a_n$; assoluta: converge $\sum\lvert a_n\rvert$ (⇒ semplice) | polinomi | grado dispari ⇒ almeno una soluzione |
| esempio | $\frac{(-1)^n}{n}$: semplice ma non assoluta | biquadratiche | $t=x^2$ |

# Serie numeriche e integrali impropri

**[Formulario di serie e integrali impropri](Formulario_Serie_e_Integrali_impropri.md)** · [Somme parziali](#1-somme-parziali) · [Geometriche](#2-serie-geometriche) · [Telescopiche](#3-serie-telescopiche) · [Decimali periodici](#4-decimali-periodici) · [Condizione necessaria](#5-condizione-necessaria) · [Rapporto](#6-criterio-del-rapporto) · [Radice n-esima](#6b-criterio-della-radice-n-esima) · [Criterio integrale](#7-criterio-integrale) · [Confronto asintotico](#8-confronto-asintotico) · [Confronto](#8b-confronto) · [Armonica generalizzata](#9-serie-armonica-generalizzata) · [Convergenza assoluta, semplice e Leibniz](#10-convergenza-assoluta-semplice-e-criterio-di-leibniz)

**Esercizi collegati** · [8. Criterio integrale](#esercizio-8) · [9. Confronto con la serie precedente](#esercizio-9)

**Integrali impropri, in parallelo** · [Definizione e calcolo](#integrali-impropri--definizione-e-calcolo) · [Tendere a zero](#integrali-impropri--tendere-a-zero) · [Confronto asintotico](#integrali-impropri--confronto-asintotico) · [Confronto](#integrali-impropri--confronto) · [Funzione nota](#integrali-impropri--la-funzione-nota) · [Convergenza assoluta](#integrali-impropri--convergenza-assoluta)

## 1. Somme parziali

Il termine $a_n$ è un singolo addendo. Il simbolo $\sum$ indica che gli addendi vanno **sommati**.

$$
S_k=\sum_{n=m}^{k}a_n=a_m+a_{m+1}+\cdots+a_k
$$

| Simbolo | Significato | Esempio |
| --- | --- | --- |
| $m$ | Indice di partenza | $m=2$ |
| $n$ | Indice che scorre | $n=2,3,4$ |
| $k$ | Ultimo indice incluso | $k=4$ |
| $S_k$ | Somma parziale fino a $k$ | $S_4=a_2+a_3+a_4$ |

Se si parte da $2$ e ci si ferma a $4$, si sommano **tre termini**. Il primo indice è $2$, il primo termine è $a_2$.

La serie **converge** se le somme parziali tendono a un numero finito. Quel numero è la somma della serie.

$$
\boxed{S=\sum_{n=m}^{+\infty}a_n=\lim_{k\to+\infty}S_k}
$$

### Integrali impropri · Definizione e calcolo

[Lezione del 15 dicembre, slide 43–53](../Lezioni/Lezione_20261215.pdf)

L’idea è la stessa delle somme parziali. Mi fermo prima del punto problematico, dove l’integrale è normale, e poi faccio il limite.

| | Mi fermo prima | Faccio il limite |
| --- | --- | --- |
| Serie | $S_k=\sum_{n=m}^{k}a_n$ | $k\to+\infty$ |
| Integrale con estremo $+\infty$ | $\int_a^{M}f(x)\thinspace dx$ | $M\to+\infty$ |
| Integrale con $f$ illimitata in $a$ | $\int_{a+\varepsilon}^{b}f(x)\thinspace dx$ | $\varepsilon\to0^+$ |

Limite finito → converge a quel valore. Limite $\pm\infty$ → diverge.

**Dove sostituisco gli estremi?**

| Sostituisco in | Che cosa capisco |
| --- | --- |
| $f$, l’integranda | Se l’integrale è improprio in quell’estremo |
| $F$, la primitiva | Se converge e quanto vale |

Con più di un punto problematico spezzo l’integrale. Converge solo se convergono tutti i pezzi.

### Esercizi 10, 11 e 12

| Integrale | Primitiva | Limite | Risultato |
| --- | --- | --- | --- |
| $\displaystyle\int_0^1\ln x\thinspace dx$ ([XII tutoraggio](../Integrali_impropri.PDF), es. 1.1) | $F(x)=x\ln x-x$ | $F(1)-F(\varepsilon)=-1-(\varepsilon\ln\varepsilon-\varepsilon)$ | $-1$, converge |
| $\displaystyle\int_0^{+\infty}xe^{-x}\thinspace dx$ (appello del 19/06/26, test 6) | $F(x)=-e^{-x}(x+1)$ | $F(M)-F(0)=-\frac{M+1}{e^M}+1$ | $1$, converge |
| $\displaystyle\int_e^{+\infty}\frac{dx}{x(\log x)^2}$ (appello del 14/07/26, test 8) | $t=\log x$, $F(t)=-\frac1t$ | $F(M)-F(1)=-\frac1M+1$ | $1$, converge |

- Nel primo, $\varepsilon\ln\varepsilon$ è una forma $0\cdot(-\infty)$. La riscrivo come $\frac{\ln\varepsilon}{1/\varepsilon}\to0$.
- Nel terzo, cambio anche gli estremi: $x=e$ diventa $t=1$, quindi non serve tornare a $x$.

## 2. Serie geometriche

Una serie è **geometrica** se ogni termine si ottiene moltiplicando il precedente per la stessa costante $q$, detta **ragione**.

$$
a_{n+1}=q\,a_n
$$

Posso riconoscere una serie geometrica dalla forma $a_n=Cq^n$ con $C$ e $q$ costanti. Per esempio, $3^{-n}=(1/3)^n$.

| Che cosa cerco? | Come lo trovo? |
| --- | --- |
| Primo termine | Sostituisco in $a_n$ l’indice di partenza $m$ e ottengo $a_m$. |
| Ragione | Calcolo $q=\frac{a_{n+1}}{a_n}$ quando $a_n\ne 0$. Verifico che il rapporto sia indipendente da $n$. |
| Convergenza | Se $a_m\ne 0$, la serie geometrica converge se e solo se $\lvert q\rvert<1$. |
| Somma | Se converge, uso il primo termine e la ragione **con il suo segno**. |

$$
\boxed{\sum_{n=m}^{+\infty}a_n=\frac{a_m}{1-q}}
\qquad \text{per } \lvert q\rvert<1
$$

**Collegamento con le successioni.** Per termini positivi, il rapporto $a_{n+1}/a_n$ permette di capire se i termini crescono o decrescono. Per riconoscere una serie geometrica, controllo che il rapporto sia **costante**. Confrontare solo i primi due termini suggerisce il valore di $q$.

Nel primo esercizio il rapporto si semplifica per ogni $n\ge 1$.

$$
\frac{a_{n+1}}{a_n}
=\frac{2^{n+1}}{3^{n+2}}\cdot\frac{3^{n+1}}{2^n}
=\frac{2}{3}
$$

### Esercizi 1, 2 e 3

| Serie | Primo termine | Ragione $q$ | Somma $S$ |
| --- | --- | --- | --- |
| $\displaystyle\sum_{n=1}^{+\infty}\frac{2^n}{3^{n+1}}$ | $a_1=\frac{2}{9}$ | $\frac{2}{3}$ | $\frac{2}{3}$ |
| $\displaystyle\sum_{n=3}^{+\infty}3^{-n}$ | $a_3=\frac{1}{27}$ | $\frac{1}{3}$ | $\frac{1}{18}$ |
| $\displaystyle\sum_{n=1}^{+\infty}(-1)^{n+1}2^{-2n-1}$ | $a_1=\frac{1}{8}$ | $-\frac{1}{4}$ | $\frac{1}{10}$ |

- Nel primo esercizio $S=q$ per coincidenza.
- Nel secondo, partire da $n=3$ cambia il primo termine e la somma. La ragione resta la stessa.
- Nel terzo, $\lvert q\rvert=\frac14$ serve per verificare la convergenza. Nella somma il denominatore è $1-q=1-(-\frac14)=\frac54$.

## 3. Serie telescopiche

Nella forma vista a lezione, il termine è una differenza $a_n=b_n-b_{n+1}$. Sommando le parentesi, ogni termine interno compare due volte con segni opposti.

$$
S_k=\sum_{n=m}^{k}(b_n-b_{n+1})
=(b_m-b_{m+1})+\cdots+(b_k-b_{k+1})
$$

$$
\boxed{S_k=b_m-b_{k+1}}
$$

Rimangono il primo addendo della prima parentesi e l’ultimo della parentesi finale, **ciascuno con il proprio segno**. Per ottenere la somma della serie si calcola il limite di $S_k$.

Nella tabella del [formulario](Formulario_Serie_e_Integrali_impropri.md) la lettera $a$ indica l’addendo originale a sinistra dell’uguale e i termini della scomposizione a destra. Se i termini della scomposizione hanno **due indici di scarto**, vale

$$
\sum_{n=m}^{k}(a_n-a_{n+2})=a_m+a_{m+1}-a_{k+1}-a_{k+2}
$$

### Esercizio 4 · Logaritmi

$$
\sum_{n=2}^{+\infty}
\frac{\log(1+\frac1n)}{\log(n+1)\log n}
$$

**Riscrivo il numeratore.** Il logaritmo di un quoziente è una differenza.

$$
\log\left(1+\frac1n\right)
=\log\left(\frac{n+1}{n}\right)
=\log(n+1)-\log n
$$

**Separo le frazioni.**

$$
a_n=\frac{\log(n+1)-\log n}{\log(n+1)\log n}
=\frac1{\log n}-\frac1{\log(n+1)}
$$

**Scrivo i primi tre termini.** Tra le parentesi va il segno $+$.

$$
S_4=
\underbrace{\left(\frac1{\log 2}-\frac1{\log 3}\right)}_{n=2}
+\underbrace{\left(\frac1{\log 3}-\frac1{\log 4}\right)}_{n=3}
+\underbrace{\left(\frac1{\log 4}-\frac1{\log 5}\right)}_{n=4}
$$

$$
S_4=\frac1{\log 2}
+\underbrace{\left(-\frac1{\log 3}+\frac1{\log 3}\right)}_{0}
+\underbrace{\left(-\frac1{\log 4}+\frac1{\log 4}\right)}_{0}
-\frac1{\log 5}
$$

**Perché compare il 5?** L’ultima parentesi ha indice $4$ e la seconda frazione contiene $\log(n+1)$. Con $n=4$ si ottiene $\log(4+1)=\log 5$. Fermandosi a $k$, si ottiene $\log(k+1)$.

$$
S_k=\frac1{\log 2}-\frac1{\log(k+1)}
$$

**Calcolo il limite.** La prima frazione è costante. La seconda tende a zero perché $\log(k+1)\to+\infty$.

$$
S=\lim_{k\to+\infty}S_k=\boxed{\frac1{\log 2}}
$$

Qui $\log$ indica il logaritmo naturale. Vale $\log e=1$, mentre $\log_2 2=1$ usa la base $2$.

### Esercizio 5 · Quando compaiono $n$ e $n+2$

$$
\frac{1}{n^2+2n}=\frac{1}{n(n+2)}
=\frac12\left(\frac1n-\frac1{n+2}\right)
$$

Qui la frazione negativa della prima parentesi si cancella con la positiva della **terza**. Per esempio, nella somma fino a $k=3$ si cancellano solo le due frazioni con denominatore $3$ dentro le parentesi.

$$
S_3=\frac12\left[
\left(1-\frac13\right)
+\left(\frac12-\frac14\right)
+\left(\frac13-\frac15\right)
\right]
$$

Con uno scarto di due indici restano **due termini iniziali e due finali**. Se mi fermo a $k$, gli ultimi due denominatori sono $k+1$ e $k+2$.

$$
S_k=\frac12\left(1+\frac12-\frac1{k+1}-\frac1{k+2}\right)
$$

Entrambe le frazioni finali tendono a zero. Vanno conservate finché si scrive la somma parziale.

$$
\sum_{n=1}^{+\infty}\frac{1}{n^2+2n}
=\lim_{k\to+\infty}S_k=\boxed{\frac34}
$$

## 4. Decimali periodici

### Esercizio 6 · Dal numero periodico alla frazione

Nel numero $0{,}1\overline{23}$ la cifra $1$ compare una volta sola. Il blocco $23$ si ripete ogni due posizioni.

$$
0{,}1\overline{23}=\frac1{10}
+\frac{23}{10^3}+\frac{23}{10^5}+\frac{23}{10^7}+\cdots
$$

| Parte | Valore del blocco | Numero di cifre |
| --- | --- | --- |
| Antiperiodo, prima della ripetizione | $a=1$ | $r=1$ |
| Periodo, blocco che si ripete | $p=23$ | $s=2$ |

La parte che precede la ripetizione resta **fuori dalla sommatoria**. Gli esponenti $3,5,7,\ldots$ crescono di due a ogni termine.

$$
x=\frac1{10}+\sum_{n=1}^{+\infty}\frac{23}{10^{2n+1}}
$$

Il primo termine della parte periodica è $a_1=23/10^3$. Per calcolare la ragione sostituisco $n$ con $n+1$ in tutto l’esponente. Ottengo $2(n+1)+1=2n+3$, quindi $q=1/10^2$.

$$
x=\frac1{10}+\frac{23/1000}{1-1/100}
=\frac1{10}+\frac{23}{990}
=\boxed{\frac{61}{495}}
$$

**Formula generale per un decimale con parte intera zero.** Il primo blocco periodico termina alla cifra $r+s$. Ogni ripetizione sposta il blocco di altre $s$ posizioni.

$$
a_n=\frac{p}{10^{r+ns}},\qquad
a_1=\frac{p}{10^{r+s}},\qquad q=\frac1{10^s}
$$

$$
S_{\mathrm{per}}=\frac{a_1}{1-q}
=\frac{p}{10^r(10^s-1)}
$$

Aggiungo l’antiperiodo. Al numeratore il fattore $a$ moltiplica tutta la parentesi, quindi $a(10^s-1)=a\,10^s-a$.

$$
\boxed{x=\frac{a}{10^r}+S_{\mathrm{per}}
=\frac{a(10^s-1)+p}{10^r(10^s-1)}}
$$

La frazione ha numeratore e denominatore interi, con denominatore positivo. Questo spiega perché un decimale periodico è razionale.

## 5. Condizione necessaria

Per studiare il **carattere** della serie esamino il comportamento delle somme parziali $S_k$. Un primo controllo riguarda il singolo termine $a_n$.

$$
\sum_{n=m}^{+\infty}a_n\ \text{converge}
\quad\Longrightarrow\quad
\lim_{n\to+\infty}a_n=0
$$

| Comportamento di $a_n$ | Che cosa posso concludere? |
| --- | --- |
| Tende a un valore diverso da zero, tende a infinito oppure oscilla senza limite | La serie non converge. |
| Tende a zero | La condizione necessaria è soddisfatta. Per stabilire la convergenza occorre un’altra verifica. |

### Integrali impropri · Tendere a zero

Per gli integrali la condizione necessaria **non vale**.

| | Serie | Integrale a $+\infty$ |
| --- | --- | --- |
| Tende a zero | Nessuna conclusione | Nessuna conclusione |
| Non tende a zero | Non converge | Nessuna conclusione |

$f\to0$ **non basta** per la convergenza: $\frac1x\to0$, ma $\int_1^{+\infty}\frac1x\thinspace dx=+\infty$.

### Esercizio 7 · Termine generale periodico

[Appello del 15 luglio 2024, esercizio 1, seconda serie](../Prove/SOLUZIONI%2015-07-2024.pdf)

$$
a_n=(-1)^n\cos\left(\frac{n\pi}{4}\right)
$$

Il solo fattore $(-1)^n$ non basta per decidere. Guardo il prodotto. Quando l’indice aumenta di $8$, il coseno compie un giro completo e il fattore $(-1)^n$ mantiene il segno.

$$
\frac{(n+8)\pi}{4}=\frac{n\pi}{4}+2\pi,
\qquad (-1)^{n+8}=(-1)^n
$$

Quindi $a_{n+8}=a_n$. Una successione periodica che assume almeno un valore diverso da zero lo ripete infinite volte. Qui accade, per esempio, agli indici $8,16,24,\ldots$. Il termine generale non tende a zero e la serie non converge.

## 6. Criterio del rapporto

**La ragione è costante?** In una serie geometrica il rapporto fra termini consecutivi, quando è definito, vale sempre lo stesso numero $q$. Se il rapporto varia con $n$, posso comunque studiarne il limite in valore assoluto.

Se $a_n\ne 0$ da un certo indice in poi, considero il limite

$$
L=\lim_{n\to+\infty}\left|\frac{a_{n+1}}{a_n}\right|.
$$

| Valore di $L$ se il limite esiste | Conclusione |
| --- | --- |
| $L<1$ | La serie converge assolutamente. |
| $L>1$, compreso $L=+\infty$ | La serie non converge. |
| $L=1$ | Il criterio è inconcludente. |

**Perché con $L>1$ scrivo «non converge»?** Il rapporto in valore assoluto dà $\lvert a_n\rvert\to+\infty$, quindi il termine generale non tende a zero. Manca la [condizione necessaria](#5-condizione-necessaria).

Per distinguere i casi guardo le somme parziali $S_k=\sum_{n=m}^{k}a_n$.

| Comportamento di $S_k$ | Carattere della serie |
| --- | --- |
| $S_k\to+\infty$ oppure $S_k\to-\infty$ | Divergente a $+\infty$ oppure a $-\infty$ |
| $S_k$ oscilla senza avere limite | Indeterminata (oscillante) |

Il criterio del rapporto da solo non distingue questi casi. Se $L>1$ e i termini sono tutti positivi da un certo indice in poi, posso concludere che $S_k\to+\infty$. Se sono tutti negativi da un certo indice in poi, $S_k\to-\infty$.

**Attenzione al caso limite.** Anche se ogni rapporto è minore di $1$ in valore assoluto, il limite può essere $1$. Per concludere che la serie converge con questo criterio deve valere $L<1$.

Se $L<1$, la serie converge anche con i segni originali. Vedi [convergenza assoluta e semplice](#10-convergenza-assoluta-semplice-e-criterio-di-leibniz).

**Serie con parametro.** Tengo $x$ fisso mentre $n\to+\infty$ e calcolo

$$
L(x)=\lim_{n\to+\infty}\left|\frac{a_{n+1}(x)}{a_n(x)}\right|.
$$

Cerco i valori di $x$ per cui $L(x)<1$ (convergenza assoluta) e quelli per cui $L(x)>1$ (non convergenza). Studio separatamente i valori per cui $L(x)=1$ e quelli esclusi dal calcolo del rapporto.

**Tabella dei limiti già calcolati** · [39 casi del criterio del rapporto](Criterio_del_rapporto_39_casi.pdf)

Il rapporto e la radice valgono solo per le serie. Per gli integrali impropri non ci sono.

## 6B. Criterio della radice n-esima

Lezione del 10/12, slide 28. Se $a_n>0$ da un certo indice in poi, considero il limite

$$
L=\lim_{n\to+\infty}\sqrt[n]{a_n}=\lim_{n\to+\infty}a_n^{1/n}.
$$

| Valore di $L$ | Conclusione |
| --- | --- |
| $L<1$ | La serie converge. |
| $L>1$ | La serie diverge. |
| $L=1$ | Il criterio è inconcludente. |

**Radice o rapporto?**

| Nel termine $a_n$ vedo | Criterio |
| --- | --- |
| Tutto il termine elevato alla $n$: $b_n^{\thinspace n}$ | **Radice**, perché $\sqrt[n]{b_n^{\thinspace n}}=b_n$ |
| $n$ all'esponente: $e^n$, $n^{\sqrt n}$, $n^{n/2}$ | **Radice**, perché la radice divide l'esponente per $n$: $\sqrt[n]{e^n}=e$ |
| Fattoriali: $n!$, $(3n)!$ | **Rapporto**, perché $\frac{(n+1)!}{n!}=n+1$, mentre $\sqrt[n]{n!}$ non si calcola |

**Regole da usare nei conti**

| Regola | Perché |
| --- | --- |
| La radice si fa sul termine: $L=\lim\sqrt[n]{a_n}$, non $\sum\sqrt[n]{a_n}$ | Il criterio è un limite calcolato a parte, non cambia la serie. |
| Con $L$ confronto con $1$, non con $0$ | $a_n\to0$ è solo la condizione necessaria. |
| $n$ sia nella base sia all'esponente: $f^{\thinspace g}=e^{\thinspace g\log f}$, poi $\lim f^{\thinspace g}=e^{\lim g\log f}$ | L'esponente scende e moltiplica il log della base. Alla fine si rimette la $e$. |
| $\frac{e^A}{e^B}=e^{A-B}$ e $\log\frac{N}{D}=\log N-\log D$ | Gli esponenti e i log di un quoziente si sottraggono, non si dividono. |
| L'equivalenza "$\sim$" si usa sulla base, non dentro una potenza $n$ | $1+\frac1n\sim1$, ma $\left(1+\frac1n\right)^n\to e\ne1$. |
| $\left(\frac{n}{n+1}\right)^{n/2}$ non tende a $1$ | È una forma $1^\infty$: $\left(1+\frac1n\right)^{-n/2}\to e^{-1/2}$. |
| $\frac{e^{f}}{e^{g}}\to1$ se $f-g\to0$ | Conta la differenza degli esponenti, per esempio $\sqrt{n+1}-\sqrt n=\frac{1}{\sqrt{n+1}+\sqrt n}\to0$. |
| $\log(1+u)\sim u$ solo per $u\to0$ | $\log(e^n+1)=n+\log(1+e^{-n})\sim n$. |
| $(3n)!\ne3!\cdot n!$ | $\frac{(3n+3)!}{(3n)!}=(3n+3)(3n+2)(3n+1)$. |

### Esercizi della lezione del 10/12 · slide 32

| Serie | Criterio | Passaggio chiave | Risultato |
| --- | --- | --- | --- |
| $\displaystyle\sum_{n=1}^{\infty}\left(\frac{2n+\sqrt n}{3n+1}\right)^n$ | Radice | $\sqrt[n]{a_n}=\frac{2n+\sqrt n}{3n+1}\to\frac23$ | $L=\frac23<1$, converge |
| $\displaystyle\sum_{n=0}^{\infty}\frac{n^{\sqrt{n+1}}}{e^n+1}$ | Radice | $\frac{e^{\frac{\sqrt{n+1}}{n}\log n}}{e^{\frac1n\log(e^n+1)}}\to\frac{e^0}{e^1}$ | $L=\frac1e<1$, converge |
| $\displaystyle\sum_{n=1}^{\infty}\frac{e^{\sqrt n}\sqrt[6]{(3n)!}}{n^{n/2}}$ | Rapporto (c'è un fattoriale) | $e^{\sqrt{n+1}-\sqrt n}\cdot\left(\frac{n}{n+1}\right)^{n/2}\cdot\frac{\left((3n+3)(3n+2)(3n+1)\right)^{1/6}}{(n+1)^{1/2}}\to1\cdot e^{-1/2}\cdot\sqrt3$ | $L=\sqrt{3/e}>1$, diverge |

## 7. Criterio integrale

[Lezione del 15 dicembre, slide 64](../Lezioni/Lezione_20261215.pdf)

Scelgo una funzione $f$ tale che $f(n)=a_n$. Da un certo indice $m$ in poi verifico le tre ipotesi delle slide.

| Ipotesi | Controllo |
| --- | --- |
| Non negativa | $f(x)\ge 0$ per $x\ge m$ |
| Decrescente | Se $f$ è derivabile, basta verificare che $f'(x)\le 0$ sull’intervallo. |
| Infinitesima | $\displaystyle\lim_{x\to+\infty}f(x)=0$ |

Sotto queste ipotesi la serie e l’integrale improprio hanno lo stesso carattere.

$$
\sum_{n=m}^{+\infty}f(n)\ \text{converge}
\quad\Longleftrightarrow\quad
\int_m^{+\infty}f(x)\,dx\ \text{converge}
$$

Se l’integrale diverge, anche la serie diverge. Quando convergono, la somma della serie e il valore dell’integrale possono essere diversi.

### Esercizio 8

[Appello del 15 luglio 2024, esercizio 1, prima serie](../Prove/SOLUZIONI%2015-07-2024.pdf)

Determinare se la serie converge e giustificare la risposta.

$$
\sum_{n=2}^{+\infty}\frac{1}{n\log n}
$$

**Condizione necessaria.** Poiché $n\log n\to+\infty$, il termine $a_n=1/(n\log n)$ tende a zero. La domanda sulla convergenza resta aperta.

**Rapporto tra termini consecutivi.** Per $n\ge 2$ i termini sono positivi. Il rapporto varia con $n$, quindi la serie non è geometrica.

$$
\frac{a_{n+1}}{a_n}
=\frac{n\log n}{(n+1)\log(n+1)}
=\frac{n}{n+1}\cdot\frac{\log n}{\log(n+1)}
$$

I due fattori tendono a $1$ perché $n+1\sim n$ e $\log(n+1)\sim\log n$. Il fatto che $n$ cresca più velocemente di $\log n$ da solo non permette di eliminare un fattore da un prodotto.

$$
L=\lim_{n\to+\infty}\frac{n\log n}{(n+1)\log(n+1)}=1
$$

Il criterio del rapporto è **inconcludente**.

**Criterio integrale.** Per $x\ge 2$ considero $f(x)=1/(x\log x)$. È positiva perché $x$ e $\log x$ sono positivi e tende a zero perché $x\log x\to+\infty$. Per verificare la monotonia derivo il denominatore e poi il reciproco.

$$
(x\log x)'=\log x+1,\qquad
f'(x)=-\frac{\log x+1}{(x\log x)^2}<0
$$

Le tre ipotesi sono soddisfatte. Nell’integrale riconosco la derivata di $\log x$ al numeratore.

$$
\frac{1}{x\log x}=\frac{1/x}{\log x},
\qquad F(x)=\log(\log x)
$$

$$
\int_2^{+\infty}\frac{dx}{x\log x}
=\lim_{b\to+\infty}\bigl[\log(\log b)-\log(\log 2)\bigr]
=+\infty
$$

Il valore $F(2)=\log(\log 2)$ è una costante finita, circa $-0{,}3665$. È $F(b)$ a tendere a $+\infty$ quando $b\to+\infty$.

**Conclusione.** Per il criterio integrale la serie diverge a $+\infty$.

$$
\boxed{\sum_{n=2}^{+\infty}\frac{1}{n\log n}=+\infty}
$$

## 8. Confronto asintotico

[Lezione del 10 dicembre, slide 23–25](../Lezioni/Lezione_20261210.pdf)

**Quando posso tenere solo i termini dominanti?** Per una serie a termini positivi, cerco un’espressione più semplice e verifico che il rapporto tra il termine originale e quello semplificato tenda a un numero positivo e finito.

- $a_n$ è il termine della serie data.
- $b_n$ è il termine della serie che scelgo per il confronto.

Se $a_n,b_n>0$ da un certo indice in poi e

$$
\boxed{\lim_{n\to+\infty}\frac{a_n}{b_n}=L,\qquad 0<L<+\infty}
$$

allora $\sum a_n$ e $\sum b_n$ hanno **lo stesso carattere**. Se una converge, converge anche l’altra. Se una diverge a $+\infty$, diverge anche l’altra. In caso di convergenza le somme possono essere diverse.

Quando $L=1$, i termini sono **asintoticamente equivalenti** e scrivo $a_n\sim b_n$.

| Criterio | Che cosa confronto? | Se il limite vale $1$ |
| --- | --- | --- |
| Criterio del rapporto | $\lvert a_{n+1}/a_n\rvert$ tra termini consecutivi della stessa serie | Nessuna conclusione |
| Confronto asintotico | $a_n/b_n$ tra termini di due serie allo stesso indice | Le due serie hanno lo stesso carattere |

### Esercizio 9

[Appello del 5 settembre 2024, esercizio 1, prima serie](../Prove/SOLUZIONI%2005-09-2024.pdf)

$$
\sum_{n=2}^{+\infty}\frac{n^3+\arctan(n)}{n^4\log n}
$$

**Scelta della serie di confronto.** Al numeratore domina $n^3$ perché $\arctan(n)\to\pi/2$. Semplificando le potenze di $n$ riconosco la serie dell’[esercizio 8](#esercizio-8).

$$
a_n=\frac{n^3+\arctan(n)}{n^4\log n},
\qquad
b_n=\frac{n^3}{n^4\log n}=\frac{1}{n\log n}
$$

**Verifica.** Entrambi i termini sono positivi per $n\ge 2$ e

$$
\frac{a_n}{b_n}
=\frac{n^3+\arctan(n)}{n^3}
=1+\frac{\arctan(n)}{n^3}
\longrightarrow 1.
$$

**Come si combinano i due criteri?** Il confronto asintotico permette di passare da $\sum a_n$ a $\sum b_n$. Il criterio integrale ha già stabilito nell’esercizio 8 che $\sum b_n$ diverge a $+\infty$. Quindi anche la serie originale diverge a $+\infty$.

### Integrali impropri · Confronto asintotico

[Lezione del 15 dicembre, slide 58–59](../Lezioni/Lezione_20261215.pdf)

Se $f,g>0$ e $f\sim g$ **nel punto problematico**, i due integrali hanno lo stesso carattere. I passi sono sempre tre.

| Passo | Domanda |
| --- | --- |
| 1 | Dove è il problema? |
| 2 | A cosa somiglia $f$ lì? Leggo $\alpha$ al denominatore. |
| 3 | Che regola vale in quel punto? Vedi [la funzione nota](#integrali-impropri--la-funzione-nota). |

### Esercizi 13, 14 e 15

| Integrale | Problema | A cosa somiglia | Risultato |
| --- | --- | --- | --- |
| $\displaystyle\int_0^1\frac{1-\cos x}{x^{5/2}}\thinspace dx$ (appello del 10/01/22, es. 4, primo pezzo) | $x\to0^+$ | $\frac{x^2}{2x^{5/2}}=\frac{1}{2x^{1/2}}$ | $\alpha=\frac12<1$, converge |
| $\displaystyle\int_1^2\frac{1}{\sqrt[4]{x^4-1}}\thinspace dx$ (appello del 05/09/24, es. 4) | $x\to1^+$ | $\frac{1}{\sqrt[4]{4}\thinspace(x-1)^{1/4}}$ | $\alpha=\frac14<1$, converge |
| $\displaystyle\int_{-\infty}^{-2}\frac{x^2+5x+8}{x^6-1}\thinspace dx$ ([XII tutoraggio](../Integrali_impropri.PDF), es. 4.12) | $x\to-\infty$ | $\frac{x^2}{x^6}=\frac{1}{x^4}$ | $\alpha=4>1$, converge |

- **Positività.** Nel terzo, $x^2+5x+8>0$ sempre perché $\Delta=25-32<0$, e $x^6-1>0$ per $x\le-2$.
- **Scomposizione.** Nel secondo, $x^4-1=(x-1)(x+1)(x^2+1)\sim4(x-1)$ per $x\to1$.
- **Non elevare sopra e sotto.** $\frac{x^2}{x^{5/2}}=x^{2-\frac52}=\frac{1}{x^{1/2}}$, non $\frac{x^4}{x^5}$.

## 8B. Confronto

Quando il termine oscilla ($\sin$, $\cos$) l’asintotico non si può fare. Uso una **disuguaglianza**, da un certo indice in poi.

| Se $0\le a_n\le b_n$ | Conclusione |
| --- | --- |
| $\sum b_n$ converge | $\sum a_n$ converge |
| $\sum a_n$ diverge | $\sum b_n$ diverge |
| Negli altri casi | Nessuna conclusione |

### Integrali impropri · Confronto

[Lezione del 15 dicembre, slide 55–56](../Lezioni/Lezione_20261215.pdf)

Vale la stessa tabella con $0\le f\le g$ vicino al punto problematico.

### Esercizio 16

[Appello del 10 gennaio 2022, esercizio 4](../Prove/Primo%20appello%2010_01_2022%20CORREZIONE.pdf)

$$
\int_0^{+\infty}\frac{1-\cos x}{x^{5/2}}\thinspace dx
$$

È improprio in $0$ e a $+\infty$, quindi lo spezzo in $\int_0^1+\int_1^{+\infty}$.

| Pezzo | Criterio | Risultato |
| --- | --- | --- |
| $\int_0^1$ | Confronto asintotico, [esercizio 13](#esercizi-13-14-e-15) | Converge |
| $\int_1^{+\infty}$ | Confronto: $0\le1-\cos x\le2$, quindi $0\le f(x)\le\frac{2}{x^{5/2}}$ | $\alpha=\frac52>1$, converge |

Convergono entrambi i pezzi, quindi l’integrale **converge**.

A $+\infty$ non posso sostituire $1-\cos x$ con $1$, perché continua a oscillare tra $0$ e $2$. Vicino a $0$ il confronto con $\frac{2}{x^{5/2}}$ non serve, perché lì $\int_0^1\frac{2}{x^{5/2}}\thinspace dx$ diverge.

## 9. Serie armonica generalizzata

La riconosco quando il termine è $a_n=1/n^p$ con $p$ costante. Per decidere se la serie converge, confronto **l’esponente $p$ con $1$**.

$$
\sum_{n=1}^{+\infty}\frac{1}{n^p}
$$

| Esponente | Conclusione |
| --- | --- |
| $p>1$ | La serie converge. |
| $p=1$ | È la **serie armonica**. Diverge a $+\infty$. |
| $p<1$ | La serie diverge a $+\infty$. |

**Perché il limite del termine non basta?** Sia $1/n$ sia $1/n^2$ tendono a zero. Cambia il comportamento delle somme parziali.

$$
\sum_{n=1}^{+\infty}\frac{1}{n}=+\infty
\qquad\qquad
\sum_{n=1}^{+\infty}\frac{1}{n^2}<+\infty
$$

**Perché la soglia è $1$?** Per $p>0$, la funzione $f(x)=1/x^p$ è positiva, decrescente e tende a zero. Posso usare il [criterio integrale](#7-criterio-integrale).

$$
\int_1^b \frac{dx}{x^p}=
\begin{cases}
\displaystyle\frac{b^{1-p}-1}{1-p} & p\ne 1,\\
\log b & p=1.
\end{cases}
$$

Per $b\to+\infty$, se $p>1$ l’esponente $1-p$ è negativo, quindi $b^{1-p}\to0$ e l’integrale ha limite finito. Se $0<p<1$, la potenza cresce all’infinito. Per $p=1$ cresce all’infinito il logaritmo.

Per $p\le 0$ basta la [condizione necessaria](#5-condizione-necessaria). Il termine $1/n^p$ non tende a zero e la serie a termini positivi diverge.

Se il termine positivo è più complicato ma $a_n\sim 1/n^p$, il [confronto asintotico](#8-confronto-asintotico) dà lo stesso risultato.

### Integrali impropri · La funzione nota

[Lezione del 15 dicembre, slide 46–54](../Lezioni/Lezione_20261215.pdf)

A $\pm\infty$ la regola è quella dell’armonica generalizzata. In un **numero** $x_0$, anche $0$, è **al contrario**.

| Problema | Funzione | Converge | Diverge |
| --- | --- | --- | --- |
| A $\pm\infty$ | $\frac{1}{\lvert x\rvert^\alpha}$ | $\alpha>1$ | $\alpha\le1$ |
| In un numero $x_0$ | $\frac{1}{(x-x_0)^\alpha}$ | $\alpha<1$ | $\alpha\ge1$ |

Con $\alpha=1$ diverge sempre. Per ricordarlo penso al grafico: a $+\infty$ la funzione deve scendere in fretta, vicino a $x_0$ deve salire piano.

### Esercizio 17 · Perché in 0 è al contrario

$$
\int_\varepsilon^1\frac{dx}{x^\alpha}=
\begin{cases}
\displaystyle\frac{1-\varepsilon^{1-\alpha}}{1-\alpha} & \alpha\ne 1,\\
-\log\varepsilon & \alpha=1.
\end{cases}
$$

Si muove solo $\varepsilon$. La lettera $\alpha$ è un numero fisso e conta solo il segno di $1-\alpha$.

| Caso | $\varepsilon^{1-\alpha}$ per $\varepsilon\to0^+$ | Risultato |
| --- | --- | --- |
| $0<\alpha<1$ | Tende a $0$ | Converge a $\frac{1}{1-\alpha}$ |
| $\alpha=1$ | Compare $-\log\varepsilon\to+\infty$ | Diverge |
| $\alpha>1$ | Tende a $+\infty$ | Diverge |

## 10. Convergenza assoluta, semplice e criterio di Leibniz

Per la **convergenza semplice** studio la serie originale $\sum a_n$, mantenendo i segni. Per la **convergenza assoluta** studio $\sum \lvert a_n\rvert$.

### Quando usare il valore assoluto

| Che cosa riconosco? | Come procedo? |
| --- | --- |
| La consegna chiede se la convergenza è assoluta o solo semplice. | Inizio da $\sum \lvert a_n\rvert$. |
| Il termine $a_n$ cambia segno, per esempio per un fattore $(-1)^n$, $\sin n$ o $\cos n$. | Posso provare il valore assoluto se semplifica lo studio. Per esempio, $\lvert(-1)^n\rvert=1$ e $\lvert\sin n\rvert,\lvert\cos n\rvert\le 1$. |
| I termini sono già non negativi. | Studio direttamente $\sum a_n$ perché $\lvert a_n\rvert=a_n$. |

**Quando posso fermarmi?** Se la serie dei valori assoluti converge, anche la serie originale converge. Se la serie dei valori assoluti diverge, devo ancora stabilire che cosa succede con i segni originali.

| Serie dei valori assoluti $\sum \lvert a_n\rvert$ | Serie originale $\sum a_n$ | Conclusione |
| --- | --- | --- |
| Converge | Converge automaticamente | Convergenza assoluta |
| Diverge | Converge | Convergenza solo semplice |
| Diverge | Non converge | Nessuna convergenza |

### Integrali impropri · Convergenza assoluta

[Lezione del 15 dicembre, slide 60](../Lezioni/Lezione_20261215.pdf)

Se $f$ cambia segno studio $\lvert f\rvert$. Se $\int\lvert f\rvert$ converge, converge anche $\int f$. Se diverge non concludo niente. Per gli integrali il criterio di Leibniz non c’è.

### Esercizio 18

[XII tutoraggio, esercizio 4, punto 17](../Integrali_impropri.PDF)

$$
\int_0^{+\infty}\frac{\sin x}{1+x\sqrt x}\thinspace dx
$$

In $0$ non c’è nessun problema. A $+\infty$ la funzione cambia segno, quindi passo al valore assoluto e uso $\lvert\sin x\rvert\le1$.

$$
0\le\frac{\lvert\sin x\rvert}{1+x^{3/2}}\le\frac{1}{1+x^{3/2}}\sim\frac{1}{x^{3/2}}
$$

Poiché $\alpha=\frac32>1$, $\int\lvert f\rvert$ converge. Quindi **converge** anche l’integrale di partenza.

### Criterio di Leibniz

Per una serie a segni alterni scrivo

$$
a_n=(-1)^n b_n,\qquad b_n=\lvert a_n\rvert\ge 0.
$$

La stessa regola vale con il fattore $(-1)^{n+1}$.

**Quando studio la serie e quando studio la successione?**

| Obiettivo | Che cosa studio | Che cosa verifico |
| --- | --- | --- |
| Convergenza assoluta | La serie $\sum b_n$ | La somma è finita? |
| Applicare Leibniz alla serie originale | La successione $b_n$ | $b_n\to 0$ e $b_{n+1}\le b_n$ da un certo indice in poi? |

Se entrambe le condizioni di Leibniz sono soddisfatte, **la serie a segni alterni converge**. Le somme parziali di indice pari e quelle di indice dispari si avvicinano allo stesso valore. La distanza fra due somme parziali consecutive è $\lvert S_{n+1}-S_n\rvert=b_{n+1}$ e tende a zero.

Se $b_n\not\to 0$, la serie non converge per la [condizione necessaria](#5-condizione-necessaria). Se $b_n\to 0$ ma manca la monotonia, Leibniz non dà una risposta.

Il limite $b_n\to 0$ riguarda il singolo termine. La somma della serie è il limite delle [somme parziali](#1-somme-parziali) e può essere diversa da zero.

---

**Materiale del corso** · [15 dicembre, integrali impropri](../Lezioni/Lezione_20261215.pdf) · [XII tutoraggio, integrali impropri](../Integrali_impropri.PDF) · [9 dicembre, serie numeriche](../Lezioni/Lezione_20261209.pdf) · [10 dicembre, slide 23–25, 28, 31 e 34](../Lezioni/Lezione_20261210.pdf) · [Seconda prova parziale, quesito 8](../Esercitazioni_Analisi_Matematica_1/2PROVETTA_soluzioni.pdf)

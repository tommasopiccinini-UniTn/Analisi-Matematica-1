# Serie numeriche

**[Formulario delle serie](Formulario_Serie.md)** · [Somme parziali](#1-somme-parziali) · [Geometriche](#2-serie-geometriche) · [Telescopiche](#3-serie-telescopiche) · [Decimali periodici](#4-decimali-periodici) · [Condizione necessaria](#5-condizione-necessaria) · [Rapporto](#6-criterio-del-rapporto) · [Criterio integrale](#7-criterio-integrale) · [Esercizio 8](#esercizio-8-in-corso)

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

**Attenzione al caso limite.** Anche se ogni rapporto è minore di $1$ in valore assoluto, il limite può essere $1$. Per concludere che la serie converge con questo criterio deve valere $L<1$.

## 7. Criterio integrale

[Lezione del 15 dicembre, slide 64](../Lezioni/Lezione_20261215.pdf)

Pongo $a_n=f(n)$. Nella formulazione delle slide, per $x\ge m$ la funzione $f$ è non negativa, decrescente e tende a zero per $x\to+\infty$. Sotto queste ipotesi la serie e l’integrale improprio hanno lo stesso carattere.

$$
\sum_{n=m}^{+\infty}f(n)\ \text{converge}
\quad\Longleftrightarrow\quad
\int_m^{+\infty}f(x)\,dx\ \text{converge}
$$

Se l’integrale diverge, anche la serie diverge. Quando convergono, la somma della serie e il valore dell’integrale possono essere diversi.

## Esercizio 8 in corso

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

**Punto di ripresa.** Per il criterio integrale abbiamo individuato la funzione

$$
f(x)=\frac{1}{x\log x},\qquad x\ge 2.
$$

È positiva e continua su questo intervallo. Resta da verificare la monotonia. Come si dimostra che $f$ è decrescente?

---

**Materiale del corso** · [9 dicembre, serie numeriche](../Lezioni/Lezione_20261209.pdf) · [10 dicembre, slide 28 e 31](../Lezioni/Lezione_20261210.pdf) · [Seconda prova parziale, quesito 8](../Esercitazioni_Analisi_Matematica_1/2PROVETTA_soluzioni.pdf)

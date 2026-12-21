# Serie numeriche

[Somme parziali](#1-somme-parziali) · [Serie geometriche](#2-serie-geometriche) · [Serie telescopiche](#3-serie-telescopiche)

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

### Esercizi già svolti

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

### Esempio svolto con i logaritmi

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

---

**Materiale del corso** · [9 dicembre, definizione di serie ed esempi](../Lezioni/Lezione_20261209.pdf) · [10 dicembre, slide 31, primi tre esercizi](../Lezioni/Lezione_20261210.pdf) · [Seconda prova parziale, quesito 8](../Esercitazioni_Analisi_Matematica_1/2PROVETTA_soluzioni.pdf)

# Serie · Formulario

[Appunti ed esercizi](README.md) · $m$ è il primo indice, $n$ scorre, $k$ è l’ultimo indice incluso.

## Schema mentale per l’esame

**Controllo preliminare.** Se il termine generale non tende a $0$, la serie non converge. Se tende a $0$, scegli il criterio in base alla consegna e alla forma della serie.

| Consegna | Cosa riconoscere | Criterio | Formula |
| --- | --- | --- | --- |
| **Calcolare la somma** | Forma $Cq^n$ | [Geometrica](#serie-geometrica) | $\displaystyle\sum_{n=m}^{+\infty}a_n=\frac{a_m}{1-q}$ con $\lvert q\rvert<1$ |
| **Calcolare la somma** | Fratti semplici, differenze | [Telescopica](#serie-telescopica) | $\displaystyle\sum_{n=m}^{+\infty}a_n=\lim_{n\to+\infty}(\tilde{a}_m-\tilde{a}_{n+1})$ |
| **Studiare il carattere** | Polinomi, radici, termini dominanti | [Confronto asintotico](README.md#8-confronto-asintotico) | $\displaystyle\lim_{n\to+\infty}\frac{a_n}{b_n}$ |
| **Studiare il carattere** | Fattoriali, esponenziali, potenze $n^n$ | [Rapporto](#criterio-del-rapporto) | $\displaystyle\lim_{n\to+\infty}\left\lvert\frac{a_{n+1}}{a_n}\right\rvert$ |
| **Studiare il carattere** | Logaritmi al denominatore, primitive riconoscibili | [Integrale](#criterio-integrale) | $\displaystyle\int_m^{+\infty}f(x)\,dx$ |
| **Studiare la convergenza assoluta** | Segni alterni, fattore $(-1)^n$ | Valore assoluto e criteri precedenti | $\displaystyle\sum_{n=m}^{+\infty}\lvert a_n\rvert$ |

## Somme parziali e convergenza

$$
S_k=\sum_{n=m}^{k}a_n,\qquad
S=\lim_{k\to+\infty}S_k
$$

La serie converge se il limite di $S_k$ esiste ed è finito.

| Controllo sul termine generale | Conclusione |
| --- | --- |
| $a_n\not\to 0$ | La serie non converge. |
| $a_n\to 0$ | Condizione necessaria soddisfatta. La convergenza resta da verificare. |
| $a_{n+T}=a_n$ per un intero $T>0$ e almeno un termine è diverso da zero | Quel valore si ripete infinite volte, quindi $a_n\not\to 0$. |

## Serie geometrica

Una serie con $a_n=Cq^n$ e $C,q$ costanti è geometrica.

$$
a_{n+1}=q\,a_n,\qquad
q=\frac{a_{n+1}}{a_n}\quad (a_n\ne 0)
$$

La ragione $q$ è costante. Con $a_m\ne 0$ la serie converge se e solo se $\lvert q\rvert<1$.

$$
\boxed{\sum_{n=m}^{+\infty}a_n=\frac{a_m}{1-q}}
\qquad \lvert q\rvert<1
$$

Uso $a_m$ all’indice di partenza e conservo il segno di $q$ nel denominatore.

## Criterio del rapporto

Si applica quando $a_n\ne 0$ da un certo indice in poi ed esiste il limite

$$
\boxed{L=\lim_{n\to+\infty}\left|\frac{a_{n+1}}{a_n}\right|}
$$

<a href="./Criterio_del_rapporto_39_casi.pdf"><img src="./Criterio_del_rapporto_39_casi.png" width="420" alt="39 casi del criterio del rapporto. Ogni coppia di colonne mostra il termine e il limite L. Apri la tabella in PDF."></a>

Nella tabella $b,c>0$, $k$ è un intero positivo e $\alpha,\beta$ sono reali.

Conta il limite. I rapporti possono essere tutti minori di $1$ in valore assoluto e tendere a $1$.

## Criterio integrale

Nella versione delle slide, $a_n=f(n)$ con $f$ non negativa e decrescente su $[m,+\infty)$ e $\lim_{x\to+\infty}f(x)=0$.

$$
\sum_{n=m}^{+\infty} f(n)\ \text{converge}
\quad\Longleftrightarrow\quad
\int_m^{+\infty} f(x)\,dx\ \text{converge}
$$

Serie e integrale convergono insieme oppure divergono entrambi a $+\infty$.

## Serie telescopica

**Scarto di un indice** · Restano un termine iniziale e uno finale.

$$
a_n=\tilde{a}_n-\tilde{a}_{n+1}\qquad\Longrightarrow\qquad
\sum_{n=m}^{k}a_n=\tilde{a}_m-\tilde{a}_{k+1}
$$

**Scarto di due indici** · Restano due termini iniziali e due finali.

$$
a_n=\tilde{a}_n-\tilde{a}_{n+2}\qquad\Longrightarrow\qquad
\sum_{n=m}^{k}a_n=\tilde{a}_m+\tilde{a}_{m+1}-\tilde{a}_{k+1}-\tilde{a}_{k+2}
$$

Dopo le cancellazioni si calcola $\lim_{k\to+\infty}S_k$.

| Identità usate negli esercizi | Formula |
| --- | --- |
| Logaritmi per $n\ge 2$ | $\displaystyle\frac{\log(1+1/n)}{\log(n+1)\log n}=\frac1{\log n}-\frac1{\log(n+1)}$ |
| Fratti semplici per $n\ge 1$ | $\displaystyle\frac1{n(n+2)}=\frac12\left(\frac1n-\frac1{n+2}\right)$ |

## Decimali periodici

| Blocco | Valore | Numero di cifre |
| --- | --- | --- |
| Antiperiodo | $a$ | $r$ |
| Periodo | $p$ | $s$ |

Per la parte periodica uso $n=1$ come indice iniziale.

$$
a_n=\frac{p}{10^{r+ns}},\qquad
a_1=\frac{p}{10^{r+s}},\qquad q=10^{-s}
$$

$$
S_{\mathrm{per}}=\frac{p}{10^r(10^s-1)}
$$

Se la parte intera è zero, aggiungo la frazione dell’antiperiodo.

$$
\boxed{x=\frac{a}{10^r}+S_{\mathrm{per}}
=\frac{a(10^s-1)+p}{10^r(10^s-1)}}
$$

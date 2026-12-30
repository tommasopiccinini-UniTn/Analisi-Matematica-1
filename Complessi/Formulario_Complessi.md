# Numeri complessi · Formulario

$r=\lvert z\rvert$ è il modulo, $\theta$ è l'angolo di $z$.

**A · Da dove parto** (in ordine, mi fermo alla prima riga che va bene)

| Cosa vedo | Cosa faccio | Esempio |
| --- | --- | --- |
| **Un'espressione con frazioni da calcolare**, senza incognita, anche elevata a potenza | Prima la riduco ad $a+ib$: $i^n$ con il resto, denominatori via con il coniugato (tabella "Per cosa moltiplico?"), sommo. Poi, se c'è la potenza, riquadro B | 2 |
| **Una potenza da calcolare**: $(1+i)^5$, $i^{2023}$ | Angolo **per** $n$ → riquadro B | 1 |
| **"Quale affermazione è vera?"** su uno $z$ qualsiasi | Riquadro F | |
| **$z^n$ = numero**, "le radici di…" | Angolo **diviso** $n$ → riquadro B | 3 |
| **Solo $z$**, senza $\overline{z}$, $\lvert z\rvert$, Re, Im | • Solo $z$ alla prima: la ricavo e tolgo la frazione<br>• $z^2$ e $z$: formula di secondo grado<br>• $z^{2n}$ e $z^n$: pongo $t=z^n$, trovo $t$, poi faccio le radici<br>• $\frac{1}{z}$: prima moltiplico per $z$ | 4, 5 |
| **Un sistema** | $z=x+iy$ in tutte e due → riquadro D | 12 |
| **Moduli sommati** $=0$ | Ogni modulo deve fare $0$: risolvo i pezzi e tengo gli $z$ in comune | 13 |
| **"Che insieme è?"**, $\lvert z-a\rvert=\dots$ | Riquadro E | 14 |
| **$\overline{z}$ o $\lvert z\rvert$, solo prodotti e potenze**: un termine per lato (se serve, prima sposto) | Modulo dei due membri → riquadro C | 6, 7, 8 |
| **La stessa parentesi** su $z$ e su $\overline{z}$: $(\overline{z}+2)^3=z+2$ (se serve, prima sposto) | Pongo $w=z+2$, quindi $\overline{w}=\overline{z}+2$ → riquadro C | 9 |
| **Somme** con $\overline{z}$, $\lvert z\rvert$, oppure **Re, Im** | $z=x+iy$ → riquadro D | 10, 11 |

Nelle crocette, se trovare tutte le soluzioni è lungo, metto le risposte nell'equazione e vedo quale torna.

**B · Potenza o radice?**

La domanda è: **il numero di cui leggo l'angolo è la base o il risultato?**

| | Potenza | Radice |
| --- | --- | --- |
| Testo | $(1+i)^5=\ ?$ | $z^2=i$ |
| Il numero che vedo è | la **base** | il **risultato** |
| Il suo angolo è | già $\theta$: $\frac{\pi}{4}$ | **non** è $\theta$: $\frac{\pi}{2}$ è l'angolo di $z^2$ |
| Angolo | lo **moltiplico** per $n$ | aggiungo $2k\pi$ e **divido** per $n$ |
| Modulo | $r^n$ | $\sqrt[n]{\text{modulo del numero}}$ |
| Quanti risultati | $1$ | $n$, con $k=0,1,\dots,n-1$ |

**Angolo troppo grande o negativo:** tolgo o aggiungo giri di $2\pi$ finché sta tra $0$ e $2\pi$. $\frac{25\pi}{4}-6\pi=\frac{\pi}{4}$, $\ -\frac{\pi}{6}+2\pi=\frac{11\pi}{6}$, $\ -2\pi$ è $0$.

**Torno alla forma algebrica:** $re^{i\theta}=r(\cos\theta+i\sin\theta)$. Se servono solo i segni di $a+ib$ guardo il quadrante:

| Angolo | $0$ – $\frac{\pi}{2}$ | $\frac{\pi}{2}$ – $\pi$ | $\pi$ – $\frac{3\pi}{2}$ | $\frac{3\pi}{2}$ – $2\pi$ |
| --- | --- | --- | --- | --- |
| **Segni di $a$, $b$** | $+$, $+$ | $-$, $+$ | $-$, $-$ | $+$, $-$ |

Formula delle radici, con $R$ e $\varphi$ modulo e angolo del **numero a destra**:

$$
z^n=Re^{i\varphi}\quad\Rightarrow\quad z_k=\sqrt[n]{R}\left(\cos\theta_k+i\sin\theta_k\right),\qquad \theta_k=\frac{\varphi+2k\pi}{n}
$$

Le $n$ radici hanno tutte lo stesso modulo e formano un poligono regolare. Se $n\ge2$ la loro somma è $0$.

| Numero | $1$ | $i$ | $-1$ | $-i$ | $1+i$ | $-1+i$ | $\sqrt3+i$ | $1+\sqrt3\thinspace i$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Modulo** | $1$ | $1$ | $1$ | $1$ | $\sqrt2$ | $\sqrt2$ | $2$ | $2$ |
| **Angolo** | $0$ | $\frac{\pi}{2}$ | $\pi$ | $\frac{3\pi}{2}$ | $\frac{\pi}{4}$ | $\frac{3\pi}{4}$ | $\frac{\pi}{6}$ | $\frac{\pi}{3}$ |

Altri numeri: $\cos\theta=\frac{x}{r}$ e $\sin\theta=\frac{y}{r}$. Il **coniugato** ha lo stesso modulo e l'angolo **cambiato di segno**.

**C · Modulo dei due membri** (quando c'è $\overline{z}$ o $\lvert z\rvert$ e solo prodotti)

| Passo | Cosa faccio | Attenzione |
| --- | --- | --- |
| **1. Modulo** a sinistra e a destra | $\lvert\overline{z}\rvert=r$, $\lvert z^n\rvert=r^n$, $\lvert zw\rvert=\lvert z\rvert\lvert w\rvert$ | Una **somma** non si spezza: $\lvert z+1\rvert\ne r+1$ |
| **2. Trovo $r$** | Porto tutto a sinistra e **raccolgo**:<br>$r^3=r^2$ → $r^2(r-1)=0$ → $r=0$ o $r=1$ | Se divido per $r^2$ perdo $z=0$ |
| **3. Torno all'equazione di partenza** | Metto il valore di $r$ **lì** | Ho solo il modulo, non $z$. Se lo rimetto nell'equazione dei moduli viene $1=1$ |
| **4. Tolgo il coniugato** | Tabella qui sotto | |
| **5. Resta $z^n$ = numero** | Radici, riquadro B | Aggiungo $z=0$ se al passo 2 c'era $r=0$ |

**Per cosa moltiplico?**

| Cosa mi dà fastidio | Moltiplico per | Perché |
| --- | --- | --- |
| $\overline{z}$ con accanto già una $z$ | Niente: li unisco | $\overline{z}\thinspace z=r^2$ |
| $\overline{z}$ da solo, e nell'altro membro c'è $z$ | $z$ | $\overline{z}\cdot z=r^2$ |
| $\overline{z}^{\thinspace n}$, cioè $\overline{z^n}$ | $z^n$ | $\overline{z}^{\thinspace n}\cdot z^n=r^{2n}$ |
| $\overline{z}$ = numero | Niente: coniugo i due membri | $\overline{z}=-1+i$ → $z=-1-i$ |
| $z$ al denominatore in un'equazione | $z$ | Sparisce la frazione |
| $\frac{1}{z}$ o $\frac{z}{\overline{z}}$ da riscrivere | Sopra e sotto: $\overline{z}$ per $\frac1z$, $z$ per $\frac{z}{\overline{z}}$ | $\frac1z=\frac{\overline{z}}{r^2}$, $\frac{z}{\overline{z}}=\frac{z^2}{r^2}$ |
| $a+ib$ al denominatore | $a-ib$, sopra e sotto | $(a+ib)(a-ib)=a^2+b^2$ |

⚠️ Moltiplico o divido per $z$ solo con $z\ne0$. Il caso $z=0$ lo controllo a parte, nel testo di partenza.

**D · $z=x+iy$** (quando ci sono somme con $\overline{z}$, $\lvert z\rvert$, Re, Im)

| Passo | Cosa faccio |
| --- | --- |
| **1. Sostituisco** | $z=x+iy$, $\overline{z}=x-iy$, $\lvert z\rvert^2=x^2+y^2$, $\mathrm{Re}\thinspace z=x$, $\mathrm{Im}\thinspace z=y$, $z^2=x^2-y^2+2xyi$<br>$\lvert z-(a+ib)\rvert^2=(x-a)^2+(y-b)^2$ |
| **2. Separo** | Parte reale = parte reale, parte immaginaria = parte immaginaria |
| **3. Parto dall'equazione più facile** | • Si raccoglie: **raccolgo**, non divido. $4xy-y=0$ → $y(4x-1)=0$ → $y=0$ oppure $x=\frac14$<br>• C'è una lettera sola: la trovo subito<br>• È di primo grado: ricavo una lettera. $x-3y=0$ → $x=3y$<br>• $xy$ = numero: $xy=2$ → $y=\frac2x$ |
| **4. Un caso alla volta** | Metto quello che ho trovato nell'**altra** equazione. $x$ e $y$ devono essere **reali**: se $\Delta\lt0$ quel caso non dà soluzioni |
| **5. Riscrivo $z$** | Metto insieme $x$ e $y$ dello **stesso** caso |

Se resta $\lvert x-a\rvert$, divido in $x\ge a$ e $x\lt a$, e alla fine controllo che $x$ stia nel suo caso.

**E · Che figura è?** ($\lvert z-a\rvert$ è la distanza di $z$ da $a$)

| Equazione | Figura |
| --- | --- |
| $\lvert z-a\rvert=R$ | Circonferenza di centro $a$ e raggio $R$ |
| $\lvert z-a\rvert=\lvert z-b\rvert$ | Retta: asse del segmento $ab$ |
| $\lvert z-a\rvert+\lvert z-b\rvert=L$ | Ellisse di fuochi $a$ e $b$, se $L\gt\lvert a-b\rvert$ |
| $\lvert z-a\rvert=\mathrm{Re}\thinspace z$, con $a$ reale e $a\ne0$ | Parabola |

⚠️ Il segno: $\lvert z+2-i\rvert=\lvert z-(-2+i)\rvert$, quindi il centro è $-2+i$. Se devo trovare l'equazione: $z=x+iy$ ed elevo al quadrato. Trovata $y$, scrivo $z=x+iy$ con quella $y$.

**F · "Quale affermazione è vera?"**

1. Provo numeri facili: $i$, $-1$, $1+i$, $-i$. Basta che uno non vada bene e la risposta è **falsa**.
2. Quella che resta la controllo con le proprietà:

| | Modulo | Angolo |
| --- | --- | --- |
| $\overline{z}$ | $r$ | $-\theta$, cioè $2\pi-\theta$ |
| $\frac1z$ | $\frac1r$ | $-\theta$, cioè $2\pi-\theta$ |
| $z^n$ | $r^n$ | $n\theta$ |
| Radici $n$-esime di $z$ | $\sqrt[n]{r}$, **non** $r$ | una ogni $\frac{2\pi}{n}$ (radici quadrate: $w$ e $-w$) |

- $\mathrm{Re}\thinspace\overline{z}=\mathrm{Re}\thinspace z$, $\ \mathrm{Im}\thinspace\overline{z}=-\mathrm{Im}\thinspace z$
- $\frac1z=\overline{z}$ **solo se** $r=1$. Se $r=1$, anche $z^n$ ha modulo $1$.

## Esempi con tutti i passaggi

**1 · Potenza** · $(1+i)^5$

- $1+i$ è la base: modulo $\sqrt2$, angolo $\frac{\pi}{4}$.
- Modulo: $(\sqrt2)^5=4\sqrt2$. Angolo: $5\cdot\frac{\pi}{4}=\frac{5\pi}{4}$.
- $4\sqrt2\left(-\frac{\sqrt2}{2}-\frac{\sqrt2}{2}i\right)=-4-4i$

Per $i^n$ basta il resto di $n$ diviso $4$: resto $0,1,2,3$ → $1,\ i,\ -1,\ -i$. Quindi $i^{2023}=i^3=-i$.

**2 · Espressione con frazioni** · $\left(\frac{1-i}{1+i}\right)^7$

- Prima la frazione, sopra e sotto per $1-i$: $\frac{(1-i)^2}{(1+i)(1-i)}=\frac{-2i}{2}=-i$.
- Poi la potenza: $(-i)^7=(-1)^7\thinspace i^7=-i^7$.
- $7$ diviso $4$ ha resto $3$: $i^7=-i$. Quindi viene $i$.

**3 · Radice** · $z^3=-2+2i$

- $-2+2i$ è il risultato: modulo $2\sqrt2$, angolo $\frac{3\pi}{4}$.
- Modulo di $z$: $\sqrt[3]{2\sqrt2}=\sqrt2$.
- Angoli: $\theta_k=\frac{\frac{3\pi}{4}+2k\pi}{3}$ → $\frac{\pi}{4},\ \frac{11\pi}{12},\ \frac{19\pi}{12}$.
- $z_k=\sqrt2(\cos\theta_k+i\sin\theta_k)$. La prima è $z_0=1+i$.

**4 · Secondo grado** · $z+\frac{2i}{z}=2+i$

- Moltiplico per $z$: $z^2-(2+i)z+2i=0$.
- $\Delta=(2+i)^2-8i=3-4i$.
- Cerco $a+ib$ con $(a+ib)^2=3-4i$: $a^2-b^2=3$ e $2ab=-4$ → $2-i$.
- $z=\frac{2+i\pm(2-i)}{2}$ → $z=2$ oppure $z=i$.

Se $\Delta$ è reale negativo: $\sqrt\Delta=i\sqrt{-\Delta}$. Per esempio $z^2-2z+5=0$, $\Delta=-16$, $z=\frac{2\pm4i}{2}=1\pm2i$.

**5 · Pongo $t$** · $z^4+2z^2+4=0$

- $t=z^2$: $t^2+2t+4=0$, $\Delta=-12$, $t=-1\pm\sqrt3\thinspace i$.
- Ora $z^2=t$, sono due radici da fare. Il modulo di $t$ è $2$, quindi quello di $z$ è $\sqrt2$.
- $t=-1+\sqrt3\thinspace i$, angolo $\frac{2\pi}{3}$ → $\theta=\frac{\pi}{3},\ \frac{4\pi}{3}$ → $z=\pm\left(\frac{\sqrt2}{2}+\frac{\sqrt6}{2}i\right)$.
- $t=-1-\sqrt3\thinspace i$, angolo $\frac{4\pi}{3}$ → $\theta=\frac{2\pi}{3},\ \frac{5\pi}{3}$ → $z=\pm\left(\frac{\sqrt2}{2}-\frac{\sqrt6}{2}i\right)$.

**6 · Coniugato già accanto a $z$** · $\overline{z}z^3=i$

- Modulo: $r\cdot r^3=1$ → $r^4=1$ → $r=1$.
- Torno al testo e unisco: $\overline{z}z^3=(\overline{z}z)z^2=r^2z^2=z^2$. Quindi $z^2=i$.
- Radici di $i$ (modulo $1$, angolo $\frac{\pi}{2}$): $\theta_k=\frac{\frac{\pi}{2}+2k\pi}{2}$ → $\frac{\pi}{4},\ \frac{5\pi}{4}$.
- $z=\pm\left(\frac{\sqrt2}{2}+\frac{\sqrt2}{2}i\right)$: **2 soluzioni**.

**7 · Coniugato dall'altra parte** · $z^3=\overline{z^2}$

- Modulo: $r^3=r^2$ → $r^2(r-1)=0$ → $r=0$ oppure $r=1$.
- $r=0$: $z=0$. Va bene, $0=0$.
- $r=1$: moltiplico per $z^2$. A sinistra $z^3\cdot z^2=z^5$, a destra $\overline{z^2}\cdot z^2=r^4=1$. Quindi $z^5=1$.
- Radici di $1$ (modulo $1$, angolo $0$): $\theta_k=\frac{2k\pi}{5}$, con $k=0,1,2,3,4$.
- **6 soluzioni**: $z=0$ e le $5$ radici quinte di $1$.

**8 · Modulo nel testo** · $\lvert z\rvert\overline{z}=-\sqrt2+\sqrt2\thinspace i$

- Modulo: $r\cdot r=\sqrt{2+2}=2$ → $r=\sqrt2$.
- Torno al testo: $\sqrt2\thinspace\overline{z}=-\sqrt2+\sqrt2\thinspace i$ → $\overline{z}=-1+i$.
- Coniugo: $z=-1-i$.

**9 · Pongo $w$** · $(\overline{z}+2)^3=z+2$

- $w=z+2$, quindi $\overline{w}=\overline{z}+2$ e l'equazione è $\overline{w}^{\thinspace3}=w$.
- Modulo: $\lvert w\rvert^3=\lvert w\rvert$ → $\lvert w\rvert=0$ oppure $\lvert w\rvert=1$.
- $\lvert w\rvert=1$: moltiplico per $w^3$ → $1=w^4$ → $w=1,\ i,\ -1,\ -i$.
- Torno a $z=w-2$: $z=-2,\ -1,\ -2+i,\ -3,\ -2-i$.

**10 · Somma con il coniugato** · $2z^2+\overline{z}=-1$

- Sostituisco: $2(x^2-y^2+2xyi)+x-iy+1=0$.
- Reale: $2x^2-2y^2+x+1=0$. Immaginaria: $4xy-y=0$ → $y(4x-1)=0$.
- Caso $y=0$: $2x^2+x+1=0$, $\Delta=-7\lt0$ → niente.
- Caso $x=\frac14$: $\frac18-2y^2+\frac14+1=0$ → $y^2=\frac{11}{16}$ → $y=\pm\frac{\sqrt{11}}{4}$.
- $z=\frac14\pm\frac{\sqrt{11}}{4}i$

**11 · Modulo di una somma** · $z^2+\lvert z-1\rvert=1$

- $\lvert z-1\rvert$ e $1$ sono reali, quindi anche $z^2$ è reale: $2xy=0$ → $y=0$ oppure $x=0$.
- Caso $y=0$: $x^2+\lvert x-1\rvert=1$.
  - $x\ge1$: $x^2+x-2=0$ → $x=1$ (l'altra, $-2$, è fuori dal caso).
  - $x\lt1$: $x^2-x=0$ → $x=0$ (l'altra, $1$, è fuori dal caso).
- Caso $x=0$: $-y^2+\sqrt{1+y^2}=1$ → $\sqrt{1+y^2}=1+y^2$ → $1+y^2=1$ → $y=0$.
- $z=0$ oppure $z=1$

**12 · Sistema** · $\lvert z-2\rvert=2$ e $\mathrm{Im}\thinspace z=2\thinspace\mathrm{Re}\thinspace z$

- La seconda è la più facile: $y=2x$.
- La prima al quadrato: $(x-2)^2+y^2=4$ → $(x-2)^2+4x^2=4$ → $5x^2-4x=0$ → $x(5x-4)=0$.
- $x=0$ → $y=0$. $x=\frac45$ → $y=\frac85$.
- $z=0$ oppure $z=\frac45+\frac85i$

**13 · Moduli sommati** · $\lvert z-1+i\rvert+\lvert iz-1-i\rvert=0$

- Primo modulo: $z=1-i$.
- Secondo modulo: $iz=1+i$ → $z=\frac{1+i}{i}=1-i$.
- È lo stesso $z$: **una soluzione**, $z=1-i$. Se venivano diversi, nessuna.

**14 · Figura** · $\lvert z-2\rvert=\lvert z+2i\rvert$

- Distanza da $2$ uguale a distanza da $-2i$: è una retta.
- Equazione: $(x-2)^2+y^2=x^2+(y+2)^2$ → $-4x=4y$ → $y=-x$.

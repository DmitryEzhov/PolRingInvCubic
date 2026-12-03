## Polynomial Ring of Invariants of Cubic


**Form of cubic:**

$$
F(x,y)=f+ax+cy+bx^2+exy+dy^2+gx^3+nx^2y+mxy^2+hy^3
$$


**39 generators of ring:**

* degree 1: $g, n, m, h$

* degree 3:

$$
\begin{aligned}
Q&=6bhn-2bm^2+6dgm-2dn^2-9egh+emn\\
K_{52}&=12agm-4an^2-4b^2m+4ben-3e^2g\\
K_{43}&=36agh-4amn-12b^2h+8bdn+12cgm-4cn^2-12deg+e^2n\\
K_{34}&=36cgh-4cmn-12d^2g+8bdm+12ahn-4am^2-12beh+e^2m\\
K_{25}&=12chn-4cm^2-4d^2n+4dem-3e^2h
\end{aligned}
$$

* degree 4:

$$
\begin{aligned}
J_3=&24Qf+16a^2m^2-48a^2hn-16abdm+24abeh+144acgh-16acmn-48ad^2g+24aden-8ae^2m\\
&-48b^2ch+16b^2d^2-16bcdn+24bcem-8bde^2-48c^2gm+16c^2n^2+24cdeg-8ce^2n+e^4
\end{aligned}
$$

* degree 5:

  6 generators in `W5_polys.txt`

* degree 6:

  1 generator in `W6_polys.txt`

* degree 7:

  5 generators in `W7_polys.txt`

* degree 8:

  7 generators in `W8_polys.txt`

* degree 12:

  10 generators in `W12_polys.txt`


**119 syzygies:** in `syzygies.tex`


**hsop:**

$$
(g,\, h,\, n-m,\, K_{52}+K_{25},\, J_3,\, W_6,\, W_{8,12,6}+W_{8,6,12},\, W_{12,10,17}+K_{25}^4+(m+n)^{12})
$$


**Link:** [Preprint](https://zenodo.org/records/24284862)

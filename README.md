# Cross-coupled BJT negative resistance oscillator (4 MHz)

Oscilador harmônico diferencial baseado em par acoplado cruzado com transistores bipolares 2N2222A e tanque ressonante LC, sintonizado em 4.00 MHz.

Projeto desenvolvido no DAELN da Universidade Tecnológica Federal do Paraná (UTFPR), sob orientação do Prof. Thomaz Milton Navarro Verastegui.

Para o equacionamento completo de pequenos sinais e os cálculos analíticos, consulte o [relatório técnico em PDF](docs/Relatorio_NRO.pdf).

---

## Especificações e resultados

| Parâmetro | Requisito | Simulado (LTspice) | Medido em bancada |
| :--- | :--- | :--- | :--- |
| Topologia | Par acoplado cruzado diferencial | 2N2222A | Montagem em placa perfurada |
| Frequência central (\(f_0\)) | 4.00 MHz | 4.08 MHz | 4.04 MHz (+1.0%) |
| Alimentação (\(V_{CC}\)) | 10.0 V | 10.0 V | 10.2 V |
| Tensão de saída (\(V_{pp}\)) | Senoidal simétrica | ~20 V | 20.4 V |
| Indutância do tanque (\(L_{tanque}\)) | 4.40 \(\mu\text{H}\) (\(2 \times 2.2\ \mu\text{H}\)) | 4.40 \(\mu\text{H}\) | \(2 \times 2.2\ \mu\text{H}\) |
| Capacitância do tanque (\(C_{tanque}\)) | 360.17 pF (calculado) | 330 pF | 330 pF nominal + ~7 pF parasita |

---

## Princípio de operação

### Condição de oscilação

Em um circuito tanque LC real, a resistência série das bobinas e as perdas dielétricas amortecem o sinal. Para manter a oscilação contínua com amplitude constante, o circuito ativo fornece uma resistência diferencial negativa (\(-R_n\)) em paralelo com o tanque, satisfazendo a condição de Barkhausen:

$$|-R_n| \le R_p$$

onde \(R_p\) é a resistência equivalente paralela das perdas do tanque.

<p align="center">
  <img src="docs/images/image4.png" alt="Tanque LC com resistência negativa" width="460">
  <br><em>Circuito ressonante LC em paralelo com a resistência negativa equivalente.</em>
</p>

### O par acoplado cruzado

A resistência negativa é gerada conectando o coletor de cada transistor à base do transistor oposto, formando uma malha de realimentação positiva.

<p align="center">
  <img src="docs/images/image5.png" alt="Impedância do par acoplado cruzado" width="400">
</p>

Pelo modelo de pequenos sinais (\(\pi\)) para frequências elevadas, com transcondutância \(g_m = \frac{I_C}{V_T}\) e resistência dinâmica \(r_\pi\):

$$R_{in} = \frac{V_x}{I_x} \approx -\frac{2}{g_m}$$

<p align="center">
  <img src="docs/images/image7.png" alt="Modelo pi do par acoplado cruzado" width="500">
  <br><em>Modelo de pequenos sinais do par diferencial acoplado em cruz.</em>
</p>

A corrente de polarização foi ajustada para cerca de 4 mA por espelho de corrente, garantindo \(g_m\) suficiente para iniciar a oscilação e manter o sinal estável. Capacitores de 22 pF entre base e coletor evitam saturação contínua na junção base-coletor em regime de alta frequência.

---

## Simulação no LTspice

O circuito foi simulado no LTspice com modelos SPICE do 2N2222A:

<p align="center">
  <img src="docs/images/image10.png" alt="Esquemático no LTspice" width="700">
  <br><em>Esquemático do oscilador no LTspice com espelhos de corrente e tanque LC.</em>
</p>

A análise transitória mostra a estabilização da forma de onda senoidal após cerca de \(2\ \mu\text{s}\). A transformada de Fourier (FFT) indica a fundamental em 4.08 MHz.

<p align="center">
  <img src="docs/images/image11.png" alt="Forma de onda transitória" width="48%">
  <img src="docs/images/image12.png" alt="Espectro FFT LTspice" width="48%">
  <br><em>Formas de onda senoidais complementares (esquerda) e FFT com fundamental em 4.08 MHz (direita).</em>
</p>

---

## Montagem e testes de bancada

Para reduzir indutâncias e capacitâncias parasitas que ocorreriam em matriz de contatos (protoboard), a montagem foi feita em placa perfurada ilhada com plano de terra soldado:

<p align="center">
  <img src="docs/images/image13.jpg" alt="Circuito montado em placa perfurada" width="520">
  <br><em>Circuito montado em placa perfurada.</em>
</p>

Alimentado com 10.2 V em fonte DC regulada e medido com ponta atenuadora 10x em osciloscópio digital:

<p align="center">
  <img src="docs/images/image14.jpg" alt="Forma de onda real no osciloscópio" width="580">
  <br><em>Saída no osciloscópio: frequência de 4.04 MHz e amplitude de 20.4 V pico a pico.</em>
</p>

A diferença de 40 kHz em relação ao requisito de 4.00 MHz decorre das tolerâncias dos indutores comerciais e da capacitância parasita da montagem, estimada em cerca de 7 pF.

---

## Estrutura do repositório

```text
bjt-negative-resistance-oscillator/
├── docs/
│   ├── Relatorio_NRO.pdf          # Relatório acadêmico completo
│   ├── Relatorio NRO.docx         # Documento original
│   └── images/                    # Figuras, esquemáticos e fotos da bancada
├── simulation/
│   └── NRO_4MHz.asc               # Arquivo de simulação para LTspice
├── .gitignore
└── README.md
```

---

## Ferramentas e componentes

* Simulação: LTspice
* Instrumentos: osciloscópio digital, fonte DC regulada, gerador de funções
* Componentes: transistores NPN 2N2222A, indutores axiais de RF (2.2 uH), capacitores cerâmicos C0G/NP0

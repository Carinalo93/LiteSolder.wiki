What is possible with the LiteSolder extension?

Read our paper about "Integration eines Lotpasten-Extruders in ein bestehendes System: Untersuchung der Extrusions- und Verlöteigenschaften" written in german. You can download it [here](https://github.com/Carinalo93/LiteSolder/blob/master/Logo/Wissenschaftliche Ausarbeitung - LiteSolder.pdf).

The best solderpaste in our test was the SuperFinePitch-6 for small footprints and FinePitch-3 for footprints >= 0603(Imperial).

We choosed three types of solderpaste for our tests: 

![lotpasten](https://user-images.githubusercontent.com/44228694/52916662-af816000-32e2-11e9-97d6-f06e17f9bf7a.jpg)

You can order two of them at [martin-smt](http://www.martin-smt.de/rework/verbrauchs-material/lotpasten.html) and the last one at [Chipquick](https://www.chipquik.com/store/).

In the next picture you can see the results after dispensing. While the results of the two solderpastes from martin smt look good, the CHIPQUICK SMD291SNL solderpaste has a lot of disadvantages. Here was a lot of solder paste available in many extrusion processes, but the paste did not stick to the pad very well. Sometimes a very large amount gets stuck on a pad so the flux is very poorly taxable.

![vergleich lotpasten unverlotet](https://user-images.githubusercontent.com/44228694/52916793-2c610980-32e4-11e9-8659-7d21f1b2b804.png)

After soldering it looks like this:

![vergleich lotpasten verlotet](https://user-images.githubusercontent.com/44228694/52916796-2ff49080-32e4-11e9-9bed-5f2928b95439.png)

The results after soldering are acceptable for all pastes.

Afterwards we tried to dispense solderpaste (super Fine-Pitch 6) on a BGA81 footprint. On the right half of the picture you can see the result. It shows the potential of the LiteSolder extension in combination with a suitable solder paste.

![ergebnis bga 81](https://user-images.githubusercontent.com/44228694/52916799-34b94480-32e4-11e9-8348-f6fc9f721303.png)

**Limitations**
* only round pads
* only one size of the solderpaste dot
* pads smaller than BGA81 footprints are difficult to dispense


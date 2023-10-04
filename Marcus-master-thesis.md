Marcus wants to write a master thesis @ [HPI OSM faculty](https://osm.hpi.de) about some kind of fault injection/testing topic

# Ideas

* using JTAG which enables you to read/write the STM32 RAM to write bit flips into the running system and see if it breaks
  * existing [thesis](https://scholar.google.de/scholar_url?url=https://scholar.sun.ac.za/bitstream/handle/10019.1/127379/pheiffer_fault_2023.pdf%3Fsequence%3D1&hl=en&sa=X&d=4102462637935282783&ei=r7trZPyjCL6Cy9YP9LmFmAU&scisig=AGlGAw9xvHBlmVDXb0W_b_FKK_n8&oi=scholaralrt&hist=u15kErAAAAAJ:253680870959852727:AGlGAw93q9lp2AnxgU9ahfelTv4s&html=&pos=0&folt=kw) that uses simulated fault injection introducing bitflips in memory using matrix multiplication as an example.
  * Simulate single event upsets in the binary code by manipulating that and then testing it: https://gitlab.com/acubesat/obc/seu-tester
  * [paper on EMPs that triggers SEUs using EMP](https://inria.hal.science/hal-01961008/document)
  * [thesis on designing a cubesat software + radiation hardening](https://www.diva-portal.org/smash/get/diva2:1499093/FULLTEXT01.pdf)
  * [paper describing development of a software simulating SEUs for cubesats](https://drive.google.com/file/d/1pcHS21sdS9qOGtFpiv2cRjHNNf6MDFiD/view) 🫶🏻
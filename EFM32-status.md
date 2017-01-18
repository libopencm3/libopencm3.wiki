For the **Tiny Gecko**, **Gecko**, **Leopard Gecko** and **Giant Gecko** families, there are working vector tables and linker scripts, which is everything that is required to use the chips themselves. Peripherials are only supported through the vendor's free emlib library so far.

The **Zero Gecko** and **Wonder Gecko** series are **not** supported so far. (They the Cortex-M0 and Cortex-M4 cores, respectively. While this doesn't exclude them from being supported in libopencm3 despite its name, they'd need further testing.)

See [[the EFM32 page|EFM32]] for details about this series.
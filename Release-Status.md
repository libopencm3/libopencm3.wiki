# Release status #

We need finish those things before we make release:
(it's checklist). The first release will be targeted
to the status of STM32 target. Other targets can have
some missing features.

- [ ] Take all the "deprecated" functions and drop them
- [ ] Unify the clock setup to the style used in F4
- [ ] Fix the ADC signed injected readings somehow
- [ ] Unify style and clean the doxygen documentation
- [ ] anything else anyone wants to suggest?

# Development roadmap #

Different developers have different areas where they'd like to spend their time.... This is an attempt at keeping a rough list of prioritised development areas.

## karlp ##

as of 12 April, 2016....

* devices.data migration (from explictly maintained linker scripts)
* lm3s support improvement (to make it easier to use qemu)
* "old" patches
* automated testing
* USB gadget zero expansion
* doxygen cleanup
* unification / deduplication of common peripheral code
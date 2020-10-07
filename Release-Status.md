# Release roadmap #
## "now" (2020q3)
* Tag the current state as a named version (v0.8.0) given how little has been getting merged and that it, well, is stable for existing parts.
* Drop all existing deprecated that's more than 2 years old
* stabilze the jenkins usb regression tests

## Next (2020q4)
* Merge as much as possible/everything in an attempt to catch up again.  There _will_ be regressions.  Make new APIs, provide backwards compat as second class wrappers, but do _try_ and make sure old code doesn't completely break.
* try and keep an ABI/API comparison page ala https://abi-laboratory.pro/index.php?view=abi-tracker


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
**Research idea** · [Simulation overview](Kerr-Simulation-Overview)

Could Simularity reproduce an X-ray spectrum from a real telescope and show which parts of the simulated accretion disc contribute to it?

## A first comparison

The galaxy MCG–6-30-15 has a [broad iron Kα emission line](https://doi.org/10.1038/375659a0). XMM-Newton can measure the shape of that line even though it cannot resolve the inner disc in an image.

1. Choose a public observation from the [XMM-Newton Science Archive](https://nxsa.esac.esa.int/). Keep the observation ID, source and background spectra, exposure and detector response files together so others can repeat the comparison.
2. Use the same simulated rays to build a disc image and a spectrum. For the image, group the light by where it appears on the sky. For the spectrum, sum the contributions across the image by photon energy.
3. Include the underlying X-ray continuum and absorption. Apply the telescope's effective area, energy response and exposure to predict counts in each detector channel. Compare those predictions with the recorded counts, accounting for background and statistical uncertainty.

## From the spectrum back to the disc

Select a band in the observed spectrum, such as the low-energy wing of the iron line. Highlight each patch of the simulated disc in proportion to its predicted contribution to that band.

Repeat the comparison with different black hole spins, viewing angles and disc illumination patterns. If two models fit the data equally well but highlight different regions, the spectrum alone cannot tell us which region produced the signal.

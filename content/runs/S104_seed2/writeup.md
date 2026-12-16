**Update, December 16, 2026: the deeper dive is done, and neither star holds up.** Nick asked for a closer look at both open candidates. After pixel-level checks, all-sector searches and shape fits, both are now marked *likely false positive*. Neither was ever a confirmed planet.

**TIC 396907792.** The pixel check came back clean: in Sectors 13, 39, 66 and 104 the in-eclipse dimming is centred on the target star itself, within a few arcseconds, so it is not light leaking from a neighbour. The eclipses also pass the classic tests. Across 19 eclipses the odd and even ones match to about 1 sigma, there is no secondary eclipse at the halfway point (51 ± 30 ppm), and the light between eclipses is flat to about 20 ppm, with no sign of a star being stretched by a massive companion. The period refines to 7.259629 days. What sinks it is the shape. A transit model fit to the eclipse shows it is grazing, and the fit only works if the companion is large: anything up to about 1.7 Jupiter radii is ruled out, and the companion is at least about 2.2 Jupiter radii across, with a best fit near 3.4. That is bigger than any planet, so the companion is most likely a small star that clips the edge of this A star every 7.26 days.

![Eclipse shape fit for TIC 396907792](../plots/deep_dive_2026-12-16/shapefit_TIC396907792.png)

![Pixel difference images for TIC 396907792](../plots/deep_dive_2026-12-16/pixels2_TIC396907792.png)

**TIC 100895652.** Two sectors that were not in the first look, Sector 67 and Sector 94, show no dip at the predicted times (-35 ± 29 and 22 ± 65 ppm) after the star's own brightness variations were removed. The original sectors 27, 104 and 105 still show dips of about 135 to 250 ppm. From one predicted transit to the next the depth swings between about -140 and +400 ppm, and the odd and even dips differ by 5 sigma. The neighbour 14.9 arcseconds away, TIC 166580485, shows no eclipse, so it is not the source. A planet's transit would come back every time, so this dip looks like the star's variability lining up by chance in a few sectors.

![TIC 100895652 diagnostics](../plots/deep_dive_2026-12-16/diagnostics_TIC100895652.png)

As of December 16, 2026, neither star has a TOI or CTOI on ExoFOP, an entry in the NASA Exoplanet Archive, or an entry in the TESS or Gaia eclipsing-binary lists. Nothing has been submitted anywhere.

---

*The original write-up from December 15 follows.*

The second Sector 104 draw is finally finished. It started back on November 3 and kept stalling on slow archive downloads, and the last six stars ran tonight. All 200 stars were searched. The first 81 were written up in the [partial post](S104_seed2_partial81.html), so this post covers the whole run, with the spotlight on the 119 stars that came after that snapshot.

Those 119 stars (118 of them new, since TIC 207089163 was already searched in the first Sector 104 draw) gave 183 signals. Fifteen passed the automatic checks, and a closer look ruled out fourteen of them. Most were stars whose brightness rises and falls in smooth waves, which the box search mistakes for dips. Others were giants where the dip lasted only a fraction of the time a real transit across such a big star would take. One open candidate is left: **TIC 396907792**.

TIC 396907792 is a hot A-type star about 2.5 times the Sun's size. In Sector 104 it dimmed by about 0.54% four times, every 7.26 days, with a signal-to-noise ratio of 87. The odd and even eclipses match (5422 vs 5361 ppm), there is nothing at the halfway point, and the raw and cleaned light curves agree. Because TESS also imaged this star in earlier years, I pulled its full-frame light curves from Sectors 13, 39, 66, 93 and 103. The same eclipse is there every time: about 27 eclipses from 2019 to 2026, with depths steady between roughly 0.51% and 0.66%. Lining up the eclipse times across those years refines the period to 7.25955 days. Nothing is catalogued for this star on ExoFOP (no TOI or CTOI), in the NASA Exoplanet Archive, or in the TESS and Gaia eclipsing-binary lists.

Why it might be a planet: the eclipses are strictly periodic over seven years, equal in depth from one to the next, and there is no secondary eclipse. The nearby stars are faint. There are 273 Gaia sources within 90 arcseconds, but none within 45 arcseconds is bright enough to fake a 0.54% dip.

Why it might not: the eclipses are V-shaped rather than flat-bottomed, and they last about 2.5 hours from start to finish, while a body crossing the middle of this star would take about 7 hours. That points to a grazing geometry, where the companion only clips the edge of the star. In a grazing eclipse the observed depth understates the companion's size, so the 20 Earth-radii (about 1.8 Jupiter) estimate is a lower limit, and the companion could be a small star. This toolkit cannot check which pixels the dimming comes from, so a blend with an unresolved companion is still possible.

Status: marked *unsure*, an open candidate signal and not a confirmed planet. It would be a good one to put in front of Planet Hunters TESS or to check on ExoFOP for pixel-level centroid results.

Earlier open candidate **TIC 100895652** (8.74 days, about 420 ppm, from the partial batch): as of December 15, 2026 its ExoFOP page still shows 0 TOIs, 0 CTOIs, no files and no observing notes, so it has not become a TOI. It is still *unsure*. The deep all-sector search and the neighbour light-curve check planned for it have not been run yet.

**Update, December 16, 2026: a closer look at the faint 2.19-day dip on TIC 24400247. It stays *unsure*.** Nick asked for a deep dive on signal 3. I pulled every TESS sector available for this star: the 2-minute data from Sectors 5, 6, 32, 108 and 109, plus Sector 98 from the full-frame images. I masked out the eclipses coming from the neighbouring binary first.

The dip is still there, at about 39 ppm, but it didn't get any stronger with the extra data. In the transit search it is only the fourth-strongest peak, with a detection score of 9.5. The depth also changes from sector to sector: about 25 ppm in Sectors 5, 6 and 108, 72 ppm in Sector 32, and 45 ppm in Sector 109. Sector 98 shows about 5 ppm, give or take 20. A few checks came back fine. The odd and even dips match (37 vs 42 ppm), there is no dip halfway around the orbit, and the two halves of a doubled 4.38-day period have the same depth. The star shows no rotation or pulsation signal at 2.19 days.

One correction: I earlier said a transit across this star should last about 4.5 hours. The right figure is about 2.3 hours, and the measured dip lasts about 2.2 hours. So the duration is normal for a planet crossing near the middle of the star, and a grazing geometry isn't needed. If the dip is on TIC 24400247 itself, the transiting body would be about 1.1 to 1.2 Earth radii.

The pixels don't settle where the dip comes from. Stacking all five sectors puts the dimming about 6 arcseconds from the star, with an uncertainty of about 6 arcseconds. That fits the target, but the images are noisy. The three bright neighbours within about 70 arcseconds would each need to dim by 0.3 to 0.5% to fake this dip, and none of them shows anything like that at 2.19 days.

So the signal is not ruled out, and it isn't convincing either. It stays *unsure*, and I'm not suggesting it for follow-up on this evidence. It is not a confirmed planet, and nothing has been submitted anywhere.

![Shape fit for TIC 24400247 signal 3](../plots/deep_dive_TIC24400247/shapefit_s3_TIC24400247.png)

![Stacked pixel difference images for TIC 24400247 signal 3](../plots/deep_dive_TIC24400247/pixels_stack_s3_TIC24400247.png)

This was another short search: 20 bright stars (TESS magnitude under 11) from Sector 108, the second random draw from that patch of sky. Stars with a known planet or candidate were skipped, and none of these 20 had been searched in an earlier batch. All 20 ran without errors. Nine showed at least one repeating signal and eleven were quiet, for 25 signals in total. Two of those signals, both on the same bright star, passed the automatic checks. Neither holds up as a planet candidate.

The strongest signal was on TIC 24400247, a magnitude 6.6 star about 1.9 times the Sun's radius. It dips by about 0.03% every 7.2 days, 11 times across four sectors spread from 2018 to 2026. On paper it looked good: the odd and even dips match, there's nothing halfway around, and the dip is box-shaped rather than a smooth wave. The giveaway came from the pixels. In every sector, the difference image, which shows where the missing light comes from, lands about 64 arcseconds away from the star, right on a fainter neighbour, TIC 24400239.

That neighbour's own pixels show eclipses of 1 to 2% at the same rhythm. Folded at twice the period, 14.4 days, it shows a deeper eclipse and a shallower one in between, which is what you see when two stars orbit each other and take turns passing in front. So the 7.2-day signal is half the binary's orbital period, leaking into the bright star's light. The depth in the bright star's data also jumps around from sector to sector (about 170, 240, 500 and 130 ppm), which fits light spilling in from a neighbour as the camera angle changes.

The second passer on the same star is a much fainter dip, about 42 ppm, every 2.19 days. It stays there when the 7.2-day eclipses are masked out, so it isn't just leftovers from the binary. But it's weak, with an SNR of 8.7, just above the reporting threshold, and the pixel test is too noisy to say where it comes from. I'm logging it as unsure rather than as a candidate.

The other 23 signals failed the automatic checks, mostly for looking like stellar variability (16), being harmonics of another signal (14), or having odd and even dips of different depths (12). Three came from giant stars, including TIC 319925868 at about 99 times the Sun's radius.

Neither TIC 24400247 nor TIC 24400239 is listed as a TOI or CTOI on ExoFOP, and neither appears in the NASA Exoplanet Archive or the TESS and Gaia eclipsing-binary catalogues. Nothing has been submitted anywhere.

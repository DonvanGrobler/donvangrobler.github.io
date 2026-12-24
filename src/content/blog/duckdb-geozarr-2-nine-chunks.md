---
title: "Surely DuckDB can calculate an average?"
description: "Xarray took 71 milliseconds. My first DuckDB attempt took 785. I wanted to know what I’d done wrong."
publishedDate: 2026-12-23
updatedDate: 2026-12-24
tags:
  - Earth observation
  - DuckDB
  - GeoZarr
featured: false
draft: false
---

<nav class="series-nav" aria-label="DuckDB and GeoZarr"><strong>DuckDB and GeoZarr · Part 2</strong> <a href="/blog/duckdb-geozarr-1-reading-satellite-archives/">Part 1 · The pixel</a></nav>

Of all the things I thought I might struggle with when I started experimenting with DuckDB and satellite data, calculating an average was fairly low on the list.

Then I asked Xarray and DuckDB to calculate the mean of the same little test array.

Xarray took about **71 milliseconds**. DuckDB-Zarr took **785**.

I had a look at my SQL. There’s only so much time you can spend staring at `AVG(value)` before you start looking elsewhere.

In [the first post](/blog/duckdb-geozarr-1-reading-satellite-archives/), putting several dates in the same Zarr chunk helped me get the history of one pixel. I could leave most of the archive alone. This time I’d asked for the average of the *entire* array. Good luck skipping any of that.

## How much information do I need to calculate an average?

Here’s a little test. On Monday I get four readings. They’re all 2. On Tuesday I get one reading. It’s 10.

What’s the average?

<figure>
  <a href="/images/blog/duckdb-geozarr/weights.svg" title="Open the full-size figure">
    <img src="/images/blog/duckdb-geozarr/weights.svg" width="760" height="403" alt="Four readings of two on one day and a single reading of ten on another give a daily mean of six or a per-reading mean of 3.6." loading="eager" />
  </a>
  <figcaption>It all depends on whether each day or each observation gets a vote.</figcaption>
</figure>

If you got 6, you gave Monday and Tuesday equal weight. If you got 3.6, you gave all five readings equal weight.

I wanted the second answer. Which means that if you’re processing Monday’s data, you can just tell me you’ve got **four readings adding up to eight**. I can take it from there.

That gave me something to try with Zarr. The reader already has to open each block of data and work through the values. Could it keep a running sum and a count of the valid observations, then hand those to DuckDB?

It could. There was one small problem with the first version I tried. It couldn’t handle 0.1.

Slightly inconvenient when working with soil moisture.

## Nine chunks and a lot of soil moisture

Once the reader could handle the measurements I actually wanted to use, I tried it on [ESA’s CCI soil moisture data](https://catalogue.ceda.ac.uk/uuid/c7e974411cfe4cf99cb077f7cb4d75d4/). I picked a patch of Europe and asked for the average from April through July 2020.

That gave me 228,384 possible observations. Of those, 44,168 were missing. I wanted each of the remaining 184,216 to count once.

<figure>
  <a href="/images/blog/duckdb-geozarr/states.svg" title="Open the full-size figure">
    <img src="/images/blog/duckdb-geozarr/states.svg" width="760" height="401" alt="Both methods return mean soil moisture of 0.279573 from 64,897,891 compressed bytes. The reader emits 228,384 rows or nine summaries." loading="lazy" />
  </a>
  <figcaption>Both queries read the same nine measurement chunks over local HTTP. The number of rows came from separate scan profiles.</figcaption>
</figure>

The ordinary query passed all 228,384 rows to DuckDB. The experimental reader passed nine summaries. Both gave me **0.279573 m³/m³**.

On local copies of the original data, the first query went from **944 ms to 87 ms**. I also ran the two queries against a web server on the same machine so I could see exactly what they requested. Both fetched the same nine chunks, down to the last byte.

I’d spent the better part of the previous experiment working out how to read less data. Here I’d made the calculation roughly eleven times as fast without changing how a single measurement was stored.

One small but important detail. I’d changed datasets and software versions by this point. It would be very convenient to draw a line from 785 milliseconds to 87, but I’d be comparing two different experiments.

## Am I getting rid of Xarray?

No. In another test I wanted a result for **each pixel** through time. A memory-aware Dask setup finished in about 10 seconds. An earlier DuckDB reader took 69.

One of the reasons I started looking into DuckDB was that I’d quite like to spend less time choosing a chunk size for a calculation, running it, running out of memory and choosing another chunk size.

I’ve since spent a considerable amount of time thinking about how to divide up large arrays.

For the calculations I tested, I could leave the computational chunk size out of my SQL. I still had to ask for the faster calculation explicitly. Typing `AVG` won’t switch it on.

Back in the field example, I needed DuckDB to work out which pixels belonged to each field, calculate weekly averages and match those weeks to the rainfall records. A lovely fast average for the whole season would have been fairly useless.

## Take a look at this wheat field

These are five Mondays from field P03 in my [synthetic growing season](/blog/duckdb-geozarr-1-reading-satellite-archives/). The numbers measure vegetation greenness. I wanted three consecutive weeks below 0.35, with readings for at least 75% of the field’s pixels each week.

**0.236 · 0.236 · missing · 0.237 · 0.237**

Delete the missing week and I’ve got four low readings in a row. Leave it in and the longest run I can establish is two.

I tried dropping the poorly observed weeks across all 16 fields. My query found 12 episodes. Keeping every week on the calendar gave me nine.

I’d spent quite a bit of time working out how many rows I could get rid of.

As it turns out, one of the most useful rows in the whole exercise was the one with no measurement in it.

<details id="the-query-we-ran">
<summary><strong>Try both calculations in SQL</strong></summary>

Follow the [quickstart](https://github.com/DonvanGrobler/duckdb-zarr/blob/8aaa3a183b84f6f5e8e85ced5691a5b5d2abb3ad/research/QUICKSTART.md) and [native reduction example](https://github.com/DonvanGrobler/duckdb-zarr/blob/8aaa3a183b84f6f5e8e85ced5691a5b5d2abb3ad/research/examples/native-reductions/README.md) in my experimental fork. The generated example has 16,384 valid observations and a mean of 11.5625. It doesn’t include the ESA data.

```sql
SELECT count(value), avg(value)
FROM read_zarr('demo.zarr');

SELECT sum(valid_count),
       b5b_sum(partial_exact) / nullif(sum(valid_count), 0)
FROM read_zarr_reduce_b5b('demo.zarr');
```

The second query asks for summaries explicitly. To keep only values above a threshold, I’d use the ordinary reader. Once I have a sum and a count, it’s too late to filter individual observations.

</details>

<details>
<summary><strong>Timings, precision and the Xarray comparison</strong></summary>

The 71 and 785 ms figures are warm local medians from five runs on a synthetic 64-date grid. That test used DuckDB-Zarr v0.2.2 on DuckDB 1.5.6. The separate per-pixel comparison used a 928 MiB synthetic cube over local HTTP and a 320 MiB configuration. I didn’t enforce identical process memory limits.

For ESA I used DuckDB 2.0.1, two threads, five shuffled blocks and byte-for-byte copies of the publisher’s Zarr chunks. The first-query medians exclude engine loading. The smaller number is 86.51 ms before rounding. I checked request equality separately over loopback HTTP. I can’t assign a precise share of the time saving to row counts alone.

<figure>
  <a href="/images/blog/duckdb-geozarr/soil.svg" title="Open the full-size figure">
    <img src="/images/blog/duckdb-geozarr/soil.svg" width="760" height="383" alt="Local first and repeat times in milliseconds. Dask took 1,743 and 538, SQL 944 and 758, and the reducer 87 and 61." loading="lazy" />
  </a>
  <figcaption>Local median times for the ESA window. Xarray and Dask include opening, slicing and computing with two workers. SQL excludes engine loading.</figcaption>
</figure>

I treated −9999 as missing, applied no extra quality mask and gave each valid cell-day equal weight. The 36 × 52 window spans 43.125° to 51.875° N and 5.125° to 17.875° E. An area-weighted mean would answer a different question.

The early reducer accepted only a restricted set of values. The later one adds finite stored Float32 values exactly within its supported count range, rounds the sum once to Float64 and divides by the valid count. The mean can still round. The largest difference in the numerical checks was one representable step.

</details>

<details>
<summary><strong>Soil moisture data and acknowledgements</strong></summary>

I thank the European Space Agency’s Climate Change Initiative, the Soil Moisture CCI project, the individual sensor and data providers, and the Centre for Environmental Data Analysis (CEDA). I used the archived release below to keep the measurements reproducible.

Dorigo, W., Preimesberger, W., Moesinger, L., Pasik, A., Scanlon, T., Hahn, S., Van der Schalie, R., Van der Vliet, M., De Jeu, R., Kidd, R., Rodriguez-Fernandez, N. and Hirschi, M. (2023). [ESA Soil Moisture Climate Change Initiative (Soil_Moisture_cci), COMBINED product, Version 07.1](https://catalogue.ceda.ac.uk/uuid/c7e974411cfe4cf99cb077f7cb4d75d4/). NERC EDS Centre for Environmental Data Analysis. Cited 22 December 2026. [Version 07.1 collection](https://doi.org/10.5285/ea3eb0714dc6402b905fe9f7ee50dbbc) · [Data terms](https://artefacts.ceda.ac.uk/licences/specific_licences/esacci_soilmoisture_terms_and_conditions.pdf).

For the data record and its methods, see [Gruber et al. (2019)](https://doi.org/10.5194/essd-11-717-2019) and [Dorigo et al. (2017)](https://doi.org/10.1016/j.rse.2017.07.001).

</details>


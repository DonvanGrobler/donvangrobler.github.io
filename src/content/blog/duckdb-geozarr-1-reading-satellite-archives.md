---
title: "How many satellite images does it take to look at one field?"
description: "I thought I was going to compare COGs and GeoZarr. I ended up trying to work out why I had to tell DuckDB where my pixel was twice."
publishedDate: 2026-12-23
updatedDate: 2026-12-24
tags:
  - Earth observation
  - DuckDB
  - GeoZarr
featured: false
draft: false
---

<nav class="series-nav" aria-label="DuckDB and GeoZarr"><strong>DuckDB and GeoZarr · Part 1</strong> <a href="/blog/duckdb-geozarr-2-nine-chunks/">Part 2 · The average</a> <a href="/blog/duckdb-geozarr-3-which-pixels/">Part 3 · The field</a></nav>

I have a fairly good idea of what I’d like to do with 20 TB of satellite data.

Download as little of it as possible.

The thing is, I can already do that.

If you’ve ever downloaded a complete Sentinel product in its familiar SAFE folder structure just to look at a few fields, you’ll probably appreciate the appeal of a Cloud Optimized GeoTIFF (COG). I can open the image, zoom in on my field and fetch the bits I need.

So when I started looking at the [new Sentinel products in Zarr](https://zarr.eopf.copernicus.eu/), I kept coming back to one question.

**If I already have a COG, what do I gain?**

## Leave the map where it is. Move the date.

I’m looking at a wheat field. It’s noticeably less green than the one across the road.

Has it been like that all season?

I haven’t moved the map a single centimetre, but I’ve just changed what I need from the archive. I now want the same little patch of ground on every date I can get my hands on.

With one COG per date, that means visiting a lot of images. Zarr lets me store several dates together in a block called a *chunk*. GeoZarr adds conventions for describing where the grid sits on Earth.

Simply converting each image to Zarr would still leave me with one image per date. What would happen if I actually **put the dates together**?

## So I tried it

I took the same synthetic measurements and stored them three ways. One COG per date, a Zarr array with one date per chunk and another with 16 dates per chunk.

I ran the queries in DuckDB, with the data served over HTTP on the same machine. For one pixel on one date, the COG took about **3 milliseconds**. The Zarr layout grouping 16 dates took about **11**.

So far, a fairly underwhelming argument for changing anything.

<figure>
  <a href="/images/blog/duckdb-geozarr/depth.svg" title="Open the full-size figure">
    <img src="/images/blog/duckdb-geozarr/depth.svg" width="760" height="791" alt="At 64 dates, the point query took 82.83 ms with COG, 45.07 ms with single-date Zarr and 14.14 ms with 16-date Zarr." loading="lazy" />
  </a>
  <figcaption>Same pixel, longer history. The COG reader used DuckDB 1.5.5 and the experimental Zarr reader used 2.0.1. Each bar is the median of five first queries.</figcaption>
</figure>

Ask for the same pixel on all 64 dates and the times were **83 ms for COG and 14 ms for time-grouped Zarr**.

I could have stopped there and written a very tidy blog post about COGs for images and Zarr for time series. Then I zoomed out.

I picked three patches and asked for an average on each of the same 64 dates. Keep an eye on the COG column.

<div class="table-scroll" role="region" aria-label="Time to calculate 64 averages over local HTTP, one per date" tabindex="0">
<table aria-label="Time to calculate 64 averages over local HTTP, one per date">
  <thead><tr><th scope="col">Patch in pixels</th><th scope="col">COG</th><th scope="col">Zarr<br>1 date per chunk</th><th scope="col">Zarr<br>16 dates per chunk</th></tr></thead>
  <tbody>
    <tr><th scope="row" style="background:transparent;border-top:1px solid var(--line);font-weight:500">16 × 16</th><td>81 ms</td><td>53 ms</td><td>18 ms</td></tr>
    <tr><th scope="row" style="background:transparent;border-top:1px solid var(--line);font-weight:500">64 × 64</th><td>189 ms</td><td>252 ms</td><td>89 ms</td></tr>
    <tr><th scope="row" style="background:transparent;border-top:1px solid var(--line);font-weight:500">128 × 128</th><td>92 ms</td><td>289 ms</td><td>296 ms</td></tr>
  </tbody>
</table>
</div>

Why did it take half the time to average four times as many pixels? My 64 × 64 patch straddled four COG tiles per date. The 128 × 128 patch fitted neatly inside one. Where I put the box mattered too.

For that larger patch, the COG was faster again. **92 ms versus 296 ms** for the Zarr layout with 16 dates per chunk.

But hang on. The Zarr query had transferred **about a third less data** over HTTP. Just 4.20 MB compared with 6.29 MB for the COGs.

So where was it spending all that extra time?

One difference caught my eye. The COG reader had a dedicated function for calculating statistics over an area. With Zarr, I was asking the reader to pass DuckDB just over a million individual measurements so it could calculate 64 averages.

That little detail ended up keeping me busy for quite a while. More on that in [part two](/blog/duckdb-geozarr-2-nine-chunks/).

I also had to use different DuckDB versions for the two readers, so I’d be careful about drawing too many conclusions from the stopwatch alone.

The comparison I found most useful was between the two Zarr layouts. Same data, same reader, same DuckDB. Getting the history of one pixel took **64 chunks in one layout and four in the other**. That’s the flexibility I’d want if I were building an archive for people who keep asking about the same place.

## Why did I have to tell DuckDB where my pixel was twice?

You might be wondering how DuckDB got involved.

As soon as I have the history of that field, I’ll want to know what was planted across the road, how much it rained and whether the soil is any different. I can already do that with a combination of tools. I wanted to see how far I could get in one place, using SQL.

DuckDB has extensions for [COGs](https://duckdb.org/community_extensions/extensions/cog) and [Zarr](https://github.com/xqlsystems/duckdb-zarr). The comparison above used an experimental Zarr reader. Getting there involved a small detour.

While testing the original DuckDB-Zarr reader, I ran into something odd. I’d asked for my pixel with a fairly self-explanatory bit of SQL.

```sql
WHERE x = 0 AND y = 0
```

Just over a second for 64 values. I supplied the very same coordinates again, this time as bounds when opening the array.

**About 15 milliseconds.**

I went back to the original query. Wasn’t that what I’d already asked for?

DuckDB knew which rows I wanted. By the time it filtered them, the reader had already fetched the data. So I tried giving the reader a look at those conditions earlier.

<figure>
  <a href="/images/blog/duckdb-geozarr/pruning.svg" title="Open the full-size figure">
    <img src="/images/blog/duckdb-geozarr/pruning.svg" width="760" height="389" alt="The same 64 observations come from 256 value chunks with late filtering or four with early selection." loading="lazy" />
  </a>
  <figcaption>The same 64 answers, with 256 measurement chunks requested in one case and four in the other. The squares are schematic.</figcaption>
</figure>

With that option enabled in my experimental reader, the same SQL filter was enough to fetch four measurement chunks and pass just 64 rows to DuckDB.

It made me wonder how often I’ve blamed a file format for a slow query without checking what the reader actually fetched.

## Back to the other side of the road

I put together a small test with 16 fictional fields and 40 weeks of vegetation observations. I wanted to know the answer in advance so I could tell if the query got it wrong. I put the field boundaries in GeoParquet, rainfall in Parquet, crop and soil information in a table and the satellite measurements in Zarr.

Then I asked which fields had at least three consecutive weeks of low vegetation activity.

<figure>
  <a href="/images/blog/duckdb-geozarr/02-stress-map.svg" title="Open the full-size figure">
    <img src="/images/blog/duckdb-geozarr/02-stress-map.svg" width="384" height="385" alt="A four-by-four grid of parcels. Eight are hatched for persistent low vegetation activity. P03 is unhatched." loading="lazy" />
  </a>
  <figcaption>The eight hatched fields met the rule in this synthetic season. Keep an eye on P03.</figcaption>
</figure>

Eight fields qualified. The three longest runs were in barley fields and lasted eight weeks each.

How much had it rained in each field *during those eight weeks*?

I could use the dates from the first query to add up the rainfall for each field and bring in the soil records, all in DuckDB. I got 24 mm for each of the three. That was the pattern I’d built into the test data. On a real farm, I’d want to know whether the field across the road got the same rain.

That last bit is probably worth more to me than the milliseconds. If I change my mind about what counts as a bad week, I can change the rule in SQL and run it again. I don’t have to go and find the spreadsheet I exported the last time I changed my mind.

Eventually I’d like to ask those follow-up questions in plain English and have a language model write the SQL. I’d still like to see what it wrote.

First, though, I had to deal with the calculation that gave me the most trouble.

[An average.](/blog/duckdb-geozarr-2-nine-chunks/)

<details id="choosing-the-work-for-one-scan">
<summary><strong>Try the SQL on a small example</strong></summary>

The [quickstart](https://github.com/DonvanGrobler/duckdb-zarr/blob/8aaa3a183b84f6f5e8e85ced5691a5b5d2abb3ad/research/QUICKSTART.md) builds my experimental fork on Linux x86-64 with DuckDB 2.0.1. The [example](https://github.com/DonvanGrobler/duckdb-zarr/blob/8aaa3a183b84f6f5e8e85ced5691a5b5d2abb3ad/research/examples/basic-selection/README.md) uses 16 dates so you can try it quickly.

```sql
SELECT t, value
FROM read_zarr_experimental('demo.zarr', pruning := 'cell')
WHERE x = 4 AND y = 8
ORDER BY t;
```

Try changing `cell` to `chunk` or `off`. The latter is the default. DuckDB keeps the original filter in all three cases. The community extension is a different build.

Here’s the [parcel workflow](https://github.com/DonvanGrobler/duckdb-zarr/blob/8aaa3a183b84f6f5e8e85ced5691a5b5d2abb3ad/research/examples/agricultural-analytics/workflow.sql) if you’d prefer to play with the fields.

</details>

<details>
<summary><strong>What I measured</strong></summary>

The 20 TB archive is the question I had in mind. I ran the tests on a synthetic 64 × 256 × 256 array. SAFE is background here. I benchmarked COG and Zarr. The [EOPF format discussion](https://discourse.eopf.copernicus.eu/t/why-zarr-for-eopf/509) and [Development Seed’s case studies for CNES](https://guide.cloudnativegeo.org/decision-framework/case-studies.html) helped me separate the structure of a satellite product from the way a collection is arranged for analysis.

For the format comparison I used DuckDB-COG 0.3.0 on DuckDB 1.5.5 and an optimised experimental Zarr reader on 2.0.1. I used the COG reader’s zonal statistics function for areas and DuckDB’s average over Zarr rows. Times are first-query medians across five runs with an HTTP server on the same machine. The two uncompressed Zarr layouts had the same number of values per chunk.

<figure>
  <a href="/images/blog/duckdb-geozarr/layout.svg" title="Open the full-size figure">
    <img src="/images/blog/duckdb-geozarr/layout.svg" width="760" height="403" alt="A 64-date time series passes through 64 single-date chunks or four chunks containing 16 dates each." loading="lazy" />
  </a>
  <figcaption>Same 64 observations. Each chunk holds 16,384 values, but the second layout groups 16 dates together.</figcaption>
</figure>

The separate test of the original Zarr reader took 1,158 ms with an ordinary filter and 14.77 ms with explicit bounds over local HTTP. The later experimental reader on unmodified DuckDB 2.0.1 requested 256 measurement chunks with early selection off and four with it on. On local files it took 4.46 ms with early selection and 4.56 ms with manual bounds. I’m quite happy to call that a tie and do less typing.

The field demonstration used stored projected coordinates and the spatial extension. I supplied the dates and rectangular search limits. DuckDB checked the actual field boundaries afterwards. A week counted when mean NDVI was below 0.35 with at least 75% valid coverage. Three consecutive qualifying weeks made an episode. I chose those rules to test the software.

</details>


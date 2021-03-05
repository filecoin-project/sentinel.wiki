## Table of Contents
- [Block Height expected Now (v0.3.2+)](#block-height-expected-now-v032)
- [Heaviest Chain omitting orphaned blocks and forks (v0.3.2+)](#heaviest-chain-omitting-orphaned-blocks-and-forks-v032)
- [Parent Base Fee of last 100 blocks (v0.3.2+)](#parent-base-fee-of-last-100-blocks-v032)
- [Gas Exhausted Percentage per Height (v0.3.2+)](#gas-exhausted-percentage-per-height-v032)
- [Gas Outputs over Time (v0.4+)](#gas-outputs-over-time-v04)
- [Heights with Multiple Parent State Roots (v0.3.2+)](#heights-w-multiple-parent-state-roots-v032)
- [Min/Max/Avg Messages Sizes per Height (v0.3.2+)](#minmaxavg-messages-sizes-per-height-v032)
- [Histogram of Blocks per Tipset (v0.3.2+)](#histogram-of-blocks-per-tipset-v032)
- [Histogram of WinCounts per Tipset (v0.3.2+)](#histogram-of-wincounts-per-tipset-v032)
- [Last Raw/QA Power per Miner per Month (v0.4+)](#last-rawqa-power-per-miner-per-month-v04)
- [Heatmap of Lotus Block Validation durations (v0.4+)](#heatmap-of-lotus-block-validation-durations-v04)

## Block Height Expected Now (v0.3.2+)
```sql
SELECT ((EXTRACT(EPOCH FROM now())::INTEGER - block_headers.timestamp) / 30)::INTEGER
FROM block_headers
WHERE block_headers.height = 0
LIMIT 1;
```

## Heaviest Chain omitting orphaned blocks and forks (v0.3.2+)

Requires that the full chain has been indexed (via Visor's Historical indexer). If there are gaps, this recursive walk will stop at the first break in the chain walking backward from chainhead. You can verify the full state of this view by changing your `select * ...` at the end to be `select min(height), max(height) ...`.

Note: This query is expensive and will (soon) be provided as a proper view so as to make queries against it a little easier and cheaper.
```sql
-- build up heaviest chain starting from head and walk backward (expensive)
WITH RECURSIVE heaviest_chain AS (
	SELECT
		b.cid,
		b.height,
		b.miner,
		b.timestamp,
		b.parent_state_root,
		b.win_count
	FROM block_headers b
        -- This selects the latest head as the largest height and parent_weight (order by height desc, parent_weight desc)
	WHERE b.parent_state_root = (select parent_state_root from block_headers order by height desc, parent_weight desc limit 1)
	UNION
	SELECT
		p.cid,
		p.height,
		p.miner,
		p.timestamp,
		p.parent_state_root,
		p.win_count
	FROM block_headers p
	INNER JOIN block_parents pb ON p.cid = pb.parent
	INNER JOIN heaviest_chain c ON c.cid = pb.block 
-- here you can join or perform additional queries on top of this temporary table
) select * from heaviest_chain limit 1;
```

## Parent Base Fee of last 100 Blocks (v0.3.2+)
```sql
SELECT
	height,
	max(parent_base_fee) AS "parent_base_fee"
FROM block_headers
GROUP BY 1
ORDER BY 1 DESC
LIMIT 100;
```

## Gas Exhausted Percentage per Height (v0.3.2+)
Messages with `exit_code = 7` indicate when gas has been exhausted and the message could not be applied.

```sql
WITH gas_exhausted AS (
	SELECT
		state_heights.height,
		count(receipts.exit_code) FILTER (WHERE receipts.exit_code = 7) AS failed,
		count(receipts.exit_code) AS total,
		(count(receipts.exit_code) FILTER (WHERE receipts.exit_code = 7)::FLOAT / count(receipts.exit_code)::FLOAT) AS percent
	FROM receipts
	LEFT JOIN state_heights
	ON receipts.state_root = state_heights.parentstateroot
	GROUP BY 1
	ORDER BY 1 DESC
)
SELECT *
FROM gas_exhausted
WHERE
	failed > 0;
```

## Gas Outputs over Time (v0.4+)
Gas Outputs for all messages included and executed in a block.

```sql
SELECT
	to_timestamp("b"."timestamp") AS "time",
	sum(m.gas_burned::numeric) as "gas_burned",
	sum(m.base_fee_burn::numeric) as "base_fee_burned",
	sum(m.over_estimation_burn::numeric) as "over_estimation_burned",
	sum(m.gas_refund::numeric) as "gas_refunded",
	sum(m.refund::numeric) as "refunded"
FROM "derived_gas_outputs" m
JOIN "block_messages" bm ON m.cid = bm.message
JOIN "block_headers" b ON bm.block = b.cid
-- WHERE
--    b.timestamp between FROM_UNIX_EPOCH and TO_UNIX_EPOCH
GROUP BY 1
ORDER BY 1
-- limit 100
;
```

## Heights w Multiple Parent State Roots (v0.3.2+)
Indicative of a reorg which was processed at these heights.
```sql
WITH height_counts AS (
	SELECT
		b.height,
		b.parent_state_root,
		count(*)
	FROM block_headers b
	GROUP BY 1,2
), height_forks AS (
	SELECT
		hc.height,
		count(hc.parent_state_root) AS state_roots_at_this_height
	FROM height_counts hc
	GROUP BY 1
)
SELECT
	b.height,
	b.parent_state_root
FROM height_forks hf
LEFT JOIN block_headers b ON hf.height = b.height
WHERE hf.state_roots_at_this_height > 1
GROUP BY 1, 2
ORDER BY 1 DESC
```

## Min/Max/Avg Messages Sizes per Height (v0.3.2+)
```sql
WITH message_sizes AS (
	SELECT 
		b.height,
		m.size_bytes AS "message_bytes"
	FROM "messages" m
	JOIN "block_messages" bm ON m.cid = bm.message
	JOIN "block_headers" b ON b.cid = bm.block
)
SELECT
  height,
  min(message_bytes) AS "Minimum",
  avg(message_bytes) AS "Average",
  max(message_bytes) AS "Maximum"
FROM "message_sizes"
GROUP BY 1 
ORDER BY 1 desc;
```

## Histogram of Blocks per Tipset (v0.3.2+)
```sql
WITH counts AS (
	SELECT
		height,
		count(*)
	FROM
		block_headers
	GROUP BY
		1
)
SELECT
	histogram (count,
		1,
		19,
		20)
FROM
	counts;
```
Result example:
`{0,224,476,693,718,621,454,241,125,60,0,28,7,2,2,0,0,0,0,0,0,0}`

This query and result is not very intuitive. This result indicates each bucket starting from values below the minimum (`1`), then all buckets between minimum (`1`) and maximum (`19`) inclusive in steps (`20`) number of buckets. So this result shows the 0th index containing the value `0` indicating there are no tipsets with zero block (you can't count the absence of blocks and we don't indicate a zero amount for null rounds). Then, each index after should represent the next bucket, up to the last value which indicates all values which are above the maxiumum. So 476 tipsets had 2 blocks in it, because the 2nd index (which is the bucket for all counts that had 2 blocks in the tipset) in the result shows the value `476`.

## Histogram of WinCounts per Tipset (v0.3.2+)
```sql
WITH tipset_counts AS (
	select
		height,
		sum(win_count)
	FROM block_headers
	group by 1
	order by 1
)
select histogram(sum, 1, 20, 19) from tipset_counts;
```
Result example:
`{1,14501,23119,29109,28899,24009,17108,10368,5682,2641,1229,517,187,59,21,8,3,1,1,0,0}`

0th index is all tipsets with 0 wincount (genesis). The nth index represents n WinCounts found.

### Insight on Wincount Analysis
`block_headers` tracks `win_count` of each block found by the nodewhich Visor is following. For example, if you wanted to see which heights had `win_count`s less than or equal to 3 (limited to 100 heights, just to make the query a little cheaper to return):

```sql
select height, sum(win_count) as "sum_count" from block_headers group by height order by height desc limit 100;
```

Which will give you win_counts per height, then you could filter on sum. If you want to do it all in SQL, you could use CTEs (which are temporary tables that can be further queried (as you can't apply filters on aggregates,like sum, directly)):
```sql
with sum_counts as (select height, sum(win_count) as "sum_count" from block_headers group by height order by height desc limit 100)
select * from sum_counts where sum_count <= 3;
```

### Last Raw/QA Power per Miner per Month (v0.4+)

```sql
with
--  height converted for parsed_times
p as (
	select to_timestamp(height_to_unix(height)) as t, height, miner_id
	from power_actor_claims
), 
-- get latest height reported within each month per miner
l as (
	select 
		max(height) as height,
		extract('year' from p.t) as year, 
		extract('month' from p.t) as month,
		p.miner_id
	from p
	group by 2, 3, 4
)
-- join latest heights per miner to get sorted powers
select 
	year,
	month,
	miner_id,
	raw_byte_power::numeric as raw_bytes,
	pg_size_pretty(raw_byte_power::numeric) as raw_bytes_pretty,
	quality_adj_power::numeric as qa_bytes,
	pg_size_pretty(quality_adj_power::numeric) as qa_bytes_pretty,
	height,
	state_root
from l
join power_actor_claims using (height, miner_id)
order by 1, 2, 4 desc, 6 desc
;
```

<details>
<summary>Example result:</summary>

```
year,month,miner_id,raw_bytes,raw_bytes_pretty,qa_bytes,qa_bytes_pretty,height,state_root
2020,10,f02770,49717957302943744,45218 TB,49717957302943744,45218 TB,196067,bafy2bzacecxdxrbsexwwjcqj3r2yckeqbb4s7w25dq4dvalip75tmwvrh6q5s
2020,10,f01248,49644186944667648,45151 TB,49644186944667648,45151 TB,193881,bafy2bzacedqxmwqf3zx5etnlose6ivbvxfvvgczlnsgchtf7ifsv4cwr6azcy
2020,10,f01782,30485437348839424,27726 TB,30485437348839424,27726 TB,196045,bafy2bzaceba3zaqde33qc4z3yrmgsmts3evqhbff25htfgnhl2ho4oniiei54
2020,10,f09037,26996996191551488,24554 TB,26996996191551488,24554 TB,196057,bafy2bzacedhmyd4t5mm4gx4ovdt6puuvatv5fu3etqqpkvfeng2scnbmkxm7w
2020,10,f01235,22958661781422080,20881 TB,22958661781422080,20881 TB,195933,bafy2bzaceaynche2vu425ypllnlmciw3fcl72jbla7k742n3lzejpmk3xbova
2020,10,f02775,22775421296705536,20714 TB,22775421296705536,20714 TB,138721,bafy2bzaceam6x2tytn5hskbb6pfnodweeda6t4u5mmztw7mstilfboongkhlw
```

</details>


## Heatmap of Lotus Block Validation durations (v0.4+)

Suitable format for rendering as a heatnmap within Grafana. Magnitudes indicate count of new events in each bucket over the past time interval.

```sql
SELECT
  "time",
  "20" - LAG("20") OVER (ORDER BY "time") AS "20",
  "25" - LAG("25") OVER (ORDER BY "time") - ("20" - LAG("20") OVER (ORDER BY "time")) AS "25",
  "30" - LAG("30") OVER (ORDER BY "time") - ("25" - LAG("25") OVER (ORDER BY "time")) AS "30",
  "40" - LAG("40") OVER (ORDER BY "time") - ("30" - LAG("30") OVER (ORDER BY "time")) AS "40",
  "50" - LAG("50") OVER (ORDER BY "time") - ("40" - LAG("40") OVER (ORDER BY "time")) AS "50",
  "65" - LAG("65") OVER (ORDER BY "time") - ("50" - LAG("50") OVER (ORDER BY "time")) AS "65",
  "80" - LAG("80") OVER (ORDER BY "time") - ("65" - LAG("65") OVER (ORDER BY "time")) AS "80",
  "100" - LAG("100") OVER (ORDER BY "time") - ("80" - LAG("80") OVER (ORDER BY "time")) AS "100",
  "130" - LAG("130") OVER (ORDER BY "time") - ("100" - LAG("100") OVER (ORDER BY "time")) AS "130",
  "160" - LAG("160") OVER (ORDER BY "time") - ("130" - LAG("130") OVER (ORDER BY "time")) AS "160",
  "200" - LAG("200") OVER (ORDER BY "time") - ("160" - LAG("160") OVER (ORDER BY "time")) AS "200",
  "250" - LAG("250") OVER (ORDER BY "time") - ("200" - LAG("200") OVER (ORDER BY "time")) AS "250",
  "300" - LAG("300") OVER (ORDER BY "time") - ("250" - LAG("250") OVER (ORDER BY "time")) AS "300",
  "400" - LAG("400") OVER (ORDER BY "time") - ("300" - LAG("300") OVER (ORDER BY "time")) AS "400",
  "500" - LAG("500") OVER (ORDER BY "time") - ("400" - LAG("400") OVER (ORDER BY "time")) AS "500",
  "650" - LAG("650") OVER (ORDER BY "time") - ("500" - LAG("500") OVER (ORDER BY "time")) AS "650",
  "800" - LAG("800") OVER (ORDER BY "time") - ("650" - LAG("650") OVER (ORDER BY "time")) AS "800",
  "1000" - LAG("1000") OVER (ORDER BY "time") - ("800" - LAG("800") OVER (ORDER BY "time")) AS "1000",
  "2000" - LAG("2000") OVER (ORDER BY "time") - ("1000" - LAG("1000") OVER (ORDER BY "time")) AS "2000",
  "5000" - LAG("5000") OVER (ORDER BY "time") - ("2000" - LAG("2000") OVER (ORDER BY "time")) AS "5000",
  "10000" - LAG("10000") OVER (ORDER BY "time") - ("5000" - LAG("5000") OVER (ORDER BY "time")) AS "10000",
  "20000" - LAG("20000") OVER (ORDER BY "time") - ("10000" - LAG("10000") OVER (ORDER BY "time")) AS "20000",
  "50000" - LAG("50000") OVER (ORDER BY "time") - ("20000" - LAG("20000") OVER (ORDER BY "time")) AS "50000",
  "100000" - LAG("100000") OVER (ORDER BY "time") - ("50000" - LAG("50000") OVER (ORDER BY "time")) AS "100000"
FROM lotus_block_validation_ms
WHERE
  "time" BETWEEN '2021-03-05T19:48:33.954Z' AND '2021-03-05T20:03:33.954Z'
ORDER BY 1
;
```
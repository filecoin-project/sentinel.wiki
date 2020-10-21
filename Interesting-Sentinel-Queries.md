## Block Height Expected Now (v0.3.2+)
```sql
SELECT ((EXTRACT(EPOCH FROM now())::INTEGER - block_headers.timestamp) / 30)::INTEGER
FROM block_headers
WHERE block_headers.height = 0
LIMIT 1;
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

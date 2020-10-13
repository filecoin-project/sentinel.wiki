## Block Height Expected Now
```sql
SELECT ((EXTRACT(EPOCH FROM now())::INTEGER - block_headers.timestamp) / 30)::INTEGER
FROM block_headers
WHERE block_headers.height = 0
LIMIT 1;
```

## Parent Base Fee of last 100 Blocks
```sql
SELECT
	height,
	max(parent_base_fee) AS "parent_base_fee"
FROM block_headers
GROUP BY 1
ORDER BY 1 DESC
LIMIT 100;
```


## Gas Exhausted Percentage per Height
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
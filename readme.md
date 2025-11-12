# 🎯 BigQuery SQL ONLY - Batch Load Procedure

Here's a complete BigQuery SQL stored procedure with `WHILE` loop for batch loading!

---

## 📊 Method 1: Load from Staging Table in Batches

```sql
CREATE OR REPLACE PROCEDURE `project.dataset.batch_load_procedure`(
  source_table STRING,
  target_table STRING,
  batch_size INT64
)
BEGIN
  DECLARE total_rows INT64;
  DECLARE processed_rows INT64 DEFAULT 0;
  DECLARE batch_number INT64 DEFAULT 1;
  DECLARE rows_inserted INT64;
  
  -- Get total rows to process
  EXECUTE IMMEDIATE FORMAT(
    'SELECT COUNT(*) FROM `%s`',
    source_table
  ) INTO total_rows;
  
  -- Log start
  SELECT FORMAT('Starting batch load: %d total rows', total_rows) as status;
  
  -- While loop for batch processing
  WHILE processed_rows < total_rows DO
    
    -- Insert batch into target table
    EXECUTE IMMEDIATE FORMAT('''
      INSERT INTO `%s`
      SELECT * FROM `%s`
      LIMIT %d OFFSET %d
    ''', 
      target_table,
      source_table,
      batch_size,
      processed_rows
    );
    
    -- Get rows inserted in this batch
    SET rows_inserted = @@row_count;
    
    -- Log progress
    SELECT FORMAT('Batch %d: Inserted %d rows (Total: %d/%d)', 
                  batch_number, 
                  rows_inserted, 
                  processed_rows + rows_inserted, 
                  total_rows) as status;
    
    -- Update counters
    SET processed_rows = processed_rows + rows_inserted;
    SET batch_number = batch_number + 1;
    
    -- Exit if no more rows
    IF rows_inserted = 0 THEN
      LEAVE;
    END IF;
    
  END WHILE;
  
  -- Final log
  SELECT FORMAT('✅ Batch load complete! Processed %d rows in %d batches', 
                processed_rows, 
                batch_number - 1) as status;
END;
```

### **Usage:**
```sql
CALL `project.dataset.batch_load_procedure`(
  'project.dataset.staging_table',
  'project.dataset.target_table',
  10000  -- batch size
);
```

---

## 📊 Method 2: Load with Row Number Partitioning

```sql
CREATE OR REPLACE PROCEDURE `project.dataset.batch_load_with_row_number`(
  source_table STRING,
  target_table STRING,
  batch_size INT64
)
BEGIN
  DECLARE max_batch INT64;
  DECLARE current_batch INT64 DEFAULT 1;
  
  -- Create temp table with row numbers
  EXECUTE IMMEDIATE FORMAT('''
    CREATE OR REPLACE TEMP TABLE temp_source AS
    SELECT 
      *,
      CAST(CEILING(ROW_NUMBER() OVER() / %d) AS INT64) as batch_id
    FROM `%s`
  ''', batch_size, source_table);
  
  -- Get max batch number
  SET max_batch = (SELECT MAX(batch_id) FROM temp_source);
  
  SELECT FORMAT('Total batches to process: %d', max_batch) as status;
  
  -- Process each batch
  WHILE current_batch <= max_batch DO
    
    -- Insert current batch
    EXECUTE IMMEDIATE FORMAT('''
      INSERT INTO `%s`
      SELECT * EXCEPT(batch_id)
      FROM temp_source
      WHERE batch_id = %d
    ''', target_table, current_batch);
    
    -- Log progress
    SELECT FORMAT('✅ Batch %d/%d completed (%d rows)', 
                  current_batch, 
                  max_batch,
                  @@row_count) as status;
    
    SET current_batch = current_batch + 1;
    
  END WHILE;
  
  SELECT '✅ All batches loaded successfully!' as status;
END;
```

---

## 📊 Method 3: Load with Date/Time Partitioning

```sql
CREATE OR REPLACE PROCEDURE `project.dataset.batch_load_by_date`(
  source_table STRING,
  target_table STRING,
  date_column STRING,
  start_date DATE,
  end_date DATE
)
BEGIN
  DECLARE current_date DATE;
  DECLARE day_count INT64 DEFAULT 0;
  
  SET current_date = start_date;
  
  -- Loop through each date
  WHILE current_date <= end_date DO
    
    -- Insert data for current date
    EXECUTE IMMEDIATE FORMAT('''
      INSERT INTO `%s`
      SELECT * 
      FROM `%s`
      WHERE DATE(%s) = '%s'
    ''', 
      target_table,
      source_table,
      date_column,
      FORMAT_DATE('%Y-%m-%d', current_date)
    );
    
    -- Log progress
    SELECT FORMAT('Date %s: Loaded %d rows', 
                  FORMAT_DATE('%Y-%m-%d', current_date),
                  @@row_count) as status;
    
    -- Move to next date
    SET current_date = DATE_ADD(current_date, INTERVAL 1 DAY);
    SET day_count = day_count + 1;
    
  END WHILE;
  
  SELECT FORMAT('✅ Loaded %d days of data', day_count) as status;
END;
```

### **Usage:**
```sql
CALL `project.dataset.batch_load_by_date`(
  'project.dataset.source_table',
  'project.dataset.target_table',
  'created_at',
  '2024-01-01',
  '2024-12-31'
);
```

---

## 📊 Method 4: Load from External Source (GCS) in Batches

```sql
CREATE OR REPLACE PROCEDURE `project.dataset.batch_load_from_gcs`(
  gcs_uri_pattern STRING,  -- e.g., 'gs://bucket/data_*.csv'
  target_table STRING,
  file_format STRING  -- 'CSV', 'JSON', 'PARQUET'
)
BEGIN
  DECLARE file_list ARRAY<STRING>;
  DECLARE current_file STRING;
  DECLARE file_index INT64 DEFAULT 0;
  DECLARE total_files INT64;
  
  -- Get list of files (you'd need to provide this)
  -- This is a simplified example - in practice, you'd list GCS files
  SET file_list = [
    'gs://bucket/data_001.csv',
    'gs://bucket/data_002.csv',
    'gs://bucket/data_003.csv'
  ];
  
  SET total_files = ARRAY_LENGTH(file_list);
  
  -- Process each file
  WHILE file_index < total_files DO
    
    SET current_file = file_list[OFFSET(file_index)];
    
    -- Load from external source
    EXECUTE IMMEDIATE FORMAT('''
      LOAD DATA INTO `%s`
      FROM FILES (
        format = '%s',
        uris = ['%s']
      )
    ''', 
      target_table,
      file_format,
      current_file
    );
    
    SELECT FORMAT('File %d/%d loaded: %s (%d rows)', 
                  file_index + 1,
                  total_files,
                  current_file,
                  @@row_count) as status;
    
    SET file_index = file_index + 1;
    
  END WHILE;
  
  SELECT '✅ All files loaded!' as status;
END;
```

---

## 📊 Method 5: Batch Load with Error Handling & Retry

```sql
CREATE OR REPLACE PROCEDURE `project.dataset.batch_load_with_retry`(
  source_table STRING,
  target_table STRING,
  batch_size INT64,
  max_retries INT64
)
BEGIN
  DECLARE total_rows INT64;
  DECLARE processed_rows INT64 DEFAULT 0;
  DECLARE batch_number INT64 DEFAULT 1;
  DECLARE retry_count INT64;
  DECLARE success BOOL;
  
  -- Get total rows
  EXECUTE IMMEDIATE FORMAT('SELECT COUNT(*) FROM `%s`', source_table) 
    INTO total_rows;
  
  -- Process batches
  WHILE processed_rows < total_rows DO
    
    SET retry_count = 0;
    SET success = FALSE;
    
    -- Retry loop for current batch
    WHILE retry_count < max_retries AND NOT success DO
      
      BEGIN
        -- Try to insert batch
        EXECUTE IMMEDIATE FORMAT('''
          INSERT INTO `%s`
          SELECT * FROM `%s`
          LIMIT %d OFFSET %d
        ''', 
          target_table,
          source_table,
          batch_size,
          processed_rows
        );
        
        SET success = TRUE;
        
        SELECT FORMAT('✅ Batch %d succeeded (rows %d-%d)', 
                      batch_number,
                      processed_rows,
                      processed_rows + @@row_count) as status;
        
        SET processed_rows = processed_rows + @@row_count;
        
      EXCEPTION WHEN ERROR THEN
        SET retry_count = retry_count + 1;
        
        SELECT FORMAT('⚠️ Batch %d failed, retry %d/%d', 
                      batch_number,
                      retry_count,
                      max_retries) as status;
        
        IF retry_count >= max_retries THEN
          SELECT FORMAT('❌ Batch %d failed after %d retries, skipping', 
                        batch_number,
                        max_retries) as status;
          -- Skip this batch
          SET processed_rows = processed_rows + batch_size;
          SET success = TRUE;  -- Exit retry loop
        END IF;
      END;
      
    END WHILE;
    
    SET batch_number = batch_number + 1;
    
  END WHILE;
  
  SELECT FORMAT('✅ Load complete! Processed %d batches', batch_number - 1) as status;
END;
```

### **Usage:**
```sql
CALL `project.dataset.batch_load_with_retry`(
  'project.dataset.staging_table',
  'project.dataset.target_table',
  5000,   -- batch size
  3       -- max retries per batch
);
```

---

## 📊 Method 6: Simple Batch Insert with Progress Tracking

```sql
CREATE OR REPLACE PROCEDURE `project.dataset.simple_batch_load`()
BEGIN
  DECLARE offset_value INT64 DEFAULT 0;
  DECLARE batch_size INT64 DEFAULT 10000;
  DECLARE rows_processed INT64;
  DECLARE total_processed INT64 DEFAULT 0;
  
  -- Loop until no more rows
  LOOP
    
    -- Insert batch
    INSERT INTO `project.dataset.target_table`
    SELECT * 
    FROM `project.dataset.source_table`
    LIMIT batch_size 
    OFFSET offset_value;
    
    -- Check how many rows were inserted
    SET rows_processed = @@row_count;
    SET total_processed = total_processed + rows_processed;
    
    -- Log progress
    SELECT FORMAT('Processed %d rows (Total: %d)', 
                  rows_processed, 
                  total_processed) as status;
    
    -- Exit if no more rows
    IF rows_processed = 0 THEN
      LEAVE;
    END IF;
    
    -- Move to next batch
    SET offset_value = offset_value + batch_size;
    
  END LOOP;
  
  SELECT FORMAT('✅ Complete! Total rows: %d', total_processed) as status;
END;
```

---

## 🎯 Complete Example with Logging Table

```sql
-- Create log table
CREATE TABLE IF NOT EXISTS `project.dataset.batch_load_log` (
  load_id STRING,
  batch_number INT64,
  start_time TIMESTAMP,
  end_time TIMESTAMP,
  rows_processed INT64,
  status STRING,
  error_message STRING
);

-- Procedure with logging
CREATE OR REPLACE PROCEDURE `project.dataset.batch_load_with_logging`(
  load_id STRING,
  source_table STRING,
  target_table STRING,
  batch_size INT64
)
BEGIN
  DECLARE total_rows INT64;
  DECLARE processed_rows INT64 DEFAULT 0;
  DECLARE batch_number INT64 DEFAULT 1;
  DECLARE batch_start TIMESTAMP;
  DECLARE batch_end TIMESTAMP;
  DECLARE rows_in_batch INT64;
  
  -- Get total rows
  EXECUTE IMMEDIATE FORMAT('SELECT COUNT(*) FROM `%s`', source_table) 
    INTO total_rows;
  
  -- Main loop
  WHILE processed_rows < total_rows DO
    
    SET batch_start = CURRENT_TIMESTAMP();
    
    BEGIN
      -- Insert batch
      EXECUTE IMMEDIATE FORMAT('''
        INSERT INTO `%s`
        SELECT * FROM `%s`
        LIMIT %d OFFSET %d
      ''', 
        target_table,
        source_table,
        batch_size,
        processed_rows
      );
      
      SET rows_in_batch = @@row_count;
      SET batch_end = CURRENT_TIMESTAMP();
      
      -- Log success
      INSERT INTO `project.dataset.batch_load_log` VALUES (
        load_id,
        batch_number,
        batch_start,
        batch_end,
        rows_in_batch,
        'SUCCESS',
        NULL
      );
      
      SET processed_rows = processed_rows + rows_in_batch;
      
    EXCEPTION WHEN ERROR THEN
      SET batch_end = CURRENT_TIMESTAMP();
      
      -- Log error
      INSERT INTO `project.dataset.batch_load_log` VALUES (
        load_id,
        batch_number,
        batch_start,
        batch_end,
        0,
        'FAILED',
        @@error.message
      );
      
      -- Continue to next batch
      SET processed_rows = processed_rows + batch_size;
    END;
    
    SET batch_number = batch_number + 1;
    
  END WHILE;
  
  SELECT FORMAT('Load %s complete: %d batches processed', 
                load_id, 
                batch_number - 1) as status;
END;
```

### **Usage:**
```sql
CALL `project.dataset.batch_load_with_logging`(
  'LOAD_20241112_001',
  'project.dataset.staging_table',
  'project.dataset.target_table',
  10000
);

-- Check logs
SELECT * FROM `project.dataset.batch_load_log`
WHERE load_id = 'LOAD_20241112_001'
ORDER BY batch_number;
```

---

## 🎯 Key Points

1. **`WHILE` loop** - Main iteration mechanism
2. **`@@row_count`** - Gets rows affected by last statement
3. **`EXECUTE IMMEDIATE`** - Dynamic SQL execution
4. **`FORMAT()`** - String formatting for dynamic queries
5. **`EXCEPTION WHEN ERROR`** - Error handling
6. **`LEAVE`** - Exit loop early

---

## 💡 Which Method to Use?

| Use Case | Method |
|----------|--------|
| Simple batch load | Method 1 or 6 |
| Better performance | Method 2 (row numbers) |
| Date-partitioned data | Method 3 |
| Loading from GCS | Method 4 |
| Need reliability | Method 5 (with retry) |
| Production use | Method 6 (with logging) |

---

**Which scenario fits your need?** Let me know and I can customize it further! 🚀

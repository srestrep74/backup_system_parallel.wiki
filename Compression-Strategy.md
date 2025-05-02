# Adaptive Parallel ZIP Compression System

## Overview

This system provides high-performance parallel ZIP compression with adaptive strategies for different workloads. It combines:

1. Parallel file discovery
2. Adaptive compression methods (direct or chunked)
3. Progress tracking
4. Memory-efficient processing

## Key Features

- **Intelligent Method Selection**: Automatically chooses between direct and chunked compression
- **Parallel Processing**: Leverages Dask for efficient multi-core utilization
- **Secure Encryption**: Optional password protection with AES-256
- **Memory Management**: Processes large filesets without excessive memory usage
- **Progress Visualization**: Built-in progress bars for all operations

## System Architecture

```
├── file_handler.py        # Parallel file discovery
├── compression.py         # Core compression logic
├── main.py                # CLI interface
└── README.md              # Documentation
```

## File Discovery (`file_handler.py`)

### Methods

1. **Sequential Scanning**:
   ```python
   @staticmethod
   def find_files(directories)
   ```
   - Simple recursive directory walk
   - Good for small directory structures

2. **Parallel Scanning**:
   ```python
   @staticmethod
   def find_files_parallel(directories, max_workers=None)
   ```
   - Uses Dask for parallel directory traversal
   - Automatically determines optimal worker count
   - Handles errors gracefully

## Compression Engine (`compression.py`)

### Compression Strategies

1. **Direct Compression**:
   - Used for smaller filesets (<500 files by default)
   - Parallel file reading with sequential ZIP writing
   - Memory-efficient batch processing

2. **Chunked Compression**:
   - Used for larger filesets
   - Parallel compression of file chunks
   - Parallel merging of temporary ZIPs
   - Adaptive chunk sizing based on workload

### Configuration Options

```python
def __init__(self, compression_level=6, chunk_size=1000, min_files_for_chunking=500):
```
- `compression_level`: 0-9 (higher = better compression but slower)
- `chunk_size`: Target files per chunk
- `min_files_for_chunking`: Threshold for method selection

## CLI Interface (`main.py`)

### Usage

```bash
python main.py folder1 folder2 [options]
```

### Options

| Option          | Description                          | Default                     |
|-----------------|--------------------------------------|----------------------------|
| `-o/--output`   | Output ZIP filename                  | backup_YYYYMMDD_HHMMSS.zip |
| `-p/--password` | Encryption password                  | None                       |
| `-w/--workers`  | Number of parallel workers           | CPU count - 1              |
| `-c/--chunk-size` | Files per compression chunk        | 1000                       |

### Example

```bash
python main.py /data /backups -o archive.zip -p secure123 -w 8 -c 2000
```

## Advanced Features

### Adaptive Chunk Sizing

```python
adaptive_chunk_size = min(self.chunk_size, max(100, len(file_pairs) // (n_workers * 2)))
```

- Dynamically adjusts based on:
  - Number of files
  - Available workers
  - Configured limits

### Memory Management

1. **Batch Processing**:
   ```python
   for i in range(0, len(file_pairs), chunk_size):
       chunk = file_pairs[i:i+chunk_size]
       # Process batch...
   ```

2. **Temporary File Cleanup**:
   ```python
   finally:
       if self.temp_dir and os.path.exists(self.temp_dir):
           shutil.rmtree(self.temp_dir)
   ```

### Error Handling

- Graceful handling of:
  - File access errors
  - Permission issues
  - Corrupt files
  - Memory constraints

## Performance Optimization

### Worker Allocation

```python
n_workers = min(16, max(1, multiprocessing.cpu_count() - 1))
```

- Automatically scales with available CPUs
- Configurable upper limit
- Leaves one core free for system stability

### Parallel Patterns

1. **Map-Reduce**:
   ```python
   bag.map(process).filter(validate).compute()
   ```

2. **Batch Processing**:
   ```python
   for batch in chunks_of(items, batch_size):
       process_batch(batch)
   ```

3. **Pipeline Parallelism**:
   - Overlapping I/O and compression

## Security Features

- AES-256 encryption via pyzipper
- Secure password handling
- Clean temp file removal
- No password logging

### Parallelization Techniques with Dask

1. **Bag Creation and Partitioning**:
   ```python
   bag = db.from_sequence(data, npartitions=n_workers)
   ```

2. **Map-Filter-Compute Pattern**:
   ```python
   result = bag.map(process_function).filter(filter_function).compute()
   ```

3. **Distributed Computing**:
   ```python
   cluster = LocalCluster(n_workers=n_workers, threads_per_worker=1)
   client = Client(cluster)
   ```

4. **Progress Visualization**:
   ```python
   with ProgressBar():
       result = bag.map(function).compute()
   ```

## Performance Optimization

### Adaptive Optimizations

1. **Adaptive chunk sizing**:
   ```python
   adaptive_chunk_size = min(self.chunk_size, max(100, len(file_pairs) // (n_workers * 2)))
   ```

2. **Batch processing for memory control**:
   ```python
   batch_size = max(1, len(chunk_files) // n_workers)
   ```

3. **Dynamic worker allocation**:
   ```python
   n_workers = min(16, max(1, multiprocessing.cpu_count() - 1))
   ```

## When to Use Each Method

- **Direct Compression**: Best for smaller sets of files (< 500) where the overhead of creating temporary files would outweigh the benefits
- **Chunked Compression**: Best for larger sets of files where memory usage and parallelism become critical factors

This implementation provides optimal performance across a wide range of scenarios, from small backups to multi-million file archives, by leveraging Dask's parallel processing capabilities and adaptive strategies.
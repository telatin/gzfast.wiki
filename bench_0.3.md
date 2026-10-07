# Illumina dataset

## M1 Macbook pro

```
hyperfine "./gzfast -dc $FILE"  "./gzfast -dc -t 1 $FILE" "gzip -dc $FILE" --max-runs 5 --warmup 1 --export-csv bench_$(basename ${FILE%.fastq.gz}).csv
Benchmark 1: ./gzfast -dc tests/datasets/ERR6797445_R1.fastq.gz
  Time (mean ± σ):      9.964 s ±  0.078 s    [User: 9.760 s, System: 0.168 s]
  Range (min … max):    9.885 s … 10.061 s    5 runs
 
Benchmark 2: ./gzfast -dc -t 1 tests/datasets/ERR6797445_R1.fastq.gz
  Time (mean ± σ):     10.275 s ±  0.426 s    [User: 9.802 s, System: 0.206 s]
  Range (min … max):    9.923 s … 10.955 s    5 runs
 
Benchmark 3: gzip -dc tests/datasets/ERR6797445_R1.fastq.gz
  Time (mean ± σ):      5.660 s ±  0.019 s    [User: 4.939 s, System: 0.704 s]
  Range (min … max):    5.642 s …  5.682 s    5 runs
 
Summary
  gzip -dc tests/datasets/ERR6797445_R1.fastq.gz ran
    1.76 ± 0.02 times faster than ./gzfast -dc tests/datasets/ERR6797445_R1.fastq.gz
    1.82 ± 0.08 times faster than ./gzfast -dc -t 1 tests/datasets/ERR6797445_R1.fastq.gz
```

## M2 Ultra Mac Studio

```
hyperfine "./gzfast -dc $FILE"  "./gzfast -dc -t 1 $FILE" "gzip -dc $FILE" --max-runs 5 --warmup 1 --export-csv bench_release_$(basename ${FILE%.fastq.gz}).csv
Benchmark 1: ./gzfast -dc tests/datasets/ERR6797445_R1.fastq.gz
  Time (mean ± σ):      9.304 s ±  0.026 s    [User: 9.043 s, System: 0.216 s]
  Range (min … max):    9.285 s …  9.349 s    5 runs

Benchmark 2: ./gzfast -dc -t 1 tests/datasets/ERR6797445_R1.fastq.gz
  Time (mean ± σ):      9.312 s ±  0.041 s    [User: 9.052 s, System: 0.212 s]
  Range (min … max):    9.281 s …  9.382 s    5 runs

Benchmark 3: gzip -dc tests/datasets/ERR6797445_R1.fastq.gz
  Time (mean ± σ):      5.303 s ±  0.050 s    [User: 4.638 s, System: 0.602 s]
  Range (min … max):    5.241 s …  5.374 s    5 runs

Summary
  gzip -dc tests/datasets/ERR6797445_R1.fastq.gz ran
    1.75 ± 0.02 times faster than ./gzfast -dc tests/datasets/ERR6797445_R1.fastq.gz
    1.76 ± 0.02 times faster than ./gzfast -dc -t 1 tests/datasets/ERR6797445_R1.fastq.gz
```
## Linux (CLIMB)
```
Summary
  ./gzfast -dc -t 1 tests/datasets/ERR6797445_R1.fastq.gz ran
    1.02 ± 0.02 times faster than ./gzfast -dc tests/datasets/ERR6797445_R1.fastq.gz
    1.93 ± 0.02 times faster than gzip -dc tests/datasets/ERR6797445_R1.fastq.gz
```

## Linux (VM)

```
hyperfine "./gzfast -dc $FILE"  "./gzfast -dc -t 1 $FILE" "gzip -dc $FILE" --max-runs 5 --warmup 1 --export-csv bench_release_$(basename ${FILE%.fastq.gz}).csv
Benchmark 1: ./gzfast -dc tests/datasets/ERR6797445_R1.fastq.gz
  Time (mean ± σ):     10.911 s ±  0.002 s    [User: 10.743 s, System: 0.163 s]
  Range (min … max):   10.910 s … 10.915 s    5 runs

Benchmark 2: ./gzfast -dc -t 1 tests/datasets/ERR6797445_R1.fastq.gz
  Time (mean ± σ):     10.902 s ±  0.002 s    [User: 10.742 s, System: 0.155 s]
  Range (min … max):   10.900 s … 10.904 s    5 runs

Benchmark 3: gzip -dc tests/datasets/ERR6797445_R1.fastq.gz
 ⠸ Initial time measurement       ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ ETA 00:00:00
  Time (mean ± σ):     24.574 s ±  0.026 s    [User: 24.349 s, System: 0.212 s]
  Range (min … max):   24.540 s … 24.603 s    5 runs

Summary
  ./gzfast -dc -t 1 tests/datasets/ERR6797445_R1.fastq.gz ran
    1.00 ± 0.00 times faster than ./gzfast -dc tests/datasets/ERR6797445_R1.fastq.gz
    2.25 ± 0.00 times faster than gzip -dc tests/datasets/ERR6797445_R1.fastq.gz
```

# Nanopore large dataset

## M2 Ultra Studio Mac

```
hyperfine "./gzfast -dc $FILE"  "./gzfast -dc -t 1 $FILE" "gzip -dc $FILE" --max-runs 5 --warmup 1 --export-csv bench_release_$(basename ${FILE%.fastq.gz}).csv
Benchmark 1: ./gzfast -dc tests/datasets/nanopore.fastq.gz
  Time (mean ± σ):     86.659 s ±  0.048 s    [User: 84.215 s, System: 1.979 s]
  Range (min … max):   86.602 s … 86.718 s    5 runs

Benchmark 2: ./gzfast -dc -t 1 tests/datasets/nanopore.fastq.gz
  Time (mean ± σ):     86.682 s ±  0.063 s    [User: 84.205 s, System: 1.991 s]
  Range (min … max):   86.584 s … 86.756 s    5 runs

Benchmark 3: gzip -dc tests/datasets/nanopore.fastq.gz
  Time (mean ± σ):     56.526 s ±  2.453 s    [User: 50.809 s, System: 4.264 s]
  Range (min … max):   54.621 s … 59.338 s    5 runs

  Warning: Statistical outliers were detected. Consider re-running this benchmark on a quiet system without any interferences from other programs. It might help to use the '--warmup' or '--prepare' options.

Summary
  gzip -dc tests/datasets/nanopore.fastq.gz ran
    1.53 ± 0.07 times faster than ./gzfast -dc tests/datasets/nanopore.fastq.gz
    1.53 ± 0.07 times faster than ./gzfast -dc -t 1 tests/datasets/nanopore.fastq.gz
```
## Linux (VM)
```
hyperfine "./gzfast -dc $FILE"  "./gzfast -dc -t 1 $FILE" "gzip -dc $FILE" --max-runs 5 --warmup 1 --export-csv bench_release_$(basename ${FILE%.fastq.gz}).csv
Benchmark 1: ./gzfast -dc tests/datasets/nanopore.fastq.gz
  Time (mean ± σ):     93.450 s ±  1.827 s    [User: 92.548 s, System: 0.853 s]
  Range (min … max):   92.613 s … 96.718 s    5 runs

  Warning: Statistical outliers were detected. Consider re-running this benchmark on a quiet system without any interferences from other programs. It might help to use the '--warmup' or '--prepare' options.

Benchmark 2: ./gzfast -dc -t 1 tests/datasets/nanopore.fastq.gz
  Time (mean ± σ):     92.630 s ±  0.023 s    [User: 91.744 s, System: 0.839 s]
  Range (min … max):   92.607 s … 92.663 s    5 runs

Benchmark 3: gzip -dc tests/datasets/nanopore.fastq.gz
  Time (mean ± σ):     185.390 s ±  1.227 s    [User: 184.056 s, System: 1.289 s]
  Range (min … max):   184.698 s … 187.572 s    5 runs

  Warning: The first benchmarking run for this command was significantly slower than the rest (187.572 s). This could be caused by (filesystem) caches that were not filled until after the first run. You are already using the '--warmup' option which helps to fill these caches before the actual benchmark. You can either try to increase the warmup count further or re-run this benchmark on a quiet system in case it was a random outlier. Alternatively, consider using the '--prepare' option to clear the caches before each timing run.

Summary
  ./gzfast -dc -t 1 tests/datasets/nanopore.fastq.gz ran
    1.01 ± 0.02 times faster than ./gzfast -dc tests/datasets/nanopore.fastq.gz
    2.00 ± 0.01 times faster than gzip -dc tests/datasets/nanopore.fastq.gz
```

## M1 Macbook

```
hyperfine "./gzfast -dc $FILE"  "./gzfast -dc -t 1 $FILE" "gzip -dc $FILE" --max-runs 5 --warmup 1 --export-csv bench_$(basename ${FILE%.fastq.gz}).csv
Benchmark 1: ./gzfast -dc tests/datasets/nanopore.fastq.gz
 ⠦ Current estimate: 91.629 s     █████████████████████████████████████████████████████████████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ ETA 00:03:03 ^C
telatina@N121515:[gzfast]: hyperfine "./gzfast -dc $FILE"  "./gzfast -dc -t 1 $FILE" "gzip -dc $FILE" --max-runs 5 --warmup 1 --export-csv bench_$(basename ${FILE%.fastq.gz}).csv
Benchmark 1: ./gzfast -dc tests/datasets/nanopore.fastq.gz
  Time (mean ± σ):     91.331 s ±  0.480 s    [User: 89.263 s, System: 1.702 s]
  Range (min … max):   91.030 s … 92.181 s    5 runs
 
Benchmark 2: ./gzfast -dc -t 1 tests/datasets/nanopore.fastq.gz
  Time (mean ± σ):     91.289 s ±  0.502 s    [User: 89.262 s, System: 1.641 s]
  Range (min … max):   91.023 s … 92.187 s    5 runs
 
  Warning: The first benchmarking run for this command was significantly slower than the rest (92.187 s). This could be caused by (filesystem) caches that were not filled until after the first run. You are already using the '--warmup' option which helps to fill these caches before the actual benchmark. You can either try to increase the warmup count further or re-run this benchmark on a quiet system in case it was a random outlier. Alternatively, consider using the '--prepare' option to clear the caches before each timing run.
 
Benchmark 3: gzip -dc tests/datasets/nanopore.fastq.gz
  Time (mean ± σ):     57.975 s ±  0.442 s    [User: 53.468 s, System: 4.201 s]
  Range (min … max):   57.733 s … 58.764 s    5 runs
 
  Warning: Statistical outliers were detected. Consider re-running this benchmark on a quiet system without any interferences from other programs. It might help to use the '--warmup' or '--prepare' options.
 
Summary
  gzip -dc tests/datasets/nanopore.fastq.gz ran
    1.57 ± 0.01 times faster than ./gzfast -dc -t 1 tests/datasets/nanopore.fastq.gz
    1.58 ± 0.01 times faster than ./gzfast -dc tests/datasets/nanopore.fastq.gz
```

##
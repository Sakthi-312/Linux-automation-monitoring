# Measurements

Date: 2026-10-27
Machine: Ubuntu on WSL2, 12 cores

## Scripted routine (scripts/run_all.sh, includes health check, log cleanup, maintenance, report)
Five runs: 8.20s, 4.15s, 4.03s, 4.03s, 4.09s
Median: 4.1s (first run is slower because the disk cache is cold)

## Manual routine (typed by hand, same tasks)
Run 1: 6 min 12 s
Run 2: 6 min 7 s
Run 3: 6 min 10 s
Median: 6 min 3 s

## Result
Reduction: (6.1 - 4.1) / 6.1 x 100 = 32.7%

# Results

Store only reviewed, non-sensitive summaries here.

- episodes.csv — episode-level outcomes.
- per_task.csv — task-wise success and episode counts.
- summary.json — run-level counts and aggregate success rate.

Suggested organization:

```text
results/
└── libero_spatial/
    ├── base_spatial_n050/
    │   ├── episodes.csv
    │   ├── per_task.csv
    │   └── summary.json
    └── finetuned_spatial_n050/
        ├── episodes.csv
        ├── per_task.csv
        └── summary.json
```

Cross-check aggregate counts against episode records. Report execution errors separately. Do not upload raw datasets, simulator state dumps or private machine logs.
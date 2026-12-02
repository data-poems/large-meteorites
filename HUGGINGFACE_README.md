---
task_categories:
  - feature-extraction
language:
  - en
tags:
  - meteorites
  - nasa
  - astronomy
  - space
  - geospatial
  - earth-science
  - specimens
  - planetary-science
pretty_name: Large Meteorites (1kg+) - NASA Catalog
size_categories:
  - 1K<n<10K
---

# Large Meteorites (1kg+) - NASA Catalog

4,871 meteorite specimens weighing at least 1 kilogram, filtered from NASA's meteorite catalog.

## Dataset Structure

See `demo_notebook.ipynb` for data exploration examples.

## Usage

```python
from datasets import load_dataset

# Load the dataset
dataset = load_dataset("lukeslp/large-meteorites")

# Or load from local files
import json
with open('large_meteorites.json') as f:
    data = json.load(f)
```

## Citation

```bibtex
@dataset{large_meteorites_2026,
  title = {Large Meteorites (1kg+) - NASA Catalog},
  author = {Steuber, Luke},
  year = {2026},
  url = {https://huggingface.co/datasets/lukeslp/large-meteorites}
}
```


## Distribution

- **GitHub**: [data-poems/large-meteorites](https://github.com/data-poems/large-meteorites)

## License

I dedicate only rights I hold in my contributions under CC0-1.0. The underlying records are third-party data; their source terms and redistribution rights remain unverified. See [license information](LICENSE.md).

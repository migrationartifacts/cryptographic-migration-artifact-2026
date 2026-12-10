
# Dataset Acquisition and Preparation

## Source

The Alibaba 2022 microservice call graph dataset is available at:

https://aliopentrace.oss-cn-beijing.aliyuncs.com/v2022MicroservicesTraces/CallGraph/CallGraph_0.tar.gz

## Download

The archive can be downloaded using Python:

```python
import requests

url = "https://aliopentrace.oss-cn-beijing.aliyuncs.com/v2022MicroservicesTraces/CallGraph/CallGraph_0.tar.gz"

response = requests.get(url)
response.raise_for_status()

with open("CallGraph_0.tar.gz", "wb") as f:
    f.write(response.content)
```

Extract the archive before executing the corresponding notebook cells.

## Preprocessing

The notebook processes the call graph by extracting service dependencies, identifying directed caller-callee relationships, and filtering placeholder entries.

The processed graph is used for structural and migration-related experiments.

The raw dataset is not redistributed in this repository.

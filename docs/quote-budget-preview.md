# Price-check a short video before approving generation

A product team may need a fast animatic and a higher-resolution review clip from the same brief. Use the published parameter schema and rate rows to decide which options fit the available budget before a request can generate or bill anything. The exercise uses a fictional glass-lamp shot.

The worked example uses the public [Giky API](https://gikyapi.com/) catalog. I maintain the referenced integration. Downloading its catalog does not require a generation key. Actual generation uses an API key and prepaid balance. No assets are uploaded or videos generated here.

Download the catalog, then run the Python 3 example in the same directory.

```sh
curl --fail --silent --show-error https://gikyapi.com/api/catalog -o catalog.json
```

```python
from decimal import Decimal
from pathlib import Path
import json

catalog = json.loads(Path("catalog.json").read_text())
operation = "text-to-video"
budget = Decimal("1.10")
prompt = "Slow dolly toward a fictional glass lamp on a blue set."
model = next(item for item in catalog["models"] if item["slug"] == "kling-4-0")
schema = model["parameters"][operation]
properties = schema["properties"]
if not properties["prompt"]["minLength"] <= len(prompt) <= properties["prompt"]["maxLength"]:
    raise ValueError("The synthetic prompt is outside the listed bounds.")
if "16:9" not in properties["aspect_ratio"]["enum"]:
    raise ValueError("The requested aspect ratio is missing from the catalog.")

for resolution, seconds in [("720p", 4), ("720p", 6), ("1080p", 4), ("1080p", 6)]:
    if resolution not in properties["resolution"]["enum"]:
        raise ValueError(f"Unsupported resolution {resolution}")
    if seconds not in properties["duration_seconds"]["enum"]:
        raise ValueError(f"Unsupported duration {seconds}")
    rates = [
        row for row in model["prices"]
        if row["operation"] == operation and row["resolution"] == resolution
        and row["duration"] == seconds
    ]
    if len(rates) != 1 or rates[0]["unit"] != "second":
        raise ValueError(f"Cannot quote {resolution}, {seconds}s from a unique per-second rate")
    rate = rates[0]
    estimate = Decimal(rate["amount"]) * seconds
    decision = "fits estimate cap" if estimate <= budget else "over estimate cap"
    revision = rate["revision"]
    currency = catalog["currency"]
    print(f"{resolution} {seconds}s rev {revision} {currency} {estimate:.6f} {decision}")
```

The December 6, 2026 catalog returned the following results. The USD 1.10 cap is an example for **one** candidate.

| Candidate | Rate revision | Estimated subtotal | Decision |
| --- | ---: | ---: | --- |
| 720p, 4 s | 5 | USD 0.717716 | Fits |
| 720p, 6 s | 5 | USD 1.076574 | Fits |
| 1080p, 4 s | 2 | USD 1.074288 | Fits |
| 1080p, 6 s | 2 | USD 1.611432 | Over |

At this cap the team can review a longer low-resolution clip or a shorter high-resolution clip. Save the option, catalog date, subtotal and revision in the approval note. Re-fetch the catalog before approval or dispatch and re-check the estimate if the amount or revision changes. Budget a batch by adding the selected subtotals and accounting for any new paid attempts separately. A catalog estimate cannot establish billed cost, model availability, output quality or generation success.

# SYSTEM1234 approval audit example

This companion to the IFA SYSTEM1234 assessment examples examines one fictional shortlink update. An approval service records a human decision. The SYSTEM1234 application records the execution outcome. The two JSON records share a request ID and are embedded as OSCAL back-matter resources so they travel with the Assessment Results document.

## Follow the evidence

1. Open [Assessment Results](xml/ifa_system1234-approval-audit_assessment-results.xml) and follow `import-ap` to the [Assessment Plan](../ap/xml/ifa_system1234-approval-audit_assessment-plan.xml). That plan imports the [SYSTEM1234 SSP](../ssp/xml/ifa_ssp.xml).
2. Follow the finding's `related-observation` UUID. Resolve each `relevant-evidence` fragment to its corresponding back-matter resource and decode its `base64` value as JSON.
3. Match the records on `request_id`. For `REQ-0042`, the reviewer approved the change and the application recorded `failed` due to a record version conflict. The finding is `satisfied` for the sampled AU-3(e) objective because the audit record captures that execution outcome.

## Reproduce the check

Validate the source documents as part of the repository's XML, JSON, and YAML build with `make -C build all` from the repository root. See the [build guide](https://github.com/usnistgov/oscal-content/blob/develop/build/README.md) for prerequisites.

Run the following Python 3 code from the repository root. It uses the standard library. Use your own approval and execution records with a common request ID to reproduce the assessment in another system.

```python
import base64
import json
from pathlib import Path
import xml.etree.ElementTree as ET

ns = {"o": "http://csrc.nist.gov/ns/oscal/1.0"}
path = Path("src/examples/ar/xml/ifa_system1234-approval-audit_assessment-results.xml")
report = ET.parse(path).getroot()
plan_path = path.parent / report.find("o:import-ap", ns).attrib["href"]
plan = ET.parse(plan_path).getroot()
ssp = ET.parse(plan_path.parent / plan.find("o:import-ssp", ns).attrib["href"])

result = report.find("o:result", ns)
finding = result.find("o:finding", ns)
target = finding.find("o:target", ns)
assert target.attrib == {"type": "objective-id", "target-id": "au-3_obj.e"}
assert target.find("o:status", ns).attrib["state"] == "satisfied"
assert plan.find(".//o:include-objective[@objective-id='au-3_obj.e']", ns) is not None
implementation = finding.findtext("o:implementation-statement-uuid", namespaces=ns)
requirement = ssp.find(f".//o:implemented-requirement[@uuid='{implementation}']", ns)
assert requirement is not None and requirement.attrib["control-id"] == "au-3"

observation_id = finding.find("o:related-observation", ns).attrib["observation-uuid"]
observation = result.find(f"o:observation[@uuid='{observation_id}']", ns)
records = {}
for reference in observation.findall("o:relevant-evidence", ns):
    resource_id = reference.attrib["href"].removeprefix("#")
    resource = report.find(f"o:back-matter/o:resource[@uuid='{resource_id}']", ns)
    payload = resource.find("o:base64", ns)
    assert payload.attrib["media-type"] == "application/json"
    record = json.loads(base64.b64decode(payload.text.strip(), validate=True))
    records[record["event_type"]] = record

approval = records["approval_decision"]
execution = records["execution_result"]
for key in ("request_id", "record_id", "action"):
    assert approval[key] == execution[key]
assert approval["system"] != execution["system"]
assert approval["decision"] == "approved"
assert execution["outcome"] == "failed"
print(f"{execution['request_id']}: {approval['decision']} / {execution['outcome']}")
```

Expected output is `REQ-0042: approved / failed`.

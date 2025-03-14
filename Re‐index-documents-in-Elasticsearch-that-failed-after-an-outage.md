If, during an outage, Sentry issues are triggered related to Elasticsearch indexing tasks such as:

`update_es_document`, `es_save_document`, `update_children_docs_by_query`, `remove_document_from_es_index`, `index_docket_parties_in_es`,

we can extract from Sentry the document IDs that failed to be indexed and trigger the indexing tasks for these IDs.

Use the following script to extract the document IDs that need to be re-indexed:

```
import requests

def fetch_all_event_ids(url, api_token):
    headers = {"Authorization": f"Bearer {api_token}"}
    issue_response = requests.get(url, headers=headers).json()
    event_ids = []
    for event in issue_response:
        event_id = event['eventID']
        event_ids.append(event_id)
    return event_ids


def fetch_event_details(event_id, project_id, api_token):
    detail_url = f'https://freelawproject.sentry.io/api/0/projects/{organization_slug}/{project_id}/events/{event_id}/json/'
    headers = {"Authorization": f"Bearer {api_token}"}
    response = requests.get(detail_url, headers=headers)
    if response.status_code == 200:
        return response.json()
    else:
        print(f"Error fetching details for event {event_id}: {response.status_code}")
        return None

def extract_parameters(event_json, method_to_look, params_to_look):
    try:
        exception = event_json.get("exception", {})
        values = exception.get("values", [])
        if not isinstance(values, list):
            values = [values]
        for value in values:
            stacktrace = value.get("stacktrace", {})
            frames = stacktrace.get("frames", [])
            if not isinstance(frames, list):
                frames = [frames]
            for frame in frames:
                if frame.get("function") == method_to_look:
                    vars_dict = frame.get("vars", {})
                    if params_to_look[0] in vars_dict:
                        return [vars_dict[parameter] for parameter in params_to_look ]
    except Exception as e:
        print("Error extracting main_instance_data:", e)
    return None


api_token = ""
project_id = "courtlistener"
organization_slug = "freelawproject"
initial_url = f"https://sentry.io/api/0/organizations/{organization_slug}/issues/{issue_id}/events/"


print("Fetching event IDs...")
event_ids = fetch_all_event_ids(initial_url, api_token)
print(f"Total events fetched: {len(event_ids)}")

issue_id = "6311145384"
method_to_look = "update_es_document"
params_to_extract = ["main_instance_data"]

# method_to_look = "es_save_document"
# params_to_extract = ["app_label", "instance_id"]

related_data_list = []
for event_id in event_ids:
    event_json = fetch_event_details(event_id, project_id, api_token)
    if event_json:
        related_data = extract_parameters(event_json, method_to_look, params_to_extract)
        if related_data:
            related_data_list.append(related_data)

print("\nExtracted params from events:")
print(related_data_list)

```

Only a few tweaks are needed:

- **issue_id**: Refers to the related Sentry issue.
- **method_to_look**: The Elasticsearch index tasks that failed, related to the issue.
- **params_to_extract**: The ES task parameter containing the data needed to identify the documents requiring re-indexing.

For instance, for `update_es_document`, the relevant parameter is `main_instance_data`.

For `es_save_document`, two parameters are of concern: `app_label` and `instance_id`.

After identifying the models and IDs that require re-indexing, schedule indexing tasks for the identified instances.

For example:

```
from django.conf import settings

from cl.search.tasks import (
    index_parent_and_child_docs,
    index_parent_or_child_docs_in_es,
    index_docket_parties_in_es
)
from cl.search.models import SEARCH_TYPES


# Index Failed dockets
docket_ids = [69714275, 68926351, 69442481, 69722728, 69233844, 69729281]
index_parent_or_child_docs_in_es.si(
    docket_ids,
    SEARCH_TYPES.RECAP,
    "parent",
    use_streaming_bulk=True,
).set(queue=settings.CELERY_ETL_TASK_QUEUE).apply_async()

# Index RECAPDocuments of failed dockets
index_parent_and_child_docs.si(
    docket_ids,
    SEARCH_TYPES.RECAP,
    use_streaming_bulk=True,
).set(queue=settings.CELERY_ETL_TASK_QUEUE).apply_async()

# Index only RECAPDocuments
rd_ids = [149717221, 430389687,]
index_parent_or_child_docs_in_es.si(
    rd_ids,
    SEARCH_TYPES.RECAP,
    "child",
    use_streaming_bulk=True,
).set(queue=settings.CELERY_ETL_TASK_QUEUE).apply_async()

# Index docket parties.
docket_ids_parties = [69542828, 69599776]
for d_id in docket_ids_parties:
    index_docket_parties_in_es.delay(d_id)

```


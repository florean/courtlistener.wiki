Sometimes, cases are removed from PACER and re-opened under a different case ID. When that happens, we're unable to continue updating the old case.

Occasionally, the old case contains user-related data such as DocketAlerts, Notes, and DocketTags. In those situations, the right thing to do is move this user data from the old case to the new one. To do that, we can use the following scripts.

**To move Docket Alerts**
```
from django.db import transaction
from cl.alerts.models import DocketAlert

def move_docket_alerts(from_docket_id: int, target_docket_id: int) -> int:
    """ Move docket alerts from one docket to another."""
    with transaction.atomic():
        # Find all users already have an alert in the target docket
        existing_in_target = DocketAlert.objects.filter(
            docket_id=target_docket_id
        ).values_list("user_id", flat=True)

        # Select alerts on the source docket whose user isn't already on the target
        alerts_to_move = DocketAlert.objects.filter(
            docket_id=from_docket_id
        ).exclude(
            user_id__in=existing_in_target
        )

        # Move the alerts
        moved_count = alerts_to_move.update(docket_id=target_docket_id)

    return moved_count

from_docket_id = 69609508
target_docket_id = 69614668
moved = move_docket_alerts(from_docket_id=from_docket_id, target_docket_id=target_docket_id)
print(f"Successfully moved {moved} docket alerts from {from_docket_id} to {target_docket_id}")
```
This script will skip moving DocketAlerts for users who already have an alert in the new case.

**To move Notes**
```
from django.db import transaction
from cl.favorites.models import Note

def move_docket_notes(from_docket_id: int, target_docket_id: int) -> int:
    """ Move docket notes from one docket to another."""
    with transaction.atomic():
        # Find all users already have a Note in the target docket
        existing_in_target = Note.objects.filter(
            docket_id=target_docket_id
        ).values_list("user_id", flat=True)

        # Select Notes on the source docket whose user isn't already on the target
        notes_to_move = Note.objects.filter(
            docket_id=from_docket_id
        ).exclude(
            user_id__in=existing_in_target
        )

        # Move the Notes
        moved_count = notes_to_move.update(docket_id=target_docket_id)

    return moved_count

from_docket_id = 69609508
target_docket_id = 69614668
moved = move_docket_notes(from_docket_id=from_docket_id, target_docket_id=target_docket_id)
print(f"Successfully moved {moved} docket notes from {from_docket_id} to {target_docket_id}")
```
This script will skip moving Notes for users who already have a Note in the new case.

**To move DocketTag**
```
from django.db import transaction
from cl.favorites.models import DocketTag
def move_docket_tags(from_docket_id: int, target_docket_id: int) -> int:
    """ Move dockets alerts from one docket to another."""
    with transaction.atomic():
        # Find all tags already have a DocketTag in the target docket
        existing_in_target = DocketTag.objects.filter(
            docket_id=target_docket_id
        ).values_list("tag_id", flat=True)

        # Select DocketTag on the source docket whose tag_id isn't already on the target
        d_tags_to_move = DocketTag.objects.filter(
            docket_id=from_docket_id
        ).exclude(
            tag_id__in=existing_in_target
        )

        # Move the DocketTags
        moved_count = d_tags_to_move.update(docket_id=target_docket_id)

    return moved_count

from_docket_id = 69609508
target_docket_id = 69614668
moved = move_docket_tags(from_docket_id=from_docket_id, target_docket_id=target_docket_id)
print(f"Successfully moved {moved} docket tags from {from_docket_id} to {target_docket_id}")
```
This script will skip moving DocketTag for tags who already have a DocketTag in the new case.


After the cleanup is done, the old docket can be removed to prevent more users from subscribing to the wrong case.


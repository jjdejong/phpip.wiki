## Tasks or deadlines

In phpIP, a deadline is represented by the due date of a task. So the UI shows "tasks" rather than "deadlines".

A task is composed of:

* **A generic name**, such as "File", "Respond", "Pay"... These names are standardized and taken from the [`event_name`](Tables#event_name) table (that can be edited by an administrator).

* **Details** (optional), that complement the generic name. This is a free-text field, where the user can designate what the generic task applies to, e.g. "Respond - Exam Report", "Pay - Grant Fee".

* **Due date**, ditto.

* **Done date**, ditto.

* **Done flag**, shown as a checkbox in the UI. When the box is checked in the UI, the done date is set to the current date or the due date, whichever is earlier. The flag is automatically set when a done date is entered manually.

* **An optional "By" (or `assigned_to`) field**. Filled with a user who wishes to follow the task specifically in his dashboard (when clicking the filter button bearing his user name).

A task is necessarily triggered by an event, thus, each task is attached to its triggering event. Several tasks can be attached to a single event. If an event is deleted, the attached tasks are also deleted.

For further details check the [task table description](Tables#task) and check how tasks are handled in the UI in the [corresponding section](Overview#tasks) of the Overview.

## Events

These track the various steps forming the file history of a matter, such as "Filed", "Published", "Granted", but also "Search Report", "Examiner Action", etc. These are also standard and defined in the [`event_name`](Tables#event_name) table.

Some events are "status events" (such as "Filed", "Published", "Granted").

Events may generate tasks, either attached manually by the user to the events, or generated automatically from the `task_rules` table.

### Special events

The following events are an integral part of the database engine and they should not be changed in the `event_name` table.

* **Filed**. 

Triggers many tasks and is the basis of many date calculations, such as expiry and renewals.

* **Priority Claim**. 

Is the basis of date calculations in tasks that are not triggered by this event itself, but by the "Filed" event.

A special note here on the "Refers to" field (or `alt_matter_id` column) of the event: this field designates the matter on which the priority claim is based. The effect is that the "Priority Claim" event date is synchronized with the filing date of the designated matter.

* **Parent Filed**

Is also the basis of date calculations in tasks triggered by the "Filed" event.

Here, the "Refers to" field will designate the parent matter, to synchronize with the filing date of the parent matter.

* **Expiry**



Check how events are handled in the UI in the [corresponding section](Overview#status-and-events) of the Overview.
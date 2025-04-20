# Table Structure #

Each table has three audit fields: uddater containing the database user name of the user who created or updated at last the record; created\_at containing the creation time-stamp of the record; and updated\_at containing the last update time-stamp of the record. These are changed by triggers.


## matter ##
The central table of the system. For the purposes of this description, in many places we will consider a matter as a patent (which is the most complex matter the system will track).

  * _category\_code_: identifies the category of the matter (Patent, Trademark...). Key in the **matter\_category** table containing the full name and eventual other details.

  * _caseref_: is the inhouse reference used for identifying the patent family (i.e. this same reference will be used for the multiple patents of a same family). Manually entered or assisted in the UI with an auto-complete function incrementing the largest _caseref_ in the table.

  * _country_: two-letter ISO code, key in the **country** table containing the full names (plus pseudo-countries used in the patent system, like EP and WO).

  * _origin_: code of  the country or regional system the patent originates from (mainly EP or WO).

  * _type\_code_: code identifying the type of patent (divisional, continuation, etc). Key in the **matter\_type** table containing the full name.

  * _idx_: a counter for differentiating multiple patents in a family having the same type and the same country. Seldom used. Null by default (i.e. we don't want it displayed if it is not needed). Makes the combination caseref+country+origin+type+idx a unique identifier, call it UID.

  * _parent\_id_: key to a parent patent (mainly for divisionals, continuations, and EP or WO national phases). A priority patent shall not be set as a parent – it is instead identified by the “Priority Claim” event in the later filed patent.

  * _container\_id_: identifies a “container”, an earlier filed patent that contains common information that will be shared with the current patent. The choice will be given to the user, upon creation of a new patent in the UI, if it should duplicate all information from the parent or priority patent (for later modification, such as changing the inventor list), or if the parent or priority patent should be used as a container for the common information. If the parent already has this field set, the child simply copies the _container\_id_ value over. The priority patent normally doesn't have this field set. All classifiers are shared with the container. No events or tasks are shared with the container. Identified actor roles will be shared. The shared actor/role information is flagged by **matter\_actor\_lnk.shared**, this flag being set if the **actor\_role.shareable** flag is set. So, when the _container\_id_ field is not null, it is used instead of the ID field for linking to the flagged actors in **matter\_actor\_lnk**. The unflagged actors are still linked to by the ID field.

  * _responsible_: database user name of the person responsible for the matter, who is also listed in the **actor table** (**actor.login**) and the **User** table.

  * _dead_: flag indicating that the patent is no longer watched. When set, no further tasks are created and the pending tasks are not tracked in the home page.

  * _notes_: ditto.

  * _expire\_date_: date at which the matter expires. Calculated from a pseudo-task “EXP” in the **task\_rules** table.

  * _term\_adjust_: mainly for US patents. Indicates the number of days by which the expiry date is extended.

## matter\_category ##
Contains the full names of categories.

  * _code_: key.

  * _ref\_prefix_: prefix for automatically generated _caseref_ values. Upon creating a new matter in this category, the new _caseref_ is calculated as the largest existing _caseref_ starting with this prefix, plus 1.

  * _category_: full name.

  * _display\_with_: display in the same tab as the category identified here in the user interface.


## country ##
Contains the two and three character ISO codes of the countries, the full names in German, English and French, and the number codes. There are two additional fields, _ep_ and _wo_, which are flags indicating that the country is a default pick-list element in nationalizing an EP application and a WO application, respectively.

The fields `renewal_xx` are used for default renewal generation, check [these explanations](https://github.com/jjdejong/phpip/wiki/Renewal-Generation#the-country-table).


## actor ##
The field names are self-explanatory, except maybe:

  * _display\_name_: when not null, this field is displayed in the UI instead of _first\_name_ and _name_.

  * _login_: the database user name for this actor, where applicable. Entering a value here makes the actor a DB user visible in the `Users` table.

  * _default_role_: the database role, where applicable. DBA (admnistrator), DBRO (read-only), DBRW (read/write), and CLI (client read-only access to only their matters).

  * _parent\_id_: identifies a “parent” company, to help track related companies.

  * _company\_id_: for persons, identifies the company the person works in. This field is copied into **matter\_actor\_lnk.company** when the person is linked to a matter.

  * _site\_id_: identifies the site (in fact a company) the actor works in. For large companies having several places of business.

  * _warn_: a flag that will cause the actor to be highlighted in the UI.


## matter\_actor\_lnk ##
Links actors to matters and provides additional information specific to each link.

  * _matter\_id_: identifies matter.

  * _actor\_id_: identifies actor.

  * _display\_order_: indicates in what order the actor should be displayed in a list of actors having the same role.

  * _role_: code identifying the actor's role. Links to **actor\_role.code**, table containing the full role name and other information for the role.

  * _shared_: flag indicating whether the actor is to be inherited by later created matters in the same family.

  * _actor\_ref_: the file reference of the actor (when the actor is a client or an agent).

  * _company\_id_: a copy of **actor.company\_id**. Kept for tracking the company at the time the link  was created. Useful if the actor changes companies.

  * _rate_: the participation rate of the actor (for inventors and applicants/owners), when several actors are listed with the same role.

  * _date_: a date for tracking change of ownership, for instance (used when the role is “Ex-Owner”).


## actor\_role ##
Contains the full names and other information on available actor roles for the **matter\_actor\_lnk** table.

  * _name_: full name of the role.

  * _display\_order_: order in which the role names are displayed in the UI.

  * _shareable_: flag copied into **matter\_actor\_lnk.shared** when the actor is assigned to a matter with this role.

  * _show\_xx_: flags indicating whether the "xx" information from **matter\_actor\_lnk** should be displayed or editable in the UI.

  * _box_: (not used) box number in which a set of consecutive roles is displayed in the UI.

  * _box\_color_: (not used) color of the box. If different colors are set for roles displayed in a same box, the first color is used.

  * _notes_: ditto.


## event ##
This table lists all the events and their details for each matter.

  * _code_: code identifying the event name. Links to table **event\_name** containing the full name of the event and other details.

  * _matter\_id_: identifies the matter to which the event is assigned.

  * _event\_date_: ditto.

  * _alt\_matter\_id_: links to **matter.id** to identify another patent to which the event is related, especially a “priority” patent.

  * _detail_: contains additional information specifying the event. For instance the numbers assigned upon filing, publication and grant.

  * _notes_: ditto. Displayed in a bubble when hovering the mouse cursor over it in the UI.

**The “Priority Claim” event (code PRI) requires special treatment**. The _alt\_matter\_id_ will identify the patent from which priority is claimed, if that patent is also present in the matter table (hopefully). In that case the **event\_date** is copied from the “Filed” event of the priority patent. If that “Filed” event is absent, thus a null date returned for the **event\_date**, today's date is used instead - a trigger will update it automatically when the "Filed" event is created in the priority patent. Note that this date inserted in the "Priority Claim" event is just a place holder. The UI will display the actual date of the "Filed" event of the priority patent, and base all calculations on that date.

If the priority patent is not available, the _alt\_matter\_id_ field will be null and the “Priority Claim” event treated like any other event. In this case you will enter an event date and detail (patent application number) as for any other event.

Same thing for the "Parent Filed" event (code PFIL), which refers to the filing date of a parent patent (for divisionals and continuations).


## task ##
A task is always linked to its trigger event. A manually created task will thus be created from an existing event in a matter. The related matter is found through the event the task is linked to (**event.matter\_id**).

  * _trigger\_id_: identifies the event that triggered the task.

  * _code_: code identifying the task name. Like for events, it links to table **event\_name** containing the full name of the events or tasks and other details.

  * _due\_date_: ditto.

  * _assigned\_to_: database user name of the person responsible for the task. If null, the person responsible is the one identified in the matter (**matter.responsible**). When this field is set to a user, the task is visible in the "Mine" list of the user's home page.

  * _detail_: an additional qualifier for the task.

  * _done_: flag indicating whether the task is done. If set, the task is no longer displayed in "to do" lists of the UI.

  * _done\_date_: date of completion of the task.

  * _rule\_used_: for an automatically calculated task, identifies the rule ID in **task\_rules** that was used to calculate this task.

  * _time\_spent_: the time spent on the task can be inserted here.

  * _notes_: ditto. Displayed in a bubble when hovering the mouse cursor over it in the UI.

  * _cost_, _fee_ and _currency_: used to track invoicing information for the task

  * _step_: (internal) status of the renewal management with the client (0: unprocessed, -1: processed, 2: reminder phase, 4: pay, 6: await receipt, 8: send receipt to client, 10: closed, 12: abandon, 14: lapsed)

  * _invoice_step_: (internal) status of the client renewal invoicing (0: unprocessed, 1: invoice client, 2: invoiced, 3: paid)

  * _grace_period_: (internal) indicates that renewal is in grace period


## event\_name ##
Contains the full names of events and tasks, and other information.

  * _code_: key.

  * _name_: ditto.

  * _category_: (not used) category to which the event or task is specific. Initially intended for targeting pick-lists in the UI.

  * _country_: (not used) country to which the event or task is specific. Initially intended for targeting pick-lists in the UI.

  * _is\_task_: flag identifying whether this is a task. Used for targeting pick-lists in the UI to events or tasks, whichever applies.

  * _status\_event_: flag indicating whether the event should be tracked as a status of the matter and displayed in the status box of the UI.

  * _default\_responsible_: used for tasks. Identifies the user to whom the task is assigned to by default, i.e. the database user name contained in this field is inserted by default in the _assigned\_to_ field of the task.

  * _use\_matter\_resp_: used for tasks. Flag indicating that the matter responsible user is by default inserted in the _assigned\_to_ field of the task. Useful for identifying tasks that the matter responsible wishes to track specifically under the "Mine" list of his home page.

  * _unique_: (not implemented) flag indicating that the event can only appear once in a matter. For tasks, means that only one task calculated with the same rule (same _rule\_used_) can exist in the matter.

  * _killer_: flag indicating that the event terminates the life cycle of the matter. Sets the **matter.dead** flag, whereby all pending tasks are no longer tracked and no further tasks are triggered in the matter.

  * _notes_: ditto.


## classifier ##
Contains all other information that one would like to see in a matter, like titles, descriptions, abstracts, links, etc.

  * _matter\_id_: identifies the matter.

  * _type\_code_: identifies the classifier type name. Links to table **classifier\_type** containing the full name of the classifier type and other details.

  * _value_: free-text value for the classifier.

  * _url_: contains a URL. If not null, the UI displays _value_ as a link to this URL.

  * _value\_id_: link to the **classifier\_value** table. If null, the above value field is displayed in the UI. If not null, the identified value taken from the **classifier\_value** table is displayed.

  * _display\_order_: order of display for several classifiers of same type.

  * _lnk\_matter\_id_: links to a related matter. The _value_ or _value\_id_ may be used to specify how the matter is related. The UI displays the linked matter's UID.

## classifier\_type ##
Contains the classifier types usable in the **classifier** table.

  * _code_: key.

  * _type_: full type name.

  * _main\_display_: flag. When set, the classifier should be displayed in the main area of the matter detail display (like titles, trademark names, etc).

  * _for\_category_: used for classifiers of the main display area in order to limit the possibilities of what the user can add to that area, based on the matter's category.

  * _display\_order_: order of display of the type when several types are displayed in the UI.

  * _notes_: ditto.

## classifier\_value ##
Contains a list of possible values among which the classifier can be chosen. Used to restrict the values available to given classifier types.

  * _value_: ditto.

  * _type\_code_: identifies the type (in **classifier\_type**) for which the value can be used.

  * _notes_: ditto.

## task\_rules ##
Each record in this table is a rule for automatically creating tasks from trigger events. The table is crafted manually. It is checked every time an event is created, updated, or deleted for a matter that is not dead and has no killer event.

Tasks created for new events through these rules have their **task.rule\_used** field set to the ID of the rule that was used.

If a trigger event (identified by **task.trigger\_id**) is updated in the event table, the related open tasks (i.e. having a non null _rule\_used_ field and their done flag unset) have their _due\_date_ recalculated using that same rule.

If a trigger event is deleted, the related tasks are deleted too.

The due\_date of the task is calculated with the _days_, _months_, and _years_ fields from the trigger event's _event\_date_. **NOTE that** the task is created only if the calculated _due\_date_ is in the future.

If multiple events corresponding to _trigger\_event_ exist in a patent (which is possible for the “Priority Claim” event (PRI)), the earliest date is used for calculation.

  * _active_: flag, set by default, indicating that the rule should be used. When unset, the rule is skipped. Useful for debugging and maintenance purposes.

  * _task_: code of the task to create in the matter (links to the **event\_name** table).

  * _trigger\_event_: code of the event that triggers the task (links to the **event\_name** table).

  * _clear\_task_: flag. When set, any open task identified by the _task_ field is cleared in the matter (i.e. its _done_ flag is set and its _done\_date_ is set to the _event\_date_ of the trigger event).

  * _delete\_task_: flag. When set, any task identified by the the _task_ field is deleted in the matter, but only if the matter depends on a container.

  * _for\_category_: code of the matter category to which the task is specific. If empty, the task applies to all categories.

  * _for\_country_: code of the country to which the task is specific. If empty, the task applies to all countries.

  * _for\_origin_: code of the origin to which the task is specific. If empty, the task applies to all origins.

  * _for\_type_: code of the matter type to which the task is specific. If empty, applies to all types.

  * _detail_: additional information to specify the task.

  * _days_, _months_, _years_: specifies the time interval added to the trigger event date to calculate the task _due\_date_.

  * _recurring_: flag. For renewal fees essentially - indicates that the task should use the renewal fee rules set in the country table. (The flag was originally designed for the following functionality, which is not implemented: "indicates that the task repeats periodically. The recurrence period is indicated in the days/months/years columns. Only one task is calculated at a time: when the current task is closed, the next one is calculated").

  * _end\_of\_month_: flag indicating that the _due\_date_ is set at the end of the month in which the calculation falls.

  * _abort\_on_: event code. If an event identified by this field is present in the matter, the task is not created.

  * _condition\_event_: event code. The task is created only if an event identified by this field is present in the matter.

  * _use\_priority_: flag. If set, use the earliest “Priority Claim” _event\_date_, if it exists, for calculation.

  * _use\_after_: the rule is used only if the trigger event date is after the date indicated in this field. If null, the rule is always used.

  * _cost_, _fee_ and _currency_: used to set default invoicing information – copied into the created task.

  * _warn\_text_: (not used) contains a message to display in a message box of the UI when the task is created. If empty, no message box is displayed.

  * _notes_: explanations on the rule.

## default\_actor ##
Defines actors that are automatically inserted in newly created matters.

  * _actor\_id_: ID of the actor to insert in the matter.

  * _role_: role of the actor to insert.

  * _for\_country_: code of the country where the actor should be inserted. If NULL, the actor is inserted in all countries.

  * _for\_client_: not implemented.

  * _shared_: flag indicating whether the actor should be shared when the new matter is a container.

# Views

There are a few views provided with the phpIP schema. Some were created for our own needs, but some are "system" views that are used by triggers and the PHP code, so you should not delete them or change them without knowing what you're doing. These system views are:

## task\_list

## event\_lnk\_list

## matter\_actors

## matter\_classifiers

## users (actors that have a login)

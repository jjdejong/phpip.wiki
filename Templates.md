# Overview #

A nice feature of phpIP is to be able to merge information from a matter in email templates and thus generate the email in your messaging application, ready to be sent.

# Usage #

## Preparation #

Classes of templates are managed from `Tables -> Email template classes`.  
Once the class is created, you have to add at least one member from `Tables -> Email template members`.  
You can also add the class in relation to an event name from `Tables -> Event names`. Each event of this type will display a letter icon in `Events` window on the line of the event.  
You can also add the class in relation to task rule from `Tables -> Rules`. Each task of this type will display a letter icon in `Tasks` window on the line of the task.

## Creation #

The application provides several ways for email creation:

- **From matter**: near `Summaries`, `Email` provides two buttons `EN` and `FR` which allow to display a modal window listing all template members in respectively English and French languages. A list of parties having email address precedes the list of templates and you have to check at least one of them to prepare the email. The list can be filtered on each column to facilitate the choice of the template. Each line of the list has a button "Prepare" which call your favorite messaging client to create an email draft populated with information from the template merged with information from the matter file. Note that templates provided with fields from event or task will throw an error if acceded from this way.
- **From events window**: if template is associated to the kind of event in the list, a button with a letter icon is displayed. Acting it will display the list of all members in the classes associated. These list is similar to the previous one.
- **From tasks window**: if template is associated to the kind of task in the list, a button with a letter icon is displayed. Acting it will display the list of all members in the classes associated. These list is similar to the previous one.

# Building template #

Templates are arranged in classes, and each class contains members. The same class of template can be indeed declined in different languages, styles or format.

## Format #

At the moment, formats allowed are TXT or HTML. HTML allows to add formatting tags like bold (b), underline (u) or ordered (ol, li) or unordered lists (ul, li). Not all messaging clients recognize this format, but Thunderbird allows it. If you use another messaging client, you have to prepare your templates in TXT format.

## Style #

If you plan to prepare email differentiated according to your correspondents, you can decide to use more than the Standard style defined by default. For example, you can choose to be more concise with regular clients than with client having only one file. You have to add an entry in `template_styles` table.

## Languages #

Only `English`, `Français` and `Deutsch` are predefined. You can add another language in the `languages` table.

## Categories #

You can add an information about a category of the template. At installation, only a `General` category is defined. You can for example define `Filing` or `Examination`. This helps to filter templates. You can add another category in the `template_categories` table.

## Content #

For each member, you can define the language, the category, the style, the format and give content for a subject and the body.
Subject and body can contain variables from the database like in blade templates of Laravel. Thus, the format of such a field is:
`{{ $variable }}` included in the text.

## Fields #

The following variables are available:

- **description**: a summary of the matter;

- **event**: when accessed form events window, information from the related event:
  - `event->event_date`: the date of the event;
  - `event->detail`: detail like number;
  - `event->notes`
  - `event->info->name`: the name of the event;

- **task**: when accessed form tasks window, information from the related task:
  - `task->due_date`: the due date for the task;
  - `task->done_date`: the date when the task has been closed;
  - `task->detail`: detail like object to produce;
  - `task->notes`
  - `event->info->name`: the name of the task;

- **matter**: an object to access a large variety of information from the matter;

Here are given some examples for matter:

- Country: `$matter->countryInfo->name`
- Formatted filing date: `$matter->filing->event_date->isoFormat('LL')`
- Filing number: `$matter->filing->detail`
- Title: `$matter->titles->first()->value`
- Applicants:`$matter->actors->where('role_code', 'APP')->pluck('name')->join(', ')`
- Inventors: `$matter->actors->where('role_code', 'INV')->pluck('name')->join(', ')`

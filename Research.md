# Research about the project

## 1.Using Git
Version Control System
$ git log : Viewing commit history

One of the more helpful options is -p or --patch, which shows the difference (the patch output) introduced in each commit. You can also limit the number of log entries displayed, such as using -2 to show only the last two entries.

$ git branch
The git branch command does more than just create and delete branches. If you run it with no arguments, you get a simple listing of your current branches.

$ git checkout
$ git pull
$ git push

Many more commands can be found from the following link. 
[Click!](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control)


## 2. Using WikiData
Wiki data API is using as the semantic tag source with the custom tag name.
To be able to fetch data regarding the search query from wikidata below parameters are using in the application:

`params = {
            'action': 'wbsearchentities',
            'format': 'json',
            'language': 'en',
            'limit': '20',
            'search': query
        }`


## 3. Software Requirements
Software Requirements Characteristics ([Source](https://www.tutorialspoint.com/software_engineering/software_requirements.htm))

Gathering software requirements is the foundation of the entire software development project. 
Hence they must be clear, correct and well-defined.

**A complete Software Requirement Specifications must be:**

* Clear
* Correct
* Consistent
* Coherent
* Comprehensible
* Modifiable
* Verifiable
* Prioritized
* Unambiguous
* Traceable
* Credible source

Broadly software requirements should be categorized in two categories:

**Functional Requirements**
Requirements, which are related to functional aspect of software fall into this category.

They define functions and functionality within and from the software system.

Examples -
Search option given to user to search from various invoices.
User should be able to mail any report to management.
Users can be divided into groups and groups can be given separate rights.
Should comply business rules and administrative functions.
Software is developed keeping downward compatibility intact.
Non-Functional Requirements
Requirements, which are not related to functional aspect of software, fall into this category. They are implicit or expected characteristics of software, which users make assumption of.

**Non-functional requirements** include -

* Security
* Logging
* Storage
* Configuration
* Performance
* Cost
* Interoperability
* Flexibility
* Disaster recovery
* Accessibility

Requirements are categorized logically as

Must Have : Software cannot be said operational without them.

Should have : Enhancing the functionality of software.

Could have : Software can still properly function with these requirements.

Wish list : These requirements do not map to any objectives of software.

While developing software, ‘Must have’ must be implemented, ‘Should have’ is a matter of debate with stakeholders and negation, whereas ‘could have’ and ‘wish list’ can be kept for software updates.

User Interface requirements
UI is an important part of any software or hardware or hybrid system. A software is widely accepted if it is -

easy to operate
quick in response
effectively handling operational errors
providing simple yet consistent user interface
User acceptance majorly depends upon how user can use the software. UI is the only way for users to perceive the system. A well performing software system must also be equipped with attractive, clear, consistent and responsive user interface. Otherwise the functionalities of software system can not be used in convenient way. A system is said be good if it provides means to use it efficiently. User interface requirements are briefly mentioned below -

* Content presentation
* Easy Navigation
* Simple interface
* Responsive
* Consistent UI elements
* Feedback mechanism
* Default settings
* Purposeful layout
* Strategical use of color and texture.
* Provide help information
* User centric approach
* Group based view settings.

### 4. JSON- dict - template handling

[Django: Generate corresponding JSON and rendered template (HTML) views from the same data dictionary.](https://gist.github.com/dminkovsky/4696499)


### 5. How to merge django querysets?

In django when filtering the results of json fields, you may need to create a queryset which includes the wanted objects for your search result for example, and you may need to add objects in a for loop as queryset result.

This is how you can do it!
Merging operator:

wanted_id = qs | wanted_id

Example
`    if is_valid_queryparam(id_exact_query):
        qs = DataTypeObject.objects.all()
        qs = qs.filter(fields__icontains=id_exact_query)
        wanted_id = qs.filter(id = 1000000)
        for p in qs:
            print(p.fields['fields'][-1]['value'])
            if id_exact_query in p.fields['fields'][-1]['value']:
               print(p)
               qs = DataTypeObject.objects.filter(id = p.id)
               wanted_id = qs | wanted_id
            qs = wanted_id`


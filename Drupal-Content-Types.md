# Content Type Configuration

_Field Headers: LABEL | MACHINE NAME | FIELD TYPE_

## Equipment Profile

### Name: 

Equipment Profile

### Description: 

The equipment profile (manifestation) can be thought of as a spec sheet. This content refers to a product line rather than an individual piece of equipment.

### SUBMISSION FORM SETTINGS

#### Title field label: 

Equipment Name

#### Preview before submitting: 

Required

#### Explanation or submission guidelines: 

The commonly used name for this particular piece of equipment as found on the object itself or its accompanying documentation

### PUBLISHING OPTIONS

#### Default options: 

Create New Revision

### DISPLAY SETTINGS

[None selected]

### MENU SETTINGS

[None selected]

### SCHEDULER 

#### [None selected]

### FIELDS

* Classification | field_class | Entity reference	

* Equipment Description | body | Text (formatted, long, with summary)	

* Equipment Model | field_equipment_model | Text (plain)	

* Equipment Website | field_equipment_website | Link	

* Manufacturer | field_manufacturer | Entity reference	

* Photographs | field_image [changed to field_equipment_image] | Image	

* RRID | field_rrid | Text (formatted) [changed to Text (plain)]	

* Specifications | field_specifications | Text (formatted, long)[Changed to Text (formatted, png, with summary)	

* USEDit ID | field_usedit_id | Text (plain)	

-------

## Equipment Taxonomy

### Name: 

Equipment Taxonomy

### Description: 

A classification of equipment types and categories

### SUBMISSION FORM SETTINGS

#### Title field label: 

Term

#### Preview before submitting: 

Optional

#### Explanation or submission guidelines: 

### PUBLISHING OPTIONS

#### Default options: 

Create New Revision

### DISPLAY SETTINGS

[None selected]

### MENU SETTINGS

[None selected]

### SCHEDULER 

[None selected]

### FIELDS

* Class Identifier | field_class_indentifier | Text (plain)

* Description | body | Text (formatted, long, with summary)	

* Subclass Of | field_subclass_of | Entity reference

-------

## Instance Profile

### Name: 

Instance Profile

### Description: 

Information related to an individual piece of equipment.

### SUBMISSION FORM SETTINGS

#### Title field label: 

Instance Name

#### Preview before submitting: 

Required [Changed to Optional]

#### Explanation or submission guidelines: 

Enter the name of the piece of  equipment in this format: [Equipment Name], [Institution Name], [Facility Name (if applicable)]. If there are more than one pieces of equipment at your facility add an indication of numeration in parentheses.

### PUBLISHING OPTIONS

#### Default options: 

Create New Revision

### DISPLAY SETTINGS

#### Display author and date information

### MENU SETTINGS

[None selected]

[Changed to Available menus = Tools; Default parent item = -- Add content]

### SCHEDULER 

[None selected]

### FIELDS

* Acquisition Date | field_instance_acquisition_date | Date	

* Availability | field_instance_availability | List (text)	

* Contact Person | field_contact_person | Entity reference	

* Equipment Image | field_instance_image | Image	

* Equipment Modification Note | field_instance_modification | Text (plain, long)	

* Equipment Profile | field_equipment_profile | Entity reference	

* Facility | field_instance_facility | Text (plain)	[Changed to Entity reference to Facility Taxonomy]

* Facility Website | field_facility_website | Link

-------

## System Profile

### Name: 

System Profile

### Description: 

Information related to equipment systems that are composed of components of individual pieces of equipment.

### SUBMISSION FORM SETTINGS

#### Title field label: 

System Name

#### Preview before submitting: 

Optional

#### Explanation or submission guidelines: 

### PUBLISHING OPTIONS

#### Default options: Create New Revision

### DISPLAY SETTINGS

[None selected]

### MENU SETTINGS

[None selected]

[Changed to Available menus = Tools; Default parent item = -- Add content]

### SCHEDULER 

[None selected]

### FIELDS

* Components | field_components | Entity reference	

* Description | body | Text (formatted, long, with summary)	

[Changed to System Description]

* System Image | field_field_system_image [Is extra "field' a typo?] | Image	

* System Website | field_link_field_system_website | Link

-------

## Webform

### Name: 

Webform

### Description: 

A basic page with a webform attached.

### SUBMISSION FORM SETTINGS

#### Title field label: 

Title

#### Preview before submitting: 

Optional

#### Explanation or submission guidelines: 

### PUBLISHING OPTIONS

#### Default options: 

Published

Create New Revision

### DISPLAY SETTINGS

#### Display author and date information

### MENU SETTINGS

#### Main navigation

### SCHEDULER 

[None selected]

### FIELDS

* Body | body | Text (formatted, long, with summary)	

* Webform | webform | Webform
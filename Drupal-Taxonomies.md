# Equipment Class

* Description = A taxonomy for equipment classification.

## Fields

* Class Identifier | field_class_identifier |Text (plain)	

* Subclass Of | field_subclass_of | Entity reference

** Help Text = Enter the parent class term
** Vocabulary = Equipment Class	

* Synonym | field_synonym | Entity reference

Allow 3 fields

** Help Text = Enter a synonym that the term might also be known as	

# Equipment Manufacturers [Changed to Equipment Manufacturer,  Machine name: equipment_manufacturer]

* Description = Collection of the proper names of various manufacturers of scientific equipment.

## Fields

* Manufacturer Identifier | field_manufacturer_identifier | Text (plain)	

* Manufacturer Location | field_manufacturer_address | Address

** Help Text = Enter the City of the Manufacturer's headquarters and the State or Province if applicable.	

** Field Overrides:

Except for those listed below, most properties are hidden

*** Postal Code = no override

*** Locality = Required

*** Administrative area = Optional

* Manufacturer RRID | field_manufacturer_rrid | Text (plain)	

* Manufacturer Website | field_manufacturer_website | Link	

** Help text = Enter the web address for the Manufacturer's home webpage.

# Facilities  [Changed to singular]

## Fields

Defaults for Name, Description, URL alias

# Institutions [Changed to singular]

## Fields

Defaults for Name, Description, URL alias

## Synonym

## Fields

* Use | field_synonym_use | Entity Reference

** Reference = Equipment Class





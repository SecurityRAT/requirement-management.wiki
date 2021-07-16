Copy to [JDL studio](https://start.jhipster.tech/jdl-studio/) to display the database diagram
```
/**
* Initial DB Schema for the requirement management microservice of SecurityRAT v2
* Website: https://securityrat.github.io/
* @author: dkefer
*/

/**
* Requirements are organized in different sets. 
* These define also the structure of contained requirements. 
* Selecting a suitable requirement set is the initial step when creating a 'case'.
*/
entity RequirementSet {
	name String required,
    description TextBlob,
    showOrder Integer,
    active Boolean required
}

/**
* The 'core' part of a particular requirement. 
*/
entity Skeleton {
	name String required,
    description TextBlob,
    showOrder Integer,
    active Boolean required
}


/**
* Describes one group/collection of requirement attributes.
* E.g. 'Criticality' for Low, Medium, High.
*/
entity AttributeKey {
	name String required,
    description TextBlob,
    type AttributeType required,
    showOrder Integer,
    active Boolean required
}

/**
* Every requirement can be classified in many ways 
* according to different attributes.
*/
entity Attribute {
	name String required,
    description TextBlob,
    showOrder Integer,
    active Boolean required
}

/**
* Describes properties of one type of a requirement extension.
*/
entity ExtensionKey {
	name String required,
    description TextBlob,
    section ExtensionSection required,
    type ExtensionType,
    showOrder Integer,
    active Boolean required
}

/**
* Requirement extension (extending the requirement skeleton). 
*/
entity Extension {
	content TextBlob required,
    description TextBlob,
    showOrder Integer,
    active Boolean required
}

/**
* Implements ternary relation of req. skeleton, attribute an extension. 
* Requirement extension can be added to a skeleton if a particular attribute is set. 
*/
entity SkAtEx {
}

/**
* Initial set of possible attribute types.
* FE_TAG: Enables seleting of requirements while working with a particular 'case'. 
* PARAMETER: Serves for filtering of relevant requirements in order to define a 'case'.
* CATEGORY: Requirements are organized in categories. 
*/
enum AttributeType {
	FE_TAG, PARAMETER, CATEGORY
}

/**
* An extension can be placed in two sections:
* STATUS: Describes how a requirement is handled in a particular case.
* ENHANCEMENT: Adds extra information to a requirement skeleton, optionally according to properties selected.
*/
enum ExtensionSection {
	STATUS, ENHANCEMENT
}

/**
* An extension can have either one of predefined values or an arbitrary one. 
*/
enum ExtensionType {
	ENUM, FREETEXT
}



relationship OneToMany {
	RequirementSet{attributeKey(name)} to AttributeKey{requirementSet(name)} ,
    RequirementSet{skeleton(name)} to Skeleton{requirementSet(name)},
    RequirementSet{extensionKey(name)} to ExtensionKey{requirementSet(name)},
    AttributeKey{attribute(name)} to Attribute{attributeKey(name)},
    ExtensionKey{extension(content)} to Extension{extensionKey(name)},
	Skeleton{skAtEx} to SkAtEx{skeleton(name)},
    Attribute{skAtEx} to SkAtEx{attribute(name)},
    Extension{skAtEx} to SkAtEx{extension(content)} 
}

relationship ManyToOne {
	Attribute{parent(name)} to Attribute
}


filter *
paginate * with infinite-scroll
microservice * with requirementManagement
```
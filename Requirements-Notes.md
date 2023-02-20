# General Requirement Statement Notes
## Product and Process Requirements
**Product Requirements:** Product requirement is a need or constraint on the software to be developed.

**Process Requirements:** Constraint on the development of the software

## Functional and Nonfunctional Requirements
**Functional Requirements:** Describe the functions that the software is suppose to execute. The behavior that the product should do or support.

**Non-Functional Requirements:** How well a product should do them. The quality factor of the product. Known as the constrain or the quality requirements.

## Requirements Construct
From 29148-2018 Section 5.2.4
Well formed stakeholder requirements, system requirements and system element requirement shall be developed.
Well formed specific requirements contain one or more of these:
* IT shall be met or possessed by a system to solve a problem, achieve an objective or address a stakeholder concern
* Qualified by measurable conditions
* Bounded by constaints
* Defines the performance of the system when used by a specific stakeholder or corresponding capability of the system, but not a capability of the user, operator or other stakeholder
* IT can be verified

This is intended to distinguish the difference between requirements and the attributes of the requirements.
Statement that translates a need and its associated constraints and conditions. Requirements shall state the subject of the requirements which are the system , the software, etc. It also states what shall be down and the constraint on the system.

KEywords and terms that signal a requirement should contain one of these:
* Mandatory binding provisions and use 'shall'
* Non-requirements use verbs such as are, is, and was. 'must' should be avoided
* Statements of fact, futurity, or a declaration of purpose are not mandatory and should use 'will'
* Preferences or goals are desired, non mandatory, non binding provision and use 'should
* Suggestions or allowances are non-mandatory, non-binding provisions and use 'may'
* Positive statement and avoid negative requirements such as 'shall not'
* Use active void
* avoid using terms such as "shall be able to"

**Constraint**
Constraints restrict the design solution or implementation of the system engineering process.
* Interfaces to already existing systems where interface cannot be changed
* Physical size limitation
* Laws of a particular country
* Available duration or budget
* Pre-existing technology platform
* Maintenance constraint
* User or operator capabilities and limitations

## Characteristics of individual requirements

**Necessary:** Defines an essential capability, characteristic, constraint and or quality factor. If this doesn't exist a deficiency in these categories will exist which cannot be fulfilled by implementation other requirements.

**Appropriate:** The specific intent and amount of detail of the requirement is appropriate to the level of the entity to which it refers( level of abstraction appropriate to the level of entity). Avoid unnecessary constraints on the architecture or design.

**Unambiguous:** Requirement is state in such a way so that it can be interpreted in only one way. Simple and easy to understand.

**Complete:** Sufficiently describe the necessary capability, characteristic, constraint or quality factor to meet needs without other information to understand.

**Singular:** Each requirement has a single capability, characteristic, constraint or quality factor.

**Feasible:** Realized within system constraints with acceptable risk

**Verifiable:** Structured and worded that its realization can be proven to the customer's satisfaction at the level of requirements exists.

**Correct:** Accurate representation of the user need from which it is transformed

## Requirements language criteria

Requirements should state 'what' is needed not 'how'. Should not include design decisions for it. 
Vague and general terms shall be avoided, which could result in requirements that are often difficult or even impossible to verify or may allow for multiple interpretations.
* Superlatives
* Subjective language
* Vague pronouns
* Ambiguous terms such as adverbs and adjectives
* Open-ended, non-verifiable terms
* Comparative phrases
* Loopholes
* Terms that imply totality
* Incomplete references

## Requirements attributes
Well-formed requirements should include descriptive attributes defined to assist in identifying relevant requirements and to help in understanding and managing the requirements. 

Examples of requirements attributes:

**Identification:** Should be uniquely identified whether it be number, name tag, mnemonic.
**Version Number:**  Make sure correct version of the requirements is being implemented as well as to provide the indication of the volatility of the requirements
**Owner:** Person or organization that maintains the requirement, the person who has the right to say something about requirements and approve changes
**Stakeholder Priority:** The priority of each requirement should be identified which may be established through consensus process among the stakholders. 
**Risk:** Risk value is assigned to each requirement based on risk factors. 
**Rationale:** The rationale for establishing each requirement should be captured
**Difficulty:** Difficulty for each requirements should be noted. Provides additional context in terms of requirements breath and affordability .
**Type:** Requirements vary in intent and in the kinds of properties they represents. 

Examples of requirements type attributes

**Functional/Performance:** Functional requirements describe the system or system element functions or tasks to be performed by the system. Performance is an attribute of function, while performance requirements is an incomplete requirements

**Interface:** Interface requirements are definitions of how the system is required to interact with external systems or how system elements within the system. These can include human elements, interact with each other

**Process Requirements:** Stakeholder requirements imposed through the contract of statement of work. These can include policies, laws, environments, administrative requirements, supplier, and specific work directives. 

**Quality Requirements:** Should be identified prior to imitating the requirements activities, tailored towards the system being developed. The quality of the product, non-functional.

**Usability/Quality-in-Use Requirements** Provide the basis for the design and evaluation of systems to meet the user needs. They are developed in conjunction with the overall requirements specification of a system. 

# Sample Requirement Statement
The scheduling system shall display the receipt/details of the appointment for the user after clicking the confirmation button. 

## Characteristics of this individual requirements

**Verifiable:** The requirement can be proven to the when they customer confirms their appointment. 

**Necessary:** Defines an essential part of the scheduling system.

**Feasible:** It is possible to create this screen as it will just change the user's menu to where it confirms the appointment.  

## Requirements language criteria

The requirement statement written avoids superlatives, subjective languages, vague pronouns, ambiguous terms, non-verifiable terms, comparative phrases, loopholes, implying totality.

## Requirements attributes

**Identification:** confirmation-screen

**Stakeholder Priority:**  High priority - Important for the user to know the details of their appointment. 

**Type:**  Product requirement - It is a part of the system that needs to be developed and is not a constraint on the development process of the product.

**Difficulty** Easy - Displays all the details of the appointment. 
# General Requirement Statement Notes
## Product and Process Requirements
SWEBOK 1.2
* Process requirements are used to set standards that will be followed throughout the development of the software. They are used to reduce potential faults while going through the product life cycle. 
* Product requirements are related to needs or constraints on the product itself.
## Functional and Nonfunctional Requirements
SWEBOK 1.3
* Functional - Describes what the software will or will not do.
* Nonfunctional - Describes how or to what constraint the software can perform.
## Requirements Construct
29148-2018 5.2.4

The requirements construct is used to build better requirements that are able to validate to properly capture stakeholder needs.
* it shall be met or possessed by a system to solve a problem, achieve an objective, or address a stakeholder concern;
* it is qualified by measurable conditions;
* it is bounded by constraints;
* it defines the performance of the system when used by a specific stakeholder or the corresponding capability of the system, but not a capability of the user, operator, or other stakeholders; and
* it can be verified (e.g., the realization of the requirement in the system can be demonstrated). 

Requirements should be in natural language, and the statement should include a subject and a verb. [Condition][Subject][Action][Object][Constraint] They should comply to the following rules.
* Requirements are mandatory binding provisions and use 'shall'.
* Non-requirements, such as descriptive text, use verbs such as ‘are’, ‘is’, and ‘was’. It is best to avoid using the term ‘must’, due to potential misinterpretation as a requirement.
* Statements of fact, futurity, or a declaration of purpose are non-mandatory, non-binding provisions and use 'will'. 'Will' can also be used to establish context or limitations of use.
* Preferences or goals are desired, non-mandatory, non-binding provisions and use 'should'. They are not requirements.
* Suggestions or allowances are non-mandatory, non-binding provisions and use 'may'.
* Use positive statements and avoid negative requirements such as ‘shall not’.
* Use active voice: avoid using passive voice, such as ’it is required that’.
* Avoid using terms such as ‘shall be able to’.
## Characteristics of individual requirements
29148-2018 5.2.5

The following characteristics shall be possessed by each requirement
* Necessary - The requirement defines an essential capability, characteristic, constraint, and/or quality factor.
* Appropriate - Requirements contain the correct amount of detail. Too much would lead to unnecessary details that would either be unused or misdirect the project. Information may still be important but more appropriate in a different document.
* Unambiguous - The requirement is stated in such a way so that it can be interpreted in only one way. The requirement is stated simply and is easy to understand.
* Complete - The requirement sufficiently describes the necessary capability, characteristic, constraint, or quality factor to meet the entity need without needing other information to understand the requirement.
* Singular - The requirement states a single capability, characteristic, constraint, or quality factor.
* Feasible - The requirement can be realized within system constraints (e.g., cost, schedule, technical) with acceptable risk.
* Verifiable - The requirement is structured and worded such that its realization can be proven (verified) to the customer’s satisfaction at the level the requirements exists. Verifiability is enhanced when the requirement is measurable.
* Correct. The requirement is an accurate representation of the entity need from which it was transformed.
* Conforming. The individual items conform to an approved standard template and style for writing requirements, when applicable.
## Requirements language criteria
29148-2018 5.2.7

Requirements state what is needed, not how it is implemented. Vague terms are avoided as they add ambiguity and make the verification process more difficult. terms to avoid include
* superlatives (such as 'best', 'most');
* subjective language (such as 'user friendly', 'easy to use', 'cost effective');
* vague pronouns (such as 'it', 'this', 'that');
* ambiguous terms such as adverbs and adjectives (such as 'almost always', 'significant', 'minimal') and ambiguous logical statements (such as ‘or’, ‘and/or’);
NOTE 1 Consider multiple requirements when encountering terms such as ‘or’, ‘and’, or ‘and/or’.
* open-ended, non-verifiable terms (such as 'provide support', 'but not limited to', 'as a minimum');
* comparative phrases (such as 'better than', 'higher quality');
* loopholes (such as 'if possible', 'as appropriate', 'as applicable');
* terms that imply totality (such as ‘all’, ‘always’, ‘never’, and ‘every’);
NOTE 2 It is very difficult to verify such requirements.
* incomplete references (not specifying the reference with its date and version number; not specifying just the applicable parts of the reference to restrict verification work).
## Requirements attributes
29148-2018 5.2.8

Attribute information should be descriptive information to assist in identifying the requirement. Attributes should include:
* Identification
* Version Number
* Owner
* Stakeholder priority
* Risk
* Rationale
* Difficulty
* Type

and can have the type attributes of:
* Functional/Nonfunctional
* Interface
* Process Requirements
* Quality Requirements
* Usability/Quality-in-use Requirments
* Human Factor Requirements

# Sample Requirement Statement
The system shall allow a parent to see past data from 5 years back or when the client joined the company (whichever is shortest) of their child's behavior, if they are authorized.
## Characteristics of this individual requirement
* Necessary - The requirement is needed to state a function of the system.
* Appropriate - The requirement doesn't state anything about how something needs to be done, just what needs to be done.
* Unambiguous - The requirement can only be interpreted one way.
* complete - Capability and constraints are in place to remove ambiguity.
* Singular - The requirement only addresses one capability for one stakeholder.
* Feasible - the requirement should be easily implemented. 
* Verifiable - This requirement can be black-box tested after implementation. 
* Correct - The requirement was pulled from business elicitation.
* conforming - conforms to the functional requirement syntax.
## Requirements language criteria
The requirement is in plain natural language whilst avoiding all unbounded and ambiguous terminology.
## Requirements attributes
* Id: Client-1.1.1
* Priority: High
* Type: Functional product requirement. the requirement does not contain any performance requirements within it


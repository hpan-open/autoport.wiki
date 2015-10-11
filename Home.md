# Autport WIki - Main Topical Index

## Concepts - Academia

* **Concept: Port (Software)**

    * Desnos, N., Vauttier, S., Urtado, C., & Huchard, M. (2006). _[Automating the Building of Software Component Architectures](http://www.lgi2p.ema.fr/~urtado/Papers/EWSA06.pdf)_. In V. Gruhn & F. Oquendo (Eds.), Software Architecture: 3rd European Workshop on Software Architectures, Languages, Styles, Models, Tools, and Applications (EWSA), Revised selected papers (Vol. 4344, pp. 228–235). Springer. [[Catalog Entry at Mendeley](https://www.mendeley.com/research/automating-building-software-component-architectures/)] 

* **Concept: Component-Based Architectures**

    * Survey of Component Systems (Non-OS)
        * CORBA Component Model
        * OSGi
        * ASF Maven
        * Quicklisp
        * Ruby Gems
        * Lua Rocks
        * CPAN

    * Survey of Software Distirbution Systems for Operating System Packages
        * FreeBSD Ports
        * FreeBSD `pkgng`
        * Debian Packages
        * Redhat Package Manager
        * Cygwin Ports
        
    * Survey of Software Distribution Systems for Mobile Apps
        * Google Play - Android App Store
        * iTunes App Store
        * BlackBerry App World

## Topics - Tools - Port Build Automation - FreeBSD

* Concept: Process _Jails_ in the FreeBSD OS
* Application: Poudriere
* Appliation: Ezjail

## Topics - Development

* **Topic: Common Lisp (CLtL2) Development on FreeBSD**
    * Topic: Embeddable Common Lips (ECL)
    * Topic: Steel Bank Common Lisp (SBCL)
* **Topic: Data Persistence**
    * Topic: Applications of XML as a Data Records Format
    * Topic: Applications of JSON as a Data Records Format
    * Topic: HypersonicSQL
* **Topic: Knowledge Management**
    * Topic: Knowledge Interchange Format (KIF) (Historic/Informative)
        * Thesis: Knowledge Representation with KIF as an Ontology Encoding Syntax
        * See Also (Contemporary/Informative)
            * Topic: Common Logic
            * Topic: Ontology Definition Metamodel (ODM)
    * Topic: Resource Description Framework (RDF)
        * Topic: RDF Abstract Data Model
            * Lexicon - Concepts: Tries, Tuples, Nodes, Resources, and Resource Properties
            * Application Concept: Reifying Tuples
        * Topic: RDF Schema (RDFS)
            * Format: XML Schema, as extended by RDF Schema
            * Concept: RDF Schema onto the RDF Abstract Data Model
        * Topic: SPARQL
            * Topic: SPARQL Query Syntax
            * Thesis: Towards an Abstract Service Model of SPARQL as a Query Service onto RDF Graphs
        * Topic: Web Ontology Language (OWL)
            * Topic: OWL as an RDF Schema
            * Topic: Manchester Syntax as an Ontology Encoding Syntax for OWL
            * Topic: Knowledge Representation with OWL Ontologies - Reference
                * OWL 'Class' [Metaclass - RDFS]
                * OWL 'Property' Metaclasses [RDFS]
                    * OWL 'Object Property' [Metaclass - RDFS]
                    * OWL 'Datatype Property' [Metaclass - RDFS]
                    * OWL 'Annotation Property' [Metaclass - RDFS]
                * Common Ontologies in OWL - Technical Knowledge Management
                    * Topic: Wines, Cheeses, and Pizzas (Examples/Tutorial)
                    * Topic: Simple Knowledge Organization System (SKOS) [RDF Schema]
                    * Topic: Friend of a Friend (FOAF) [RDF Schema]
                    * Description of a Project (DOAP)[RDF Schema]
                * Uncommon Ontologies in OWL - Social Applications in Security Knowledge Management 
                    * References TBD (Contexts: MES, Policing, Counternarcotics, Counterterrorism, Counterespionage, Cybersecurity. Ed. Note: Very serious resources)
                    * See also:
                        * Technical Concept, _Principal of Least Privilege_
                        * Social Concept, _Intellectual Property_
                        * Social Concept, _International Trade_
                            * Social Concept, _International Trade Restrictions_
                            * Social Concept, UN _Sustainable Development Goals_ (SDG) post2015/agenda2030
                * Common Ontologies in OWL - Anthropology, Archaeology, Historiography, and the Visual Arts
                        * Getty Thesaurus
                        * OCHRE
                        * ... (Ed. Note: Must scour own Evernote notes)
                * Application Concept / Thesis: Annotating Property Assertions for Meta-Reference and Peer Review
                    * Application: Annotating Property Assertions with Bibliographical Reference Source Data
                    * Application: Annotating Property Assertions for Record Keeping - Ontology as Network Communication Service 
                        * Concept: Domain Principals (Ed. Note: cf. Kerberos)
                        * Concept: _Blame_ Annotations (context: Changeset Repositories)
                        * Concept: Service logging data
                        * Concept: Provenance 
                        * Concept: Discrete trust models (Ed. Note: cf. X.509, PKI)
             * Philosophical Concepts: Knowledge, Knowledge Resources, Knowledge Encoding Methods, Information Theory
         * ...
* **Topic: Technical Documentation**
    * Topic: Darwin Information Typing Architecture (DITA)
    * Topic: DocBook
* **Topic: Autoport**
    * Anecdote: Autport originally was designed as a shell scripted utility, towards two primary design goals:
        1. a goal of making it _slightly more convenient_ to apply Poudriere in automation of software port builds. 
        2. a goal for creating individual _port lists_ for application onto singular _network peer profiles_, ideally as to be applied in parallel with Augeaus for automation of software package construction, software distribution, and software configuration in a context of a small office / home office (SOHO) local area network (LAN)
        * After initial review of the Autport source code at "Milestone 0", the original Autoport shell scripts model have been by-in-large _postponed_ in development, in lieu of developing:
           1. a broader documentation with regards to the FreeBSD operating system
           2. a broader and more serious design for Autport as a component of a management information system (MIS) model for software distribution within a SOHO LAN/cloud services network, furthermore as to provide normative, LAN-local _provenance_ services with regards to issue tracking, design analysis, and software development onto the free/open source _State of the Art_
           3. a baseline for technical documentation services, onto DITA, Java(R), a Common Object Request Broker (CORBA) communication services architecture, and the FreeBSD operating system
    * Autoport - Software Component Projects
        * {Autport Design Mastering Project](https://github.com/hpan-open/autoport)
        * [Autport Management Schema](https://github.com/hpan-open/autoport-mgmt-schema)
        * Autoport - Documentation ([This Wiki](https://github.com/hpan-open/autoport/wiki/))
    * Corresponding Projects (Documentation TBD)
        * GRANITENET
            * GRANITELAN
            * GRANITESDN
        * Area Sigma DevOps Services Model 
        * PANOS
        * FELDSPAR
        * Hardpan Tech - Library, Web Store, and Documentation Services Project

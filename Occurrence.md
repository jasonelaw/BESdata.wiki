The Occurrence object records the existence of an Organism (sensu http://rs.tdwg.org/dwc/terms/Organism) at a particular place at a particular time. The BESdata Occurrence object is essentially a one to one mapping of the [Darwin Core](https://dwc.tdwg.org/) [Occurrence](	http://rs.tdwg.org/dwc/terms/Occurrence), [Organism](http://rs.tdwg.org/dwc/terms/Organism) and [Identification](http://rs.tdwg.org/dwc/terms/Identification), and [Taxon](http://rs.tdwg.org/dwc/terms/Taxon) terms. This mapping is sufficient for current BES Occurrence records because the observational protocols employed by BES result in the observation of an organism once with a single identification, even though Darwin Core is much more flexible than this.

Attributes
| Name | Identifier | Description |
|---|---|---|
| Event Identifier | event_id | |
| Start Time | start_time | |
| End Time | end_time | |
| Organism Count | count | |
| Organism Quantity | quantity | An alternative amount for quantity of organisms (CFU, % cover, stem count, etc) |
| Quantity Type | quantity_type | The type of the Organism Quantity |
| Life Stage | life_stage | |
| Behavior | behavior | |
| Taxon | taxon | |
| Identified By | identfied_by | |

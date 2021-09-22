A Monitoring Location is an artefact of an observational process. They are used to sample some feature (river, sewer, air, etc) and provide documentation of the observation process. For example, a Monitoring Location on a lake may record where on the lake a water quality sensor is deployed. A Monitoring Location is not always necessary; an observation can sometimes be made directly of a feature that is the target of observational process. For example, a model may be used to estimate the average surface temperature of the lake. In this case, no sampling is done and a Monitoring Location is not necessary (a representation of the lake may be referenced directly).

Attributes:
| Name | Identifier | Description |
|---|---|---|
| _Location Identifier_ | (`location_code`) | A string that uniquely identifies a Monitoring Location 
| _Location Type_ | (`location_type`) | The type of feature that the Monitoring Location samples
| Location Name | (`location_name`) | A human readable name used to refer to the Monitoring Location
| Location Description | (`location_description`) | A text description of the Monitoring Location. It may describe the establishment, location, or other details of use to a data user or monitoring program staff.
| X | (`x`) | A horizontal axis coordinate for the Monitoring Location
| Y | (`y`) | A vertical axis coordinate for the Monitoring Location 
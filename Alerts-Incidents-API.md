# Alerts/Incidents API Overview
## Alerts
This API allows you to update and retrieve alert data from your Incident Management instance.

The alerts endpoint enables you to retrieve and update alerts. You can also determine the frequency of new alerts over time.

An alert is a unique event as identified by Incident Management. Incident Management ingests raw events, eliminates duplicates, and creates an alert object for each unique event. Alert objects are mostly "read-only," except for updating the owner and status. For this reason, most supported operations are GETs.
### Related topics
Refer to the Incident Management Documentation for more information on these topics:
* [Events, alerts, and incidents](https://docs.moogsoft.com/moogsoft-cloud/en/events,-alerts,-and-incidents.html)
* [Deduplicate events to reduce noise](https://docs.moogsoft.com/moogsoft-cloud/en/deduplicate-events-to-reduce-noise.html)
* [Customize event deduplication](https://docs.moogsoft.com/moogsoft-cloud/en/customize-event-deduplication.html)
* [Understand alerts and alert details](https://docs.moogsoft.com/moogsoft-cloud/en/understand-alerts-and-alert-details.html)

## Incidents
This API also allows you to retrieve and update incidents. You can determine the incident count based on search criteria and the number of changes to one or more incidents within a specified time window. You can set and update an incident's assignee, status, and priority, and add comments.

An incident is a cluster of alerts that all relate to the same issue. The following steps describe how Incident Management creates incidents:

1. The Correlation Engine examines each new alert and compares it to all open incidents.
1. If the Correlation Engine finds that an alert and an open incident are similar (based on a correlation definition), it adds the alert to that incident.
1. If the Correlation Engine finds no correlation with any open incident, it creates a new incident and adds that alert.

You can create your own correlation definitions, based on the needs of your organization, that determine whether an alert is correlated with any open incident. If you have multiple definitions, the Correlation Engine might add the same alert to multiple incidents.

### Related topics
Refer to the Incident Management Documentation for more information on these topics:
* [Correlate alerts into incidents](https://docs.moogsoft.com/moogsoft-cloud/en/correlate-alerts-into-incidents.html)
* [Define additional correlations](https://docs.moogsoft.com/moogsoft-cloud/en/defining-correlations.html)
* [Understand incidents and incident details](https://docs.moogsoft.com/moogsoft-cloud/en/understand-incidents-and-incident-details.html)
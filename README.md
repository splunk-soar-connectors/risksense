# RiskSense

Publisher: RiskSense <br>
Connector Version: 1.0.0 <br>
Product Vendor: RiskSense <br>
Product Name: RiskSense Platform <br>
Minimum Product Version: 4.8.24304

This app integrates with the RiskSense platform to perform investigative and generic actions to detect and monitor vulnerabilities across the entire attack surface, hosts and applications, using RiskSense's inherent intelligence-driven risk analytics to manage and control an organization's cyber risk

### Configuration variables

This table lists the configuration variables required to operate RiskSense. These variables are specified when configuring a RiskSense Platform asset in Splunk SOAR.

VARIABLE | REQUIRED | TYPE | DESCRIPTION
-------- | -------- | ---- | -----------
**base_url** | required | string | Base URL (Example: https://platform.risksense.com/api/v1) |
**verify_server_cert** | optional | boolean | Verify server certificate |
**client_name** | required | string | Client name |
**api_key** | required | password | API token |
**number_of_retries** | optional | numeric | Maximum number of retries to attempt |
**backoff_factor** | optional | string | Backoff factor (type: float) |

### Supported Actions

[test connectivity](#action-test-connectivity) - Validate the asset configuration for connectivity using supplied configuration <br>
[list users](#action-list-users) - List all the users <br>
[list tags](#action-list-tags) - List all the tags <br>
[list hosts](#action-list-hosts) - List all the hosts <br>
[list apps](#action-list-apps) - List all the applications <br>
[list unique findings](#action-list-unique-findings) - List all the unique findings <br>
[list host findings](#action-list-host-findings) - List all the host findings <br>
[list filter attributes](#action-list-filter-attributes) - List all the filter attributes of a given asset type <br>
[get hosts](#action-get-hosts) - Fetch the details for the host(s) for the given host name or host ID <br>
[get host finding](#action-get-host-finding) - Fetch the details for the single host finding for the given host finding ID <br>
[get app](#action-get-app) - Fetch the details for the single app for the given app ID <br>
[list vulnerabilities](#action-list-vulnerabilities) - List all the vulnerabilities <br>
[tag asset](#action-tag-asset) - Tag the assets that are fetched using the filter

## action: 'test connectivity'

Validate the asset configuration for connectivity using supplied configuration

Type: **test** <br>
Read only: **True**

#### Action Parameters

No parameters are required for this action

#### Action Output

No Output

## action: 'list users'

List all the users

Type: **investigate** <br>
Read only: **True**

#### Action Parameters

PARAMETER | REQUIRED | DESCRIPTION | TYPE | CONTAINS
--------- | -------- | ----------- | ---- | --------
**max_results** | optional | Maximum number of users to return (Default: 1000) | numeric | |

#### Action Output

DATA PATH | TYPE | CONTAINS | EXAMPLE VALUES
--------- | ---- | -------- | --------------
action_result.parameter.max_results | numeric | | 5 |
action_result.data.\*.error_users.\*.cause | string | | Internal Server Error |
action_result.data.\*.error_users.\*.code | numeric | | 500 |
action_result.data.\*.error_users.\*.errorRefId | string | | 65983f29-a7cd-4d33-a019-8e220fbdd261 |
action_result.data.\*.error_users.\*.id | string | `risksense owner id` | 75 |
action_result.data.\*.users.\*.attribute1value | string | | |
action_result.data.\*.users.\*.attribute2value | string | | |
action_result.data.\*.users.\*.authority | string | | ROLE_ADMIN |
action_result.data.\*.users.\*.clientId | numeric | | 747 |
action_result.data.\*.users.\*.clientRoles.\*.clientId | numeric | | 747 |
action_result.data.\*.users.\*.clientRoles.\*.expiresOn | string | | |
action_result.data.\*.users.\*.clientRoles.\*.label | string | | Manager |
action_result.data.\*.users.\*.clientRoles.\*.roleId | string | | ROLE_ADMIN |
action_result.data.\*.users.\*.email | string | `email` | mark.fidel@risksense.com |
action_result.data.\*.users.\*.expirationDate | string | | |
action_result.data.\*.users.\*.firstName | string | | Mark |
action_result.data.\*.users.\*.id | numeric | `risksense owner id` | 75 |
action_result.data.\*.users.\*.lastLogin | string | | 2020-03-02T21:16:18 |
action_result.data.\*.users.\*.lastLoginIp | string | `ip` | 208.45.186.90 |
action_result.data.\*.users.\*.lastName | string | | Fidel |
action_result.data.\*.users.\*.multiClientUser | boolean | | True False |
action_result.data.\*.users.\*.phoneNumber | string | | 5052179422 |
action_result.data.\*.users.\*.readOnly | boolean | | True False |
action_result.data.\*.users.\*.samlEnabled | boolean | | True False |
action_result.data.\*.users.\*.username | string | `user name` | mfidel |
action_result.data.\*.users.\*.uuid | string | | 11e98735-66a9-2cba-aedf-06a886530c0e |
action_result.status | string | | success failed |
action_result.message | string | | Number of error users: 0, Number of users: 60 |
action_result.summary.number_of_error_users | numeric | | 0 |
action_result.summary.number_of_users | numeric | | 60 |
summary.total_objects | numeric | | 1 |
summary.total_objects_successful | numeric | | 1 |

## action: 'list tags'

List all the tags

Type: **investigate** <br>
Read only: **True**

#### Action Parameters

PARAMETER | REQUIRED | DESCRIPTION | TYPE | CONTAINS
--------- | -------- | ----------- | ---- | --------
**max_results** | optional | Maximum number of tags to return (Default: 1000) | numeric | |

#### Action Output

DATA PATH | TYPE | CONTAINS | EXAMPLE VALUES
--------- | ---- | -------- | --------------
action_result.parameter.max_results | numeric | | 200 |
action_result.data.\*.error_tags.\*.cause | string | | Internal Server Error |
action_result.data.\*.error_tags.\*.code | numeric | | 500 |
action_result.data.\*.error_tags.\*.errorRefId | string | | 65983f29-a7cd-4d33-a019-8e220fbdd261 |
action_result.data.\*.error_tags.\*.id | string | | 244478 |
action_result.data.\*.tags.\*.color | string | `risksense tag color` | #dd8361 |
action_result.data.\*.tags.\*.created | string | | 2019-04-24 |
action_result.data.\*.tags.\*.daysRemaining | numeric | | 0 |
action_result.data.\*.tags.\*.description | string | | This is a test description for the tag |
action_result.data.\*.tags.\*.dueDate | string | | |
action_result.data.\*.tags.\*.id | numeric | | 215551 |
action_result.data.\*.tags.\*.locked | boolean | | True False |
action_result.data.\*.tags.\*.name | string | `risksense tag name` | Data_Center_1 |
action_result.data.\*.tags.\*.openFindingCount | numeric | | 13783 |
action_result.data.\*.tags.\*.owner | string | | HK |
action_result.data.\*.tags.\*.percentageComplete | numeric | | 4.9 |
action_result.data.\*.tags.\*.priority | numeric | | |
action_result.data.\*.tags.\*.readOnly | boolean | | True False |
action_result.data.\*.tags.\*.startDate | string | | |
action_result.data.\*.tags.\*.totalFindingCount | numeric | | 14487 |
action_result.data.\*.tags.\*.type | string | | LOCATION |
action_result.data.\*.tags.\*.updated | string | | 2020-05-18 |
action_result.status | string | | success failed |
action_result.message | string | | Number of tags: 174, Number of error tags: 1 |
action_result.summary.number_of_error_tags | numeric | | 1 |
action_result.summary.number_of_tags | numeric | | 174 |
summary.total_objects | numeric | | 1 |
summary.total_objects_successful | numeric | | 1 |

## action: 'list hosts'

List all the hosts

Type: **investigate** <br>
Read only: **True**

<ul><li>The <b>fieldname</b>, <b>operator</b>, <b>value</b>, and <b>exclusivity</b> parameters are used to create a filter. So, the length of these four parameters must be the same.</li><li>Similarly, a sorting direction is required for a host attribute that is used for sorting. So, the length of <b>sort_by</b> and <b>sort_direction</b> parameters must be the same.</li></ul>

#### Action Parameters

PARAMETER | REQUIRED | DESCRIPTION | TYPE | CONTAINS
--------- | -------- | ----------- | ---- | --------
**fieldname** | optional | Host attributes to filter the results (allows comma-separated) | string | |
**operator** | optional | Operators to be applied on the provided fieldnames (allows comma-separated) | string | |
**value** | optional | Values for the respective fieldnames (allows JSON formatted list) | string | |
**exclusivity** | optional | This parameter allows the user to determine whether to fetch the results that are matching the filter criteria (defined by the Fieldname, Operator, and Value parameter) or to fetch the results that are not matching the filter criteria | string | |
**sort_by** | optional | Host attributes to sort the results (allows comma-separated) | string | |
**sort_direction** | optional | Sort direction values for the respective host attributes in sort by parameter (allows comma-separated) | string | |
**page** | optional | Index of the starting page to fetch the results (Default: 0) | numeric | |
**max_results** | optional | Maximum number of hosts to return (Default: 1000) | numeric | |

#### Action Output

DATA PATH | TYPE | CONTAINS | EXAMPLE VALUES
--------- | ---- | -------- | --------------
action_result.parameter.exclusivity | string | | true, false |
action_result.parameter.fieldname | string | | hostName, rs3 |
action_result.parameter.max_results | numeric | | 5 |
action_result.parameter.operator | string | | LIKE, EXACT |
action_result.parameter.page | numeric | | 0 |
action_result.parameter.sort_by | string | | rs3 |
action_result.parameter.sort_direction | string | | ASC |
action_result.parameter.value | string | | ["10.48.", "850"] |
action_result.data.\*.error_hosts.\*.cause | string | | Internal Server Error |
action_result.data.\*.error_hosts.\*.code | numeric | | 500 |
action_result.data.\*.error_hosts.\*.errorRefId | string | | 65983f29-a7cd-4d33-a019-8e220fbdd261 |
action_result.data.\*.error_hosts.\*.id | string | `risksense host id` | 3671930 |
action_result.data.\*.hosts.\*.clientId | numeric | | 747 |
action_result.data.\*.hosts.\*.configurationManagementDB.\*.key | string | | busines_criticality |
action_result.data.\*.hosts.\*.configurationManagementDB.\*.label | string | | Asset Criticality |
action_result.data.\*.hosts.\*.configurationManagementDB.\*.nestedFields.\*.key | string | | connectorName |
action_result.data.\*.hosts.\*.configurationManagementDB.\*.nestedFields.\*.label | string | | Connector Name |
action_result.data.\*.hosts.\*.configurationManagementDB.\*.nestedFields.\*.nestedFields.\*.key | string | | uniqueId |
action_result.data.\*.hosts.\*.configurationManagementDB.\*.nestedFields.\*.nestedFields.\*.label | string | | Unique Id |
action_result.data.\*.hosts.\*.configurationManagementDB.\*.nestedFields.\*.nestedFields.\*.order | numeric | | 0 |
action_result.data.\*.hosts.\*.configurationManagementDB.\*.nestedFields.\*.nestedFields.\*.value | string | | |
action_result.data.\*.hosts.\*.configurationManagementDB.\*.nestedFields.\*.order | numeric | | 0 |
action_result.data.\*.hosts.\*.configurationManagementDB.\*.nestedFields.\*.value | string | | cmdb test |
action_result.data.\*.hosts.\*.configurationManagementDB.\*.order | numeric | | 1 |
action_result.data.\*.hosts.\*.configurationManagementDB.\*.value | string | | |
action_result.data.\*.hosts.\*.criticality | numeric | | 1 |
action_result.data.\*.hosts.\*.discoveredByRS | boolean | | True False |
action_result.data.\*.hosts.\*.discoveredOn | string | | 2017-09-20 |
action_result.data.\*.hosts.\*.external | boolean | | True False |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.critical.filter | string | | [{"field":"vrr_group","exclusive":false,"operator":"EXACT","value":"critical","exclusiveType":null},{"field":"hostId","exclusive":false,"operator":"EXACT","value":"3671930","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.critical.subject | string | | hostFinding |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.critical.value | numeric | | 0 |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.high.filter | string | | [{"field":"vrr_group","exclusive":false,"operator":"EXACT","value":"high","exclusiveType":null},{"field":"hostId","exclusive":false,"operator":"EXACT","value":"3671930","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.high.subject | string | | hostFinding |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.high.value | numeric | | 0 |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.info.filter | string | | [{"field":"vrr_group","exclusive":false,"operator":"EXACT","value":"info","exclusiveType":null},{"field":"hostId","exclusive":false,"operator":"EXACT","value":"3671930","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.info.subject | string | | hostFinding |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.info.value | numeric | | 0 |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.low.filter | string | | [{"field":"vrr_group","exclusive":false,"operator":"EXACT","value":"low","exclusiveType":null},{"field":"hostId","exclusive":false,"operator":"EXACT","value":"3671930","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.low.subject | string | | hostFinding |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.low.value | numeric | | 0 |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.medium.filter | string | | [{"field":"vrr_group","exclusive":false,"operator":"EXACT","value":"medium","exclusiveType":null},{"field":"hostId","exclusive":false,"operator":"EXACT","value":"3671930","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.medium.subject | string | | hostFinding |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.medium.value | numeric | | 0 |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.total.filter | string | | [{"field":"hostId","exclusive":false,"operator":"EXACT","value":"3671930","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null},{"field":"vrr_group","exclusive":false,"operator":"IN","value":"critical,high,medium,low,info","exclusiveType":null}] |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.total.subject | string | | hostFinding |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.total.value | numeric | | 0 |
action_result.data.\*.hosts.\*.findingsDistribution.critical.filter | string | | [{"field":"hostId","exclusive":false,"operator":"EXACT","value":"3671930","exclusiveType":null},{"field":"severity_group","exclusive":false,"operator":"EXACT","value":"critical","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.hosts.\*.findingsDistribution.critical.subject | string | | hostFinding |
action_result.data.\*.hosts.\*.findingsDistribution.critical.value | numeric | | 0 |
action_result.data.\*.hosts.\*.findingsDistribution.high.filter | string | | [{"field":"hostId","exclusive":false,"operator":"EXACT","value":"3671930","exclusiveType":null},{"field":"severity_group","exclusive":false,"operator":"EXACT","value":"high","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.hosts.\*.findingsDistribution.high.subject | string | | hostFinding |
action_result.data.\*.hosts.\*.findingsDistribution.high.value | numeric | | 0 |
action_result.data.\*.hosts.\*.findingsDistribution.info.filter | string | | [{"field":"hostId","exclusive":false,"operator":"EXACT","value":"3671930","exclusiveType":null},{"field":"severity_group","exclusive":false,"operator":"EXACT","value":"info","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.hosts.\*.findingsDistribution.info.subject | string | | hostFinding |
action_result.data.\*.hosts.\*.findingsDistribution.info.value | numeric | | 0 |
action_result.data.\*.hosts.\*.findingsDistribution.low.filter | string | | [{"field":"hostId","exclusive":false,"operator":"EXACT","value":"3671930","exclusiveType":null},{"field":"severity_group","exclusive":false,"operator":"EXACT","value":"low","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.hosts.\*.findingsDistribution.low.subject | string | | hostFinding |
action_result.data.\*.hosts.\*.findingsDistribution.low.value | numeric | | 0 |
action_result.data.\*.hosts.\*.findingsDistribution.medium.filter | string | | [{"field":"hostId","exclusive":false,"operator":"EXACT","value":"3671930","exclusiveType":null},{"field":"severity_group","exclusive":false,"operator":"EXACT","value":"medium","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.hosts.\*.findingsDistribution.medium.subject | string | | hostFinding |
action_result.data.\*.hosts.\*.findingsDistribution.medium.value | numeric | | 0 |
action_result.data.\*.hosts.\*.findingsDistribution.total.filter | string | | [{"field":"hostId","exclusive":false,"operator":"EXACT","value":"3671930","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.hosts.\*.findingsDistribution.total.subject | string | | hostFinding |
action_result.data.\*.hosts.\*.findingsDistribution.total.value | numeric | | 0 |
action_result.data.\*.hosts.\*.group.hasGroupPermission | boolean | | True False |
action_result.data.\*.hosts.\*.group.id | numeric | | 7990 |
action_result.data.\*.hosts.\*.group.name | string | | Default Group |
action_result.data.\*.hosts.\*.groups.\*.hasGroupPermission | boolean | | True False |
action_result.data.\*.hosts.\*.groups.\*.id | numeric | | 7990 |
action_result.data.\*.hosts.\*.groups.\*.name | string | | Default Group |
action_result.data.\*.hosts.\*.hostName | string | `risksense host name` `host name` | 10.48.69.15 |
action_result.data.\*.hosts.\*.id | numeric | `risksense host id` | 3671930 |
action_result.data.\*.hosts.\*.ipAddress | string | `ip` | 10.48.69.15 |
action_result.data.\*.hosts.\*.isp | string | | |
action_result.data.\*.hosts.\*.lastFoundOn | string | | 2019-06-12 |
action_result.data.\*.hosts.\*.lastScanTime | string | | 2017-09-20T02:00:31 |
action_result.data.\*.hosts.\*.lastThreatTrendingOn | string | | |
action_result.data.\*.hosts.\*.lastVulnTrendingOn | string | | |
action_result.data.\*.hosts.\*.network.id | numeric | | 91513 |
action_result.data.\*.hosts.\*.network.name | string | | Blue |
action_result.data.\*.hosts.\*.network.type | string | | IP |
action_result.data.\*.hosts.\*.notes.\*.date | string | | 2019-12-30T11:35:41 |
action_result.data.\*.hosts.\*.notes.\*.note | string | | Testing note |
action_result.data.\*.hosts.\*.notes.\*.user.id | numeric | `risksense owner id` | 5969 |
action_result.data.\*.hosts.\*.notes.\*.user.name | string | | RS |
action_result.data.\*.hosts.\*.oldestOpenFindingWithThreatDiscoveredOn | string | | |
action_result.data.\*.hosts.\*.openCveCount | numeric | | 0 |
action_result.data.\*.hosts.\*.openRansomwareCount | numeric | | 0 |
action_result.data.\*.hosts.\*.openRceAndPeCount | numeric | | 0 |
action_result.data.\*.hosts.\*.openThreatCount | numeric | | 0 |
action_result.data.\*.hosts.\*.operatingSystemScanner.class | string | | Not Reported |
action_result.data.\*.hosts.\*.operatingSystemScanner.family | string | | Linux |
action_result.data.\*.hosts.\*.operatingSystemScanner.name | string | | Linux 2.4-2.6 / Embedded Device / F5 Networks Big-IP / Integrated Dell Remote Access Controller / Linux 2.4-2.6 / Embedded De... |
action_result.data.\*.hosts.\*.operatingSystemScanner.vendor | string | | Unknown |
action_result.data.\*.hosts.\*.ports.\*.id | numeric | | 42841176 |
action_result.data.\*.hosts.\*.ports.\*.number | numeric | | 4045 |
action_result.data.\*.hosts.\*.rs3 | numeric | | 850 |
action_result.data.\*.hosts.\*.sources.\*.name | string | | QUALYS |
action_result.data.\*.hosts.\*.sources.\*.scannerType | string | | |
action_result.data.\*.hosts.\*.sources.\*.uuid | string | | QUALYS_SCANNER |
action_result.data.\*.hosts.\*.srsLastScanTime | string | | |
action_result.data.\*.hosts.\*.tagIds | numeric | | 245017 |
action_result.data.\*.hosts.\*.tags.\*.category | string | | CUSTOM |
action_result.data.\*.hosts.\*.tags.\*.color | string | `risksense tag color` | #648d9f |
action_result.data.\*.hosts.\*.tags.\*.created | string | | 2020-05-15T04:40:47 |
action_result.data.\*.hosts.\*.tags.\*.description | string | | Tag Created for Nre |
action_result.data.\*.hosts.\*.tags.\*.id | numeric | | 244982 |
action_result.data.\*.hosts.\*.tags.\*.name | string | `risksense tag name` | Nre |
action_result.data.\*.hosts.\*.tags.\*.updated | string | | 2020-05-15T04:40:47 |
action_result.data.\*.hosts.\*.tickets.\*.connectorName | string | | Test JIRA |
action_result.data.\*.hosts.\*.tickets.\*.deepLink | string | | https://risksense.atlassian.net/browse/JINT-525 |
action_result.data.\*.hosts.\*.tickets.\*.detailedStatus | string | | |
action_result.data.\*.hosts.\*.tickets.\*.ticketNumber | string | | JINT-525 |
action_result.data.\*.hosts.\*.tickets.\*.ticketStatus | string | | To Do |
action_result.data.\*.hosts.\*.tickets.\*.type | string | | JIRA |
action_result.data.\*.hosts.\*.trending | boolean | | True False |
action_result.data.\*.hosts.\*.xRS3 | string | | |
action_result.data.\*.hosts.\*.xRS3date | string | | |
action_result.status | string | | success failed |
action_result.message | string | | Number of hosts: 5, Number of error hosts: 0 |
action_result.summary.number_of_error_hosts | numeric | | 0 |
action_result.summary.number_of_hosts | numeric | | 5 |
summary.total_objects | numeric | | 1 |
summary.total_objects_successful | numeric | | 1 |

## action: 'list apps'

List all the applications

Type: **investigate** <br>
Read only: **True**

<ul><li>The <b>fieldname</b>, <b>operator</b>, <b>value</b>, and <b>exclusivity</b> parameters are used to create a filter. So, the length of these four parameters must be the same.</li><li>Similarly, a sorting direction is required for an application attribute which is used for sorting. So, the length of <b>sort_by</b> and <b>sort_direction</b> parameters must be the same.</li></ul>

#### Action Parameters

PARAMETER | REQUIRED | DESCRIPTION | TYPE | CONTAINS
--------- | -------- | ----------- | ---- | --------
**fieldname** | optional | App attributes to filter the results (allows comma-separated) | string | |
**operator** | optional | Operators to be applied on the provided fieldnames (allows comma-separated) | string | |
**value** | optional | Values for the respective fieldnames (allows JSON formatted list) | string | |
**exclusivity** | optional | This parameter allows the user to determine whether to fetch the results that are matching the filter criteria (defined by the Fieldname, Operator, and Value parameter) or to fetch the results that are not matching the filter criteria | string | |
**sort_by** | optional | App attributes to sort the results (allows comma-separated) | string | |
**sort_direction** | optional | Sort direction values for the respective app attributes in sort by parameter (allows comma-separated) | string | |
**page** | optional | Index of the starting page to fetch the results (Default: 0) | numeric | |
**max_results** | optional | Maximum number of apps to return (Default: 1000) | numeric | |

#### Action Output

DATA PATH | TYPE | CONTAINS | EXAMPLE VALUES
--------- | ---- | -------- | --------------
action_result.parameter.exclusivity | string | | false |
action_result.parameter.fieldname | string | | id |
action_result.parameter.max_results | numeric | | 500 |
action_result.parameter.operator | string | | RANGE |
action_result.parameter.page | numeric | | 0 |
action_result.parameter.sort_by | string | | name |
action_result.parameter.sort_direction | string | | ASC |
action_result.parameter.value | string | | ["18266, 18277"] |
action_result.data.\*.applications.\*.clientId | numeric | | 747 |
action_result.data.\*.applications.\*.configurationManagementDB.ferpaComplianceAsset | boolean | | True False |
action_result.data.\*.applications.\*.configurationManagementDB.hipaaComplianceAsset | boolean | | True False |
action_result.data.\*.applications.\*.configurationManagementDB.lastScanDate | string | | |
action_result.data.\*.applications.\*.configurationManagementDB.location | string | | |
action_result.data.\*.applications.\*.configurationManagementDB.macAddress | string | | |
action_result.data.\*.applications.\*.configurationManagementDB.managedBy | string | | |
action_result.data.\*.applications.\*.configurationManagementDB.manufacturedBy | string | | |
action_result.data.\*.applications.\*.configurationManagementDB.model | string | | |
action_result.data.\*.applications.\*.configurationManagementDB.operatingSystem | string | | |
action_result.data.\*.applications.\*.configurationManagementDB.ownedBy | string | | |
action_result.data.\*.applications.\*.configurationManagementDB.pciComplianceAsset | boolean | | True False |
action_result.data.\*.applications.\*.configurationManagementDB.supportGroup | string | | |
action_result.data.\*.applications.\*.configurationManagementDB.supportedBy | string | | |
action_result.data.\*.applications.\*.configurationManagementDB.sysId | string | | |
action_result.data.\*.applications.\*.description | string | | |
action_result.data.\*.applications.\*.discoveredOn | string | | 2019-04-24 |
action_result.data.\*.applications.\*.findingsByVrrDistribution.critical.filter | string | | [{"field":"vrr_group","exclusive":false,"operator":"EXACT","value":"critical","exclusiveType":null},{"field":"application.id","exclusive":false,"operator":"EXACT","value":"18268","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.applications.\*.findingsByVrrDistribution.critical.subject | string | | applicationFinding |
action_result.data.\*.applications.\*.findingsByVrrDistribution.critical.value | numeric | | 0 |
action_result.data.\*.applications.\*.findingsByVrrDistribution.high.filter | string | | [{"field":"vrr_group","exclusive":false,"operator":"EXACT","value":"high","exclusiveType":null},{"field":"application.id","exclusive":false,"operator":"EXACT","value":"18268","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.applications.\*.findingsByVrrDistribution.high.subject | string | | applicationFinding |
action_result.data.\*.applications.\*.findingsByVrrDistribution.high.value | numeric | | 0 |
action_result.data.\*.applications.\*.findingsByVrrDistribution.info.filter | string | | [{"field":"vrr_group","exclusive":false,"operator":"EXACT","value":"info","exclusiveType":null},{"field":"application.id","exclusive":false,"operator":"EXACT","value":"18268","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.applications.\*.findingsByVrrDistribution.info.subject | string | | applicationFinding |
action_result.data.\*.applications.\*.findingsByVrrDistribution.info.value | numeric | | 0 |
action_result.data.\*.applications.\*.findingsByVrrDistribution.low.filter | string | | [{"field":"vrr_group","exclusive":false,"operator":"EXACT","value":"low","exclusiveType":null},{"field":"application.id","exclusive":false,"operator":"EXACT","value":"18268","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.applications.\*.findingsByVrrDistribution.low.subject | string | | applicationFinding |
action_result.data.\*.applications.\*.findingsByVrrDistribution.low.value | numeric | | 123 |
action_result.data.\*.applications.\*.findingsByVrrDistribution.medium.filter | string | | [{"field":"vrr_group","exclusive":false,"operator":"EXACT","value":"medium","exclusiveType":null},{"field":"application.id","exclusive":false,"operator":"EXACT","value":"18268","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.applications.\*.findingsByVrrDistribution.medium.subject | string | | applicationFinding |
action_result.data.\*.applications.\*.findingsByVrrDistribution.medium.value | numeric | | 537 |
action_result.data.\*.applications.\*.findingsByVrrDistribution.total.filter | string | | [{"field":"application.id","exclusive":false,"operator":"EXACT","value":"18268","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null},{"field":"vrr_group","exclusive":false,"operator":"IN","value":"critical,high,medium,low,info","exclusiveType":null}] |
action_result.data.\*.applications.\*.findingsByVrrDistribution.total.subject | string | | applicationFinding |
action_result.data.\*.applications.\*.findingsByVrrDistribution.total.value | numeric | | 660 |
action_result.data.\*.applications.\*.findingsDistribution.critical.filter | string | | [{"field":"application.id","exclusive":false,"operator":"EXACT","value":"18268","exclusiveType":null},{"field":"severity_group","exclusive":false,"operator":"EXACT","value":"critical","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.applications.\*.findingsDistribution.critical.subject | string | | applicationFinding |
action_result.data.\*.applications.\*.findingsDistribution.critical.value | numeric | | 0 |
action_result.data.\*.applications.\*.findingsDistribution.high.filter | string | | [{"field":"application.id","exclusive":false,"operator":"EXACT","value":"18268","exclusiveType":null},{"field":"severity_group","exclusive":false,"operator":"EXACT","value":"high","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.applications.\*.findingsDistribution.high.subject | string | | applicationFinding |
action_result.data.\*.applications.\*.findingsDistribution.high.value | numeric | | 0 |
action_result.data.\*.applications.\*.findingsDistribution.info.filter | string | | [{"field":"application.id","exclusive":false,"operator":"EXACT","value":"18268","exclusiveType":null},{"field":"severity_group","exclusive":false,"operator":"EXACT","value":"info","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.applications.\*.findingsDistribution.info.subject | string | | applicationFinding |
action_result.data.\*.applications.\*.findingsDistribution.info.value | numeric | | 0 |
action_result.data.\*.applications.\*.findingsDistribution.low.filter | string | | [{"field":"application.id","exclusive":false,"operator":"EXACT","value":"18268","exclusiveType":null},{"field":"severity_group","exclusive":false,"operator":"EXACT","value":"low","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.applications.\*.findingsDistribution.low.subject | string | | applicationFinding |
action_result.data.\*.applications.\*.findingsDistribution.low.value | numeric | | 123 |
action_result.data.\*.applications.\*.findingsDistribution.medium.filter | string | | [{"field":"application.id","exclusive":false,"operator":"EXACT","value":"18268","exclusiveType":null},{"field":"severity_group","exclusive":false,"operator":"EXACT","value":"medium","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.applications.\*.findingsDistribution.medium.subject | string | | applicationFinding |
action_result.data.\*.applications.\*.findingsDistribution.medium.value | numeric | | 537 |
action_result.data.\*.applications.\*.findingsDistribution.total.filter | string | | [{"field":"application.id","exclusive":false,"operator":"EXACT","value":"18268","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.applications.\*.findingsDistribution.total.subject | string | | applicationFinding |
action_result.data.\*.applications.\*.findingsDistribution.total.value | numeric | | 660 |
action_result.data.\*.applications.\*.group.hasGroupPermission | boolean | | True False |
action_result.data.\*.applications.\*.group.id | numeric | | 7990 |
action_result.data.\*.applications.\*.group.name | string | | Default Group |
action_result.data.\*.applications.\*.groups.\*.hasGroupPermission | boolean | | True False |
action_result.data.\*.applications.\*.groups.\*.id | numeric | | 7990 |
action_result.data.\*.applications.\*.groups.\*.name | string | | Default Group |
action_result.data.\*.applications.\*.hostId | string | | |
action_result.data.\*.applications.\*.icons.\*.overlayText | string | | |
action_result.data.\*.applications.\*.icons.\*.type | string | | ACUNETIX_SCANNER |
action_result.data.\*.applications.\*.id | numeric | `risksense app id` | 18268 |
action_result.data.\*.applications.\*.lastFoundOn | string | | 2019-04-23 |
action_result.data.\*.applications.\*.name | string | | http://OeV.wS.edu:80/ |
action_result.data.\*.applications.\*.network.id | numeric | | 78038 |
action_result.data.\*.applications.\*.network.name | string | | IP Network |
action_result.data.\*.applications.\*.network.type | string | | IP |
action_result.data.\*.applications.\*.notes.\*.date | string | | 2020-01-28T12:21:06 |
action_result.data.\*.applications.\*.notes.\*.note | string | | This is a test note |
action_result.data.\*.applications.\*.notes.\*.user.id | numeric | `risksense owner id` | 5969 |
action_result.data.\*.applications.\*.notes.\*.user.name | string | | RS |
action_result.data.\*.applications.\*.owasps.\*.acronym | string | | A6 |
action_result.data.\*.applications.\*.owasps.\*.businessRisk | string | | Adversaries can exploit unpatched flaws, default accounts, unprotected files, directory listings, etc. to gain access to unauthorized information or to escalate privileges. |
action_result.data.\*.applications.\*.owasps.\*.customLabel | string | | Security Misconfiguration (A6) |
action_result.data.\*.applications.\*.owasps.\*.cwe | string | | 1032 |
action_result.data.\*.applications.\*.owasps.\*.dateAdded | string | | 2018-06-07T20:06:46 |
action_result.data.\*.applications.\*.owasps.\*.description | string | | Am I Vulnerable To 'Security Misconfiguration'? Is your application missing the proper security hardening across any part of the application stack? Including: Is any of your software out of date? This includes the OS, Web/App Server, DBMS, applications, and all code libraries (see new A9). Are any unnecessary features enabled or installed (e.g., ports, services, pages, accounts, privileges)? Are default accounts and their passwords still enabled and unchanged? Does your error handling reveal stack traces or other overly informative error messages to users? Are the security settings in your development frameworks (e.g., Struts, Spring, ASP.NET) and libraries not set to secure values? Without a concerted, repeatable application security configuration process, systems are at a higher risk. |
action_result.data.\*.applications.\*.owasps.\*.filterUrl | string | | [{"field":"application.id","exclusive":false,"operator":"EXACT","value":"18268","exclusiveType":null},{"field":"owasps","exclusive":false,"operator":"EXACT","value":"A6 - Security Misconfiguration","exclusiveType":null}] |
action_result.data.\*.applications.\*.owasps.\*.findingCount | numeric | | 538 |
action_result.data.\*.applications.\*.owasps.\*.label | string | | (CWE-1032) |
action_result.data.\*.applications.\*.owasps.\*.remediation | string | | Maintain a process for building hardened systems. Rapidly deploy patches for the framework, operating system, and application software. |
action_result.data.\*.applications.\*.owasps.\*.solution | string | | How Do I Prevent 'Security Misconfiguration'? The primary recommendations are to establish all of the following: A repeatable hardening process that makes it fast and easy to deploy another environment that is properly locked down. Development, QA, and production environments should all be configured identically (with different passwords used in each environment). This process should be automated to minimize the effort required to set up a new secure environment. A process for keeping abreast of and deploying all new software updates and patches in a timely manner to each deployed environment. This needs to include all code libraries as well (see new A9). A strong application architecture that provides effective, secure separation between components. Consider running scans and doing audits periodically to help detect future misconfigurations or missing patches. |
action_result.data.\*.applications.\*.owasps.\*.title | string | | Security Misconfiguration |
action_result.data.\*.applications.\*.owasps.\*.urlCount | numeric | | 538 |
action_result.data.\*.applications.\*.owasps.\*.volume | numeric | | 1 |
action_result.data.\*.applications.\*.sources.\*.name | string | | ACUNETIX7 |
action_result.data.\*.applications.\*.sources.\*.scannerType | string | | DAST |
action_result.data.\*.applications.\*.sources.\*.uuid | string | | ACUNETIX7 |
action_result.data.\*.applications.\*.tags.\*.category | string | | Custom |
action_result.data.\*.applications.\*.tags.\*.color | string | `risksense tag color` | #de903d |
action_result.data.\*.applications.\*.tags.\*.created | string | | 2020-05-29T20:27:20 |
action_result.data.\*.applications.\*.tags.\*.description | string | | This is test description for the tag |
action_result.data.\*.applications.\*.tags.\*.id | numeric | | 248450 |
action_result.data.\*.applications.\*.tags.\*.name | string | `risksense tag name` | Application and Network |
action_result.data.\*.applications.\*.tags.\*.updated | string | | 2020-05-29T20:27:20 |
action_result.data.\*.applications.\*.uri | string | `url` | http://OeV.wS.edu:80/ |
action_result.data.\*.applications.\*.urlCount | numeric | | 5738 |
action_result.data.\*.applications.\*.wascs.\*.dateAdded | string | | 2015-03-07T06:07:09 |
action_result.data.\*.applications.\*.wascs.\*.id | string | | 8 |
action_result.data.\*.applications.\*.wascs.\*.title | string | | Cross-site Scripting |
action_result.data.\*.error_applications.\*.cause | string | | Internal Server Error |
action_result.data.\*.error_applications.\*.code | numeric | | 500 |
action_result.data.\*.error_applications.\*.errorRefId | string | | 65983f29-a7cd-4d33-a019-8e220fbdd261 |
action_result.data.\*.error_applications.\*.id | string | `risksense app id` | 18268 |
action_result.status | string | | success failed |
action_result.message | string | | Number of error applications: 0, Number of applications: 2 |
action_result.summary.number_of_applications | numeric | | 2 |
action_result.summary.number_of_error_applications | numeric | | 0 |
summary.total_objects | numeric | | 1 |
summary.total_objects_successful | numeric | | 1 |

## action: 'list unique findings'

List all the unique findings

Type: **investigate** <br>
Read only: **True**

<ul><li>The <b>fieldname</b>, <b>operator</b>, <b>value</b>, and <b>exclusivity</b> parameters are used to create a filter. So, the length of these four parameters must be the same.</li><li>Similarly, a sorting direction is required for an unique host finding attribute which is used for sorting. So, the length of <b>sort_by</b> and <b>sort_direction</b> parameters must be the same.</li></ul>

#### Action Parameters

PARAMETER | REQUIRED | DESCRIPTION | TYPE | CONTAINS
--------- | -------- | ----------- | ---- | --------
**fieldname** | optional | Unique host finding attributes to filter the results (allows comma-separated) | string | |
**operator** | optional | Operators to be applied on the provided fieldnames (allows comma-separated) | string | |
**value** | optional | Values for the respective fieldnames (allows JSON formatted list) | string | |
**exclusivity** | optional | This parameter allows the user to determine whether to fetch the results that are matching the filter criteria (defined by the Fieldname, Operator, and Value parameter) or to fetch the results that are not matching the filter criteria | string | |
**sort_by** | optional | Unique host finding attributes to sort the results (allows comma-separated) | string | |
**sort_direction** | optional | Sort direction values for the respective unique host finding attributes in sort by parameter (allows comma-separated) | string | |
**page** | optional | Index of the starting page to fetch the results (Default: 0) | numeric | |
**max_results** | optional | Maximum number of unique findings to return (Default: 1000) | numeric | |

#### Action Output

DATA PATH | TYPE | CONTAINS | EXAMPLE VALUES
--------- | ---- | -------- | --------------
action_result.parameter.exclusivity | string | | false |
action_result.parameter.fieldname | string | | title |
action_result.parameter.max_results | numeric | | 5 |
action_result.parameter.operator | string | | LIKE |
action_result.parameter.page | numeric | | 0 |
action_result.parameter.sort_by | string | | severity |
action_result.parameter.sort_direction | string | | ASC |
action_result.parameter.value | string | | ["Solaris"] |
action_result.data.\*.unique_host_findings.\*.hostCount | numeric | | 1 |
action_result.data.\*.unique_host_findings.\*.severity | numeric | | 2.3 |
action_result.data.\*.unique_host_findings.\*.source | string | | QUALYS |
action_result.data.\*.unique_host_findings.\*.sourceId | string | | QUALYS118491 |
action_result.data.\*.unique_host_findings.\*.title | string | | Solaris 10 sendmail Patches May Enable Outbound Mail and Disable Inbound Mail |
action_result.status | string | | success failed |
action_result.message | string | | Number of unique host findings: 5, Number of error unique host findings: 0 |
action_result.summary.number_of_error_unique_host_findings | numeric | | 0 |
action_result.summary.number_of_unique_host_findings | numeric | | 5 |
summary.total_objects | numeric | | 1 |
summary.total_objects_successful | numeric | | 1 |

## action: 'list host findings'

List all the host findings

Type: **investigate** <br>
Read only: **True**

<ul><li>The <b>fieldname</b>, <b>operator</b>, <b>value</b>, and <b>exclusivity</b> parameters are used to create a filter. So, the length of these four parameters must be the same.</li><li>Similarly, a sorting direction is required for a host finding attribute which is used for sorting. So, the length of <b>sort_by</b> and <b>sort_direction</b> parameters must be the same.</li></ul>

#### Action Parameters

PARAMETER | REQUIRED | DESCRIPTION | TYPE | CONTAINS
--------- | -------- | ----------- | ---- | --------
**fieldname** | optional | Host finding attributes to filter the results (allows comma-separated) | string | |
**operator** | optional | Operators to be applied on the provided fieldnames (allows comma-separated) | string | |
**value** | optional | Values for the respective fieldnames (allows JSON formatted list) | string | |
**exclusivity** | optional | This parameter allows the user to determine whether to fetch the results that are matching the filter criteria (defined by the Fieldname, Operator, and Value parameter) or to fetch the results that are not matching the filter criteria | string | |
**sort_by** | optional | Host finding attributes to sort the results (allows comma-separated) | string | |
**sort_direction** | optional | Sort direction values for the respective host finding attributes in sort by parameter (allows comma-separated) | string | |
**status** | optional | Status of the host findings. Valid values: Open/Closed | string | |
**page** | optional | Index of the starting page to fetch the results (Default: 0) | numeric | |
**max_results** | optional | Maximum number of host findings to return (Default: 1000) | numeric | |

#### Action Output

DATA PATH | TYPE | CONTAINS | EXAMPLE VALUES
--------- | ---- | -------- | --------------
action_result.parameter.exclusivity | string | | false |
action_result.parameter.fieldname | string | | state |
action_result.parameter.max_results | numeric | | 5 |
action_result.parameter.operator | string | | IN |
action_result.parameter.page | numeric | | 0 |
action_result.parameter.sort_by | string | | riskRating |
action_result.parameter.sort_direction | string | | DESC |
action_result.parameter.status | string | | Open |
action_result.parameter.value | string | | ["RA Approved,assigned"] |
action_result.data.\*.error_host_findings.\*.cause | string | | Internal Server Error |
action_result.data.\*.error_host_findings.\*.code | numeric | | 500 |
action_result.data.\*.error_host_findings.\*.errorRefId | string | | 65983f29-a7cd-4d33-a019-8e220fbdd261 |
action_result.data.\*.error_host_findings.\*.id | string | `risksense host finding id` | 115469504 |
action_result.data.\*.host_findings.\*.additionalInfo | string | | |
action_result.data.\*.host_findings.\*.additionalInfo.additional_info | string | | SOA EXPIRE property and TTL value not in recommended range. |
action_result.data.\*.host_findings.\*.assessments.\*.date | string | | 2019-04-23T00:00:00 |
action_result.data.\*.host_findings.\*.assessments.\*.id | numeric | | 67442 |
action_result.data.\*.host_findings.\*.assessments.\*.name | string | | First Assessment |
action_result.data.\*.host_findings.\*.assignments.\*.email | string | | robert.brown@risksense.com |
action_result.data.\*.host_findings.\*.assignments.\*.firstName | string | | Robert |
action_result.data.\*.host_findings.\*.assignments.\*.id | numeric | | 582 |
action_result.data.\*.host_findings.\*.assignments.\*.lastName | string | | Brown |
action_result.data.\*.host_findings.\*.assignments.\*.receiveEmails | boolean | | True False |
action_result.data.\*.host_findings.\*.assignments.\*.username | string | | HM |
action_result.data.\*.host_findings.\*.authScanDetail | string | | |
action_result.data.\*.host_findings.\*.description | string | | Solaris 10 and 11 hosts are vulnerable to a telnet daemon flaw. <P> The telnet daemon passes switches directly to the login process which looks for a switch that allows root to login to any account without a password. If your telnet daemon is running as root it allows unauthenticated remote logins. <P> Telnet poses a risk because data transferred between clients may not be encrypted. Telnet is also a frequent target for port scanners.<BR>An attacker can login with any account without a password. |
action_result.data.\*.host_findings.\*.detailedDescription | string | | |
action_result.data.\*.host_findings.\*.detailedSolution | string | | |
action_result.data.\*.host_findings.\*.discoveredOn | string | | 2010-07-22 |
action_result.data.\*.host_findings.\*.dns | string | | |
action_result.data.\*.host_findings.\*.findingType | string | | Auth/Unauthenticated |
action_result.data.\*.host_findings.\*.group.hasGroupPermission | boolean | | True False |
action_result.data.\*.host_findings.\*.group.id | numeric | | 7990 |
action_result.data.\*.host_findings.\*.group.name | string | | Default Group |
action_result.data.\*.host_findings.\*.groups.\*.hasGroupPermission | boolean | | True False |
action_result.data.\*.host_findings.\*.groups.\*.id | numeric | | 7990 |
action_result.data.\*.host_findings.\*.groups.\*.name | string | | Default Group |
action_result.data.\*.host_findings.\*.host.criticality | numeric | | 5 |
action_result.data.\*.host_findings.\*.host.external | boolean | | True False |
action_result.data.\*.host_findings.\*.host.hostId | numeric | `risksense host id` | 3569980 |
action_result.data.\*.host_findings.\*.host.hostName | string | `risksense host name` `host name` | lmd.ql.nl |
action_result.data.\*.host_findings.\*.host.ipAddress | string | `ip` | 31.207.62.145 |
action_result.data.\*.host_findings.\*.host.lastScannedTime | string | | |
action_result.data.\*.host_findings.\*.host.ports.\*.id | numeric | | 42841324 |
action_result.data.\*.host_findings.\*.host.ports.\*.number | numeric | | 21 |
action_result.data.\*.host_findings.\*.host.rs3 | numeric | | 604 |
action_result.data.\*.host_findings.\*.id | numeric | `risksense host finding id` | 115469504 |
action_result.data.\*.host_findings.\*.lastFoundOn | string | | 2010-07-22 |
action_result.data.\*.host_findings.\*.machineId | string | | |
action_result.data.\*.host_findings.\*.manualFindingReports.\*.description | string | | [b]Description: [/b]The remote Windows host is affected by the following vulnerabilities: Multiple remote code execution vulnerabilities exist in Microsoft Server Message Block 1.0 (SMBv1) due to improper handling of certain requests. An unauthenticated, remote attacker can exploit these vulnerabilities, via a specially crafted packet, to execute arbitrary code. (CVE-2017-0143, CVE-2017-0144, CVE-2017-0145, CVE-2017-0146, CVE-2017-0148) An information disclosure vulnerability exists in Microsoft Server Message Block 1.0 (SMBv1) due to improper handling of certain requests. An unauthenticated, remote attacker can exploit this, via a specially crafted packet, to disclose sensitive information. (CVE-2017-0147) The ShadowBrokers released exploits for these vulnerabilities in 2017 titled EternalBlue, EternalRomance, and EternalSynergy. As a result, this host is critically vulnerable to exploitation. [b]Evidence: [/b]The following screenshot exploits an information disclosure vulnerability to determine if the supplied Windows patch is in place. [image=28523][/image]Detecting vulnerable hosts. [image=28524][/image]Remotely exploiting a host. [b]Solution: [/b]Microsoft has released a set of patches for Windows XP, 2003, Vista, 2008, 7, 2008 R2, 2012, 8.1, RT 8.1, 2012 R2, 10, and 2016. RiskSense recommends applying the relevant patch as soon as possible. |
action_result.data.\*.host_findings.\*.manualFindingReports.\*.easeOfExploit | string | | |
action_result.data.\*.host_findings.\*.manualFindingReports.\*.id | numeric | | 15852 |
action_result.data.\*.host_findings.\*.manualFindingReports.\*.isManualExploit | boolean | | True False |
action_result.data.\*.host_findings.\*.manualFindingReports.\*.label | string | | Bulletin MS17-010 |
action_result.data.\*.host_findings.\*.manualFindingReports.\*.pii | string | | None |
action_result.data.\*.host_findings.\*.manualFindingReports.\*.source | string | | RiskSense Security Team |
action_result.data.\*.host_findings.\*.manualFindingReports.\*.title | string | | Test SMB Server RCE |
action_result.data.\*.host_findings.\*.netbios | string | | |
action_result.data.\*.host_findings.\*.network.id | numeric | | 78038 |
action_result.data.\*.host_findings.\*.network.name | string | | IP Network |
action_result.data.\*.host_findings.\*.network.type | string | | IP |
action_result.data.\*.host_findings.\*.notes.\*.date | string | | 2019-04-24T23:00:57.973 |
action_result.data.\*.host_findings.\*.notes.\*.note | string | | These devices are to be decommissioned soon |
action_result.data.\*.host_findings.\*.notes.\*.user.id | numeric | `risksense owner id` | 2425 |
action_result.data.\*.host_findings.\*.notes.\*.user.name | string | | RR |
action_result.data.\*.host_findings.\*.output | string | | Detected service telnet and os SOLARIS 9-11 |
action_result.data.\*.host_findings.\*.patches.\*.name | string | | qualys236567 |
action_result.data.\*.host_findings.\*.patches.\*.url | string | `url` | https://access.redhat.com/errata/RHSA-2017:3315 |
action_result.data.\*.host_findings.\*.port | numeric | | 445 |
action_result.data.\*.host_findings.\*.resolvedOn | string | | 2019-06-12 |
action_result.data.\*.host_findings.\*.riskRating | numeric | | 10 |
action_result.data.\*.host_findings.\*.scannerName | string | | QUALYS |
action_result.data.\*.host_findings.\*.scannerPluginStatus | string | | |
action_result.data.\*.host_findings.\*.scannerReferences.\*.refType | string | | BUGTRAQ |
action_result.data.\*.host_findings.\*.scannerReferences.\*.referencesInfo.\*.referenceId | string | | 22512 |
action_result.data.\*.host_findings.\*.scannerReferences.\*.referencesInfo.\*.url | string | `url` | http://www.securityfocus.com/bid/22512 |
action_result.data.\*.host_findings.\*.severity | numeric | | 10 |
action_result.data.\*.host_findings.\*.severityEmbedded.aggregated | numeric | | 10 |
action_result.data.\*.host_findings.\*.severityEmbedded.combined | numeric | | 10 |
action_result.data.\*.host_findings.\*.severityEmbedded.cvssV2 | numeric | | 10 |
action_result.data.\*.host_findings.\*.severityEmbedded.cvssV3 | numeric | | 8.1 |
action_result.data.\*.host_findings.\*.severityEmbedded.expirationDate | string | | 2020-05-14T00:00:00 |
action_result.data.\*.host_findings.\*.severityEmbedded.overridden | boolean | | True False |
action_result.data.\*.host_findings.\*.severityEmbedded.scanner | string | | 5 |
action_result.data.\*.host_findings.\*.severityEmbedded.state | string | | ACCEPT_SEVERITY_UPDATE |
action_result.data.\*.host_findings.\*.severityEmbedded.stateName | string | | Severity Update Accepted |
action_result.data.\*.host_findings.\*.solution | string | | <B>SPARC:</B> <BR>Install patch <A HREF="https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=1001064.1" TARGET="_blank">120068-03</A> <P><B>x86:</B>Install patch <A HREF="https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=1001064.1" TARGET="_blank">120069-02</A><BR> A newer patch <A HREF="https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=1001064.1" TARGET="_blank">125419-01</A> is also available which obsoletes 120069-02. <P><B> Workaround:<BR> </B> <BR>To workaround this issue, the telnet service can be disabled as in the following example (Note that this will remove the functionality of the in.telnetd daemon on that host): <P> # svcadm disable svc:/network/telnet:default <P>In addition, it is also possible to uncomment (or add) the 'CONSOLE' line in the "/etc/default/login" file so that it looks similar to the following: <P> CONSOLE=/dev/console <P>However, this will only prevent unauthorized access to the root account; other user accounts will still be affected by this issue. <P>Patch:<BR> Following are links for downloading patches to fix the vulnerabilities: <P> <A HREF="https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=1001064.1" TARGET="_blank">6523815: Solaris (telnetd)</A> <P>Virtual Patches:<BR> \<A HREF="http://www.trendmicro.com/vulnerabilitycontrols "TARGET="\_blank">Trend Micro Virtual Patching</A><BR> Virtual Patch #1000942: Solaris Telnetd User Authentication Bypass Vulnerability<BR> <br/> |
action_result.data.\*.host_findings.\*.source | string | | QUALYS |
action_result.data.\*.host_findings.\*.sourceId | string | | QUALYS38574 |
action_result.data.\*.host_findings.\*.statusEmbedded.dueDate | string | | 2020-05-15T00:00:00 |
action_result.data.\*.host_findings.\*.statusEmbedded.durationInDays | string | | 3246 |
action_result.data.\*.host_findings.\*.statusEmbedded.expirationDate | string | | 2020-04-26T00:00:00 |
action_result.data.\*.host_findings.\*.statusEmbedded.state | string | | ACCEPTED |
action_result.data.\*.host_findings.\*.statusEmbedded.stateDescription | string | | Finding was approved in risk acceptance workflow |
action_result.data.\*.host_findings.\*.statusEmbedded.stateName | string | | RA Approved |
action_result.data.\*.host_findings.\*.statusEmbedded.status | boolean | | True False |
action_result.data.\*.host_findings.\*.tags.\*.category | string | | Location |
action_result.data.\*.host_findings.\*.tags.\*.color | string | `risksense tag color` | #dd8361 |
action_result.data.\*.host_findings.\*.tags.\*.created | string | | 2019-04-24T21:35:12 |
action_result.data.\*.host_findings.\*.tags.\*.description | string | | This is a test description for the tag |
action_result.data.\*.host_findings.\*.tags.\*.id | numeric | | 215551 |
action_result.data.\*.host_findings.\*.tags.\*.name | string | `risksense tag name` | Data_Center_1 |
action_result.data.\*.host_findings.\*.tags.\*.updated | string | | 2020-05-18T17:56:21 |
action_result.data.\*.host_findings.\*.tagsAsset.\*.category | string | | Location |
action_result.data.\*.host_findings.\*.tagsAsset.\*.color | string | `risksense tag color` | #dd8361 |
action_result.data.\*.host_findings.\*.tagsAsset.\*.created | string | | 2019-04-24T21:35:12 |
action_result.data.\*.host_findings.\*.tagsAsset.\*.description | string | | This is a test description for the tag |
action_result.data.\*.host_findings.\*.tagsAsset.\*.id | numeric | | 215551 |
action_result.data.\*.host_findings.\*.tagsAsset.\*.name | string | `risksense tag name` | Data_Center_1 |
action_result.data.\*.host_findings.\*.tagsAsset.\*.updated | string | | 2020-05-18T17:56:21 |
action_result.data.\*.host_findings.\*.threats.manualExploits.\*.description | string | | [b]Description: [/b]RiskSense achieved Domain Admin level compromise of the internal network from an external, unauthenticated initial position by using a ShellShock vulnerability present on three hosts on the external network to breach the perimeter, then a combination of default credentials and low complexity passwords to elevate to control of the entire internal network. [b]Evidence: [/b][image=28526][/image]The web interface of an external host vulnerable to shellshock. [image=28525][/image]Demonstrating command execution using curl. The first command creates a ten second delay because the "openssl" binary is available on the target system. The second command creates no delay because no file named "/usr/bin/fake" exists (as expected). The presence of /usr/bin/openssl is important for further exploitation because openssl can be used to create a "reverse shell". [image=28533][/image]Deploying an openssl-based reverse shell command. This command initiates an outbound connection to a RiskSense controlled server, then accepts commands from and returns command output to that server. [image=28436][/image]Recieving the reverse shell connection with metasploit. From the reverse shell it is possible to observe that the captured host has connectivity to the internal network, as demonstrated by a successful ping of a domain controller at 10.6.0.29. The second ping test returns no response, as expected, because no host exists at 10.50.50.50 on the internal network. The output of the "id" command shows that our commands are running as a low-privilege user. This reduces the effectiveness of using this host as an attack platform (notably, we will be unable to perform packet captures and perform most types of broadcast poisoning). Additionally, this host has very limited RAM and disk space, further reducing it's usefulness for further attacks. Nevertheless, this host is able to perform ping scanning, TCP port scanning, and TCP forwarding. These abilities are sufficient to exploit other internal vulnerabilities to gain a stronger internal foothold. [image=28432][/image]Using the pre-existing "nc" binary from the captured host to expose an internal TCP service to an external attacker. The upper left terminal contains the previously established reverse shell where RiskSense has executed commands to create an "outbound-outbound" connection adapter. The upper right terminal shows commands executed on a RiskSense server to create an "inbound-inbound" connection adapter. The bottom terminal shows the ultimate result of the two adapters: connecting to an internal SSH service from an external host without the use of VPN. [image=28439][/image]The SSH service exposed in this way allows root access using common credentials admin : admin. [image=28428][/image]The available memory on the compromised SSH server. [image=28519][/image]The available disk space on the compromised SSH server. The SSH server had a large amount of available disk space and memory which made it a higher quality choice for launching subsequent attacks than the easily compromisable XS camera devices on the internal network. [image=28522][/image]The compromised SSH server was operating an SMB server prior to RiskSense accessing the device. RiskSense used Pcredz to log challenge hashes for user accounts as they attempted to log in to this service. Acquiring these challenge hashes allowed RiskSense to perform offline password guessing against the passwords of the user accounts that accessed the service. To increase the number of collected hashes RiskSense used Responder LLMNR and NBT-NS poisoning to redirect connections intended for non-compromised machines towards the compromised host. [image=28521][/image]Using hashcat to perform offline password guessing. Offline password guessing will succeed against low-entropy passwords and will not succeed against very high entropy passwords. In this case, RiskSense successfully guessed the passwords for the PALTO and CMCLIENT accounts. [image=28431][/image]Obtaining any valid user account allows an attacker to retrieve a list of all valid domain usernames and view metadata associated with all accounts. Many accounts were identified with passwords stored in the account metadata. [image=28534][/image]Obtaining any valid user account allows an attacker to enumerate credentials stored in Group Policy Preferences files. The passwords obtained this way were no longer valid for the listed accounts, but were valid for other obtainable usernames including the ".\\Administrator" account on multiple hosts. RiskSense achieved Domain Admin compromise using these credentials through several cycles of iteratively spraying credentials using wmiexec, extracting new credentials from captured hosts using mimikatz, and spraying the newly acquired credentials to acquire more hosts. [image=28535][/image]By repeating the credential spraying process RiskSense acquired a password for the "sqlservices" user from host 10.6.0.30. This user is not a member of the "Domain Admins" group, but has local administrative privileges on a domain controller and therefore was able to extract the central password database for the domain. At the time of the assessment it appears "reversible encryption" was enabled for domain passwords, meaning that RiskSense was able to download passwords for all domain users in plaintext, unhashed form. This could allow an attacker to immediately attempt to use these passwords to log in to external services such as Facebook or Gmail. [image=28440][/image]RiskSense later identified that the host at 10.6.0.30 is missing critical patch MS17-010 and is susceptible to exploits derived from NSA hacking tools leaked to the public by The ShadowBrokers. This missing patch presents a much shorter path to network-wide compromise available to unskilled attackers using off-the-shelf tools. [b]Solution: [/b] Apply software updates to the hosts vulnerable to ShellShock to remediate the ShellShock vulnerability. Restrict access to those hosts from the external network if possible. Use network segmentation to minimize the visibility hosts providing external services have into the internal network. Change the guessable password on the compromised SSH host to a strong, non-guessable password. Remove readable credentials from Group Policy Preferences files. Remove user account passwords from LDAP "Comment" fields. Apply patch MS17-010 to all hosts vulnerable to MS17-010 exploits. Use high complexity passwords for Windows accounts to prevent hashcracking of captured NetNTLM challenge hashes. Require SMB Signing or SMB Encryption on all hosts that accept SMB connections to prevent SMB Relay attacks. |
action_result.data.\*.host_findings.\*.threats.manualExploits.\*.easeOfExploit | string | | HARD |
action_result.data.\*.host_findings.\*.threats.manualExploits.\*.id | numeric | | 15847 |
action_result.data.\*.host_findings.\*.threats.manualExploits.\*.isManualExploit | boolean | | True False |
action_result.data.\*.host_findings.\*.threats.manualExploits.\*.label | string | | ShellShock DC |
action_result.data.\*.host_findings.\*.threats.manualExploits.\*.pii | string | | None |
action_result.data.\*.host_findings.\*.threats.manualExploits.\*.source | string | | RiskSense Security Team |
action_result.data.\*.host_findings.\*.threats.manualExploits.\*.title | string | | External Unauthenticated Domain Compromise via ShellShock |
action_result.data.\*.host_findings.\*.threats.threatLastTrendingOn | string | | |
action_result.data.\*.host_findings.\*.threats.threats.\*.category | string | | Exploit |
action_result.data.\*.host_findings.\*.threats.threats.\*.cves | string | | CVE-2011-4862 |
action_result.data.\*.host_findings.\*.threats.threats.\*.description | string | | This module exploits the argument injection vulnerability in the telnet daemon (in.telnetd) of Solaris 10 and 11. |
action_result.data.\*.host_findings.\*.threats.threats.\*.details | string | | |
action_result.data.\*.host_findings.\*.threats.threats.\*.link | string | `url` | https://www.rapid7.com/db/modules/exploit/solaris/telnet/fuser |
action_result.data.\*.host_findings.\*.threats.threats.\*.published | string | | 2007-02-17T00:00:00 |
action_result.data.\*.host_findings.\*.threats.threats.\*.severity | string | | |
action_result.data.\*.host_findings.\*.threats.threats.\*.source | string | | METASPLOIT |
action_result.data.\*.host_findings.\*.threats.threats.\*.threatLastTrendingOn | string | | |
action_result.data.\*.host_findings.\*.threats.threats.\*.title | string | | Sun Solaris Telnet Remote Authentication Bypass Vulnerability |
action_result.data.\*.host_findings.\*.threats.threats.\*.trending | boolean | | True False |
action_result.data.\*.host_findings.\*.threats.threats.\*.updated | string | | 2020-02-13T15:32:52 |
action_result.data.\*.host_findings.\*.threats.trending | boolean | | True False |
action_result.data.\*.host_findings.\*.tickets.\*.connectorName | string | | Test JIRA |
action_result.data.\*.host_findings.\*.tickets.\*.deepLink | string | | https://risksense.atlassian.net/browse/JINT-498 |
action_result.data.\*.host_findings.\*.tickets.\*.detailedStatus | string | | |
action_result.data.\*.host_findings.\*.tickets.\*.ticketNumber | string | | JINT-498 |
action_result.data.\*.host_findings.\*.tickets.\*.ticketStatus | string | | To Do |
action_result.data.\*.host_findings.\*.tickets.\*.type | string | | JIRA |
action_result.data.\*.host_findings.\*.title | string | | Solaris 10 and Solaris 11 (SolarisExpress) Remote Access Telnet Daemon Flaw |
action_result.data.\*.host_findings.\*.vulnerabilities.trending | boolean | | True False |
action_result.data.\*.host_findings.\*.vulnerabilities.vulnInfoList.\*.accessComplexity | string | | Low |
action_result.data.\*.host_findings.\*.vulnerabilities.vulnInfoList.\*.attackVector | string | | Network |
action_result.data.\*.host_findings.\*.vulnerabilities.vulnInfoList.\*.authentication | string | | None |
action_result.data.\*.host_findings.\*.vulnerabilities.vulnInfoList.\*.availabilityImpact | string | | Complete |
action_result.data.\*.host_findings.\*.vulnerabilities.vulnInfoList.\*.baseScore | numeric | | 10 |
action_result.data.\*.host_findings.\*.vulnerabilities.vulnInfoList.\*.confidentialityImpact | string | | Complete |
action_result.data.\*.host_findings.\*.vulnerabilities.vulnInfoList.\*.cve | string | | CVE-2007-0882 |
action_result.data.\*.host_findings.\*.vulnerabilities.vulnInfoList.\*.integrity | string | | Complete |
action_result.data.\*.host_findings.\*.vulnerabilities.vulnInfoList.\*.summary | string | | Argument injection vulnerability in the telnet daemon (in.telnetd) in Solaris 10 and 11 (SunOS 5.10 and 5.11) misinterprets certain client "-f" sequences as valid requests for the login program to skip authentication, which allows remote attackers to log into certain accounts, as demonstrated by the bin account. |
action_result.data.\*.host_findings.\*.vulnerabilities.vulnInfoList.\*.threatCount | numeric | | 5 |
action_result.data.\*.host_findings.\*.vulnerabilities.vulnInfoList.\*.trending | boolean | | True False |
action_result.data.\*.host_findings.\*.vulnerabilities.vulnInfoList.\*.vulnLastTrendingOn | string | | 2020-06-09 |
action_result.data.\*.host_findings.\*.vulnerabilities.vulnLastTrendingOn | string | | 2020-06-09 |
action_result.data.\*.host_findings.\*.vulnerabilitiesWithV3.\*.attackComplexity | string | | L |
action_result.data.\*.host_findings.\*.vulnerabilitiesWithV3.\*.attackVector | string | | L |
action_result.data.\*.host_findings.\*.vulnerabilitiesWithV3.\*.availabilityImpact | string | | N |
action_result.data.\*.host_findings.\*.vulnerabilitiesWithV3.\*.baseScore | numeric | | 5.5 |
action_result.data.\*.host_findings.\*.vulnerabilitiesWithV3.\*.confidentialityImpact | string | | H |
action_result.data.\*.host_findings.\*.vulnerabilitiesWithV3.\*.cve | string | | CVE-2017-1000380 |
action_result.data.\*.host_findings.\*.vulnerabilitiesWithV3.\*.integrityImpact | string | | N |
action_result.data.\*.host_findings.\*.vulnerabilitiesWithV3.\*.nvdVersion | numeric | | 3 |
action_result.data.\*.host_findings.\*.vulnerabilitiesWithV3.\*.privilegesRequired | string | | L |
action_result.data.\*.host_findings.\*.vulnerabilitiesWithV3.\*.scope | string | | U |
action_result.data.\*.host_findings.\*.vulnerabilitiesWithV3.\*.summary | string | | sound/core/timer.c in the Linux kernel before 4.11.5 is vulnerable to a data race in the ALSA /dev/snd/timer driver resulting in local users being able to read information belonging to other users, i.e., uninitialized memory contents may be disclosed when a read and an ioctl happen at the same time. |
action_result.data.\*.host_findings.\*.vulnerabilitiesWithV3.\*.threatCount | numeric | | 0 |
action_result.data.\*.host_findings.\*.vulnerabilitiesWithV3.\*.userInteraction | string | | N |
action_result.data.\*.host_findings.\*.xrs3Impact | string | | |
action_result.data.\*.host_findings.\*.xrs3ImpactOnCategory | string | | |
action_result.status | string | | success failed |
action_result.message | string | | Number of host findings: 5, Number of error host findings: 0 |
action_result.summary.number_of_error_host_findings | numeric | | 0 |
action_result.summary.number_of_host_findings | numeric | | 5 |
summary.total_objects | numeric | | 1 |
summary.total_objects_successful | numeric | | 1 |

## action: 'list filter attributes'

List all the filter attributes of a given asset type

Type: **investigate** <br>
Read only: **True**

#### Action Parameters

PARAMETER | REQUIRED | DESCRIPTION | TYPE | CONTAINS
--------- | -------- | ----------- | ---- | --------
**asset_type** | required | Type of the asset of which the filter attributes will be fetched. Example: host, hostFinding, application, applicationFinding | string | |

#### Action Output

DATA PATH | TYPE | CONTAINS | EXAMPLE VALUES
--------- | ---- | -------- | --------------
action_result.parameter.asset_type | string | | hostFinding |
action_result.data.\*.description | string | | Filters vulnerabilities by one or more assessments. |
action_result.data.\*.legacyUid | string | | assessment_labels |
action_result.data.\*.name | string | | Assessment |
action_result.data.\*.operators | string | | RANGE |
action_result.data.\*.type | string | | string |
action_result.data.\*.uid | string | | assessment_labels |
action_result.status | string | | success failed |
action_result.message | string | | Asset filter attributes: 106 |
action_result.summary.asset_filter_attributes | numeric | | 106 |
summary.total_objects | numeric | | 1 |
summary.total_objects_successful | numeric | | 1 |

## action: 'get hosts'

Fetch the details for the host(s) for the given host name or host ID

Type: **investigate** <br>
Read only: **True**

#### Action Parameters

PARAMETER | REQUIRED | DESCRIPTION | TYPE | CONTAINS
--------- | -------- | ----------- | ---- | --------
**host_id** | optional | The host ID of the host to be fetched | numeric | `risksense host id` |
**host_name** | optional | The host name of the host to be fetched | string | `risksense host name` |

#### Action Output

DATA PATH | TYPE | CONTAINS | EXAMPLE VALUES
--------- | ---- | -------- | --------------
action_result.parameter.host_id | numeric | `risksense host id` | 3570163 |
action_result.parameter.host_name | string | `risksense host name` | test host name |
action_result.data.\*.error_hosts.\*.cause | string | | Internal Server Error |
action_result.data.\*.error_hosts.\*.code | numeric | | 500 |
action_result.data.\*.error_hosts.\*.errorRefId | string | | 65983f29-a7cd-4d33-a019-8e220fbdd261 |
action_result.data.\*.error_hosts.\*.id | string | `risksense host id` | 3570163 |
action_result.data.\*.hosts.\*.clientId | numeric | | 747 |
action_result.data.\*.hosts.\*.configurationManagementDB.\*.key | string | | busines_criticality |
action_result.data.\*.hosts.\*.configurationManagementDB.\*.label | string | | Asset Criticality |
action_result.data.\*.hosts.\*.configurationManagementDB.\*.nestedFields.\*.key | string | | connectorName |
action_result.data.\*.hosts.\*.configurationManagementDB.\*.nestedFields.\*.label | string | | Connector Name |
action_result.data.\*.hosts.\*.configurationManagementDB.\*.nestedFields.\*.nestedFields.\*.key | string | | uniqueId |
action_result.data.\*.hosts.\*.configurationManagementDB.\*.nestedFields.\*.nestedFields.\*.label | string | | Unique Id |
action_result.data.\*.hosts.\*.configurationManagementDB.\*.nestedFields.\*.nestedFields.\*.order | numeric | | 0 |
action_result.data.\*.hosts.\*.configurationManagementDB.\*.nestedFields.\*.nestedFields.\*.value | string | | |
action_result.data.\*.hosts.\*.configurationManagementDB.\*.nestedFields.\*.order | numeric | | 0 |
action_result.data.\*.hosts.\*.configurationManagementDB.\*.nestedFields.\*.value | string | | cmdb test |
action_result.data.\*.hosts.\*.configurationManagementDB.\*.order | numeric | | 1 |
action_result.data.\*.hosts.\*.configurationManagementDB.\*.value | string | | |
action_result.data.\*.hosts.\*.criticality | numeric | | 5 |
action_result.data.\*.hosts.\*.discoveredByRS | boolean | | True False |
action_result.data.\*.hosts.\*.discoveredOn | string | | 2007-06-14 |
action_result.data.\*.hosts.\*.external | boolean | | True False |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.critical.filter | string | | [{"field":"vrr_group","exclusive":false,"operator":"EXACT","value":"critical","exclusiveType":null},{"field":"hostId","exclusive":false,"operator":"EXACT","value":"3570163","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.critical.subject | string | | hostFinding |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.critical.value | numeric | | 0 |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.high.filter | string | | [{"field":"vrr_group","exclusive":false,"operator":"EXACT","value":"high","exclusiveType":null},{"field":"hostId","exclusive":false,"operator":"EXACT","value":"3570163","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.high.subject | string | | hostFinding |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.high.value | numeric | | 1 |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.info.filter | string | | [{"field":"vrr_group","exclusive":false,"operator":"EXACT","value":"info","exclusiveType":null},{"field":"hostId","exclusive":false,"operator":"EXACT","value":"3570163","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.info.subject | string | | hostFinding |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.info.value | numeric | | 0 |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.low.filter | string | | [{"field":"vrr_group","exclusive":false,"operator":"EXACT","value":"low","exclusiveType":null},{"field":"hostId","exclusive":false,"operator":"EXACT","value":"3570163","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.low.subject | string | | hostFinding |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.low.value | numeric | | 0 |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.medium.filter | string | | [{"field":"vrr_group","exclusive":false,"operator":"EXACT","value":"medium","exclusiveType":null},{"field":"hostId","exclusive":false,"operator":"EXACT","value":"3570163","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.medium.subject | string | | hostFinding |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.medium.value | numeric | | 0 |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.total.filter | string | | [{"field":"hostId","exclusive":false,"operator":"EXACT","value":"3570163","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null},{"field":"vrr_group","exclusive":false,"operator":"IN","value":"critical,high,medium,low,info","exclusiveType":null}] |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.total.subject | string | | hostFinding |
action_result.data.\*.hosts.\*.findingsByVrrDistribution.total.value | numeric | | 1 |
action_result.data.\*.hosts.\*.findingsDistribution.critical.filter | string | | [{"field":"hostId","exclusive":false,"operator":"EXACT","value":"3570163","exclusiveType":null},{"field":"severity_group","exclusive":false,"operator":"EXACT","value":"critical","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.hosts.\*.findingsDistribution.critical.subject | string | | hostFinding |
action_result.data.\*.hosts.\*.findingsDistribution.critical.value | numeric | | 0 |
action_result.data.\*.hosts.\*.findingsDistribution.high.filter | string | | [{"field":"hostId","exclusive":false,"operator":"EXACT","value":"3570163","exclusiveType":null},{"field":"severity_group","exclusive":false,"operator":"EXACT","value":"high","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.hosts.\*.findingsDistribution.high.subject | string | | hostFinding |
action_result.data.\*.hosts.\*.findingsDistribution.high.value | numeric | | 1 |
action_result.data.\*.hosts.\*.findingsDistribution.info.filter | string | | [{"field":"hostId","exclusive":false,"operator":"EXACT","value":"3570163","exclusiveType":null},{"field":"severity_group","exclusive":false,"operator":"EXACT","value":"info","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.hosts.\*.findingsDistribution.info.subject | string | | hostFinding |
action_result.data.\*.hosts.\*.findingsDistribution.info.value | numeric | | 0 |
action_result.data.\*.hosts.\*.findingsDistribution.low.filter | string | | [{"field":"hostId","exclusive":false,"operator":"EXACT","value":"3570163","exclusiveType":null},{"field":"severity_group","exclusive":false,"operator":"EXACT","value":"low","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.hosts.\*.findingsDistribution.low.subject | string | | hostFinding |
action_result.data.\*.hosts.\*.findingsDistribution.low.value | numeric | | 0 |
action_result.data.\*.hosts.\*.findingsDistribution.medium.filter | string | | [{"field":"hostId","exclusive":false,"operator":"EXACT","value":"3570163","exclusiveType":null},{"field":"severity_group","exclusive":false,"operator":"EXACT","value":"medium","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.hosts.\*.findingsDistribution.medium.subject | string | | hostFinding |
action_result.data.\*.hosts.\*.findingsDistribution.medium.value | numeric | | 0 |
action_result.data.\*.hosts.\*.findingsDistribution.total.filter | string | | [{"field":"hostId","exclusive":false,"operator":"EXACT","value":"3570163","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.hosts.\*.findingsDistribution.total.subject | string | | hostFinding |
action_result.data.\*.hosts.\*.findingsDistribution.total.value | numeric | | 1 |
action_result.data.\*.hosts.\*.group.hasGroupPermission | boolean | | True False |
action_result.data.\*.hosts.\*.group.id | numeric | | 8001 |
action_result.data.\*.hosts.\*.group.name | string | | BU2_Linux |
action_result.data.\*.hosts.\*.groups.\*.hasGroupPermission | boolean | | True False |
action_result.data.\*.hosts.\*.groups.\*.id | numeric | | 8001 |
action_result.data.\*.hosts.\*.groups.\*.name | string | | BU2_Linux |
action_result.data.\*.hosts.\*.hostName | string | `risksense host name` `host name` | q40.ok.it |
action_result.data.\*.hosts.\*.id | numeric | `risksense host id` | 3570163 |
action_result.data.\*.hosts.\*.ipAddress | string | `ip` | 186.75.195.75 |
action_result.data.\*.hosts.\*.isp | string | | |
action_result.data.\*.hosts.\*.lastFoundOn | string | | 2019-04-23 |
action_result.data.\*.hosts.\*.lastScanTime | string | | 2007-06-14T21:14:04 |
action_result.data.\*.hosts.\*.lastThreatTrendingOn | string | | |
action_result.data.\*.hosts.\*.lastVulnTrendingOn | string | | |
action_result.data.\*.hosts.\*.network.id | numeric | | 78038 |
action_result.data.\*.hosts.\*.network.name | string | | IP Network |
action_result.data.\*.hosts.\*.network.type | string | | IP |
action_result.data.\*.hosts.\*.oldestOpenFindingWithThreatDiscoveredOn | string | | 2017-12-07 |
action_result.data.\*.hosts.\*.openCveCount | numeric | | 1 |
action_result.data.\*.hosts.\*.openRansomwareCount | numeric | | 0 |
action_result.data.\*.hosts.\*.openRceAndPeCount | numeric | | 0 |
action_result.data.\*.hosts.\*.openThreatCount | numeric | | 1 |
action_result.data.\*.hosts.\*.operatingSystemScanner.class | string | | Not Reported |
action_result.data.\*.hosts.\*.operatingSystemScanner.family | string | | Solaris |
action_result.data.\*.hosts.\*.operatingSystemScanner.name | string | | Solaris 9-11 |
action_result.data.\*.hosts.\*.operatingSystemScanner.vendor | string | | Sun |
action_result.data.\*.hosts.\*.ports.\*.id | numeric | | 42842256 |
action_result.data.\*.hosts.\*.ports.\*.number | numeric | | 1521 |
action_result.data.\*.hosts.\*.rs3 | numeric | | 459 |
action_result.data.\*.hosts.\*.services | string | | oracle-listener |
action_result.data.\*.hosts.\*.sources.\*.name | string | | QUALYS |
action_result.data.\*.hosts.\*.sources.\*.scannerType | string | | |
action_result.data.\*.hosts.\*.sources.\*.uuid | string | | QUALYS_SCANNER |
action_result.data.\*.hosts.\*.srsLastScanTime | string | | |
action_result.data.\*.hosts.\*.tagIds | numeric | | 244024 |
action_result.data.\*.hosts.\*.tags.\*.category | string | | CUSTOM |
action_result.data.\*.hosts.\*.tags.\*.color | string | `risksense tag color` | #648d9f |
action_result.data.\*.hosts.\*.tags.\*.created | string | | 2020-05-03T14:06:25 |
action_result.data.\*.hosts.\*.tags.\*.description | string | | Tag Created for xyz |
action_result.data.\*.hosts.\*.tags.\*.id | numeric | | 243611 |
action_result.data.\*.hosts.\*.tags.\*.name | string | `risksense tag name` | xyz |
action_result.data.\*.hosts.\*.tags.\*.updated | string | | 2020-05-03T14:06:25 |
action_result.data.\*.hosts.\*.trending | boolean | | True False |
action_result.data.\*.hosts.\*.xRS3 | string | | |
action_result.data.\*.hosts.\*.xRS3date | string | | |
action_result.status | string | | success failed |
action_result.message | string | | Number of hosts: 1, Number of error hosts: 0 |
action_result.summary.number_of_error_hosts | numeric | | 0 |
action_result.summary.number_of_hosts | numeric | | 1 |
summary.total_objects | numeric | | 1 |
summary.total_objects_successful | numeric | | 1 |

## action: 'get host finding'

Fetch the details for the single host finding for the given host finding ID

Type: **investigate** <br>
Read only: **True**

#### Action Parameters

PARAMETER | REQUIRED | DESCRIPTION | TYPE | CONTAINS
--------- | -------- | ----------- | ---- | --------
**host_finding_id** | required | The host finding ID of the host finding to be fetched | numeric | `risksense host finding id` |

#### Action Output

DATA PATH | TYPE | CONTAINS | EXAMPLE VALUES
--------- | ---- | -------- | --------------
action_result.parameter.host_finding_id | numeric | `risksense host finding id` | 115469504 |
action_result.data.\*.error_host_findings.\*.cause | string | | Internal Server Error |
action_result.data.\*.error_host_findings.\*.code | numeric | | 500 |
action_result.data.\*.error_host_findings.\*.errorRefId | string | | 65983f29-a7cd-4d33-a019-8e220fbdd261 |
action_result.data.\*.error_host_findings.\*.id | string | `risksense host finding id` | 115469504 |
action_result.data.\*.host_findings.\*.additionalInfo | string | | |
action_result.data.\*.host_findings.\*.additionalInfo.additional_info | string | | SOA EXPIRE property and TTL value not in recommended range. |
action_result.data.\*.host_findings.\*.assessments.\*.date | string | | 2019-04-23T00:00:00 |
action_result.data.\*.host_findings.\*.assessments.\*.id | numeric | | 67442 |
action_result.data.\*.host_findings.\*.assessments.\*.name | string | | First Assessment |
action_result.data.\*.host_findings.\*.assignments.\*.email | string | | robert.brown@risksense.com |
action_result.data.\*.host_findings.\*.assignments.\*.firstName | string | | Robert |
action_result.data.\*.host_findings.\*.assignments.\*.id | numeric | | 582 |
action_result.data.\*.host_findings.\*.assignments.\*.lastName | string | | Brown |
action_result.data.\*.host_findings.\*.assignments.\*.receiveEmails | boolean | | True False |
action_result.data.\*.host_findings.\*.assignments.\*.username | string | | HM |
action_result.data.\*.host_findings.\*.authScanDetail | string | | |
action_result.data.\*.host_findings.\*.description | string | | Solaris 10 and 11 hosts are vulnerable to a telnet daemon flaw. <P> The telnet daemon passes switches directly to the login process which looks for a switch that allows root to login to any account without a password. If your telnet daemon is running as root it allows unauthenticated remote logins. <P> Telnet poses a risk because data transferred between clients may not be encrypted. Telnet is also a frequent target for port scanners.<BR>An attacker can login with any account without a password. |
action_result.data.\*.host_findings.\*.detailedDescription | string | | |
action_result.data.\*.host_findings.\*.detailedSolution | string | | |
action_result.data.\*.host_findings.\*.discoveredOn | string | | 2010-07-22 |
action_result.data.\*.host_findings.\*.dns | string | | |
action_result.data.\*.host_findings.\*.findingType | string | | Auth/Unauthenticated |
action_result.data.\*.host_findings.\*.group.hasGroupPermission | boolean | | True False |
action_result.data.\*.host_findings.\*.group.id | numeric | | 7990 |
action_result.data.\*.host_findings.\*.group.name | string | | Default Group |
action_result.data.\*.host_findings.\*.groups.\*.hasGroupPermission | boolean | | True False |
action_result.data.\*.host_findings.\*.groups.\*.id | numeric | | 7990 |
action_result.data.\*.host_findings.\*.groups.\*.name | string | | Default Group |
action_result.data.\*.host_findings.\*.host.criticality | numeric | | 5 |
action_result.data.\*.host_findings.\*.host.external | boolean | | True False |
action_result.data.\*.host_findings.\*.host.hostId | numeric | `risksense host id` | 3569980 |
action_result.data.\*.host_findings.\*.host.hostName | string | `risksense host name` `host name` | lmd.ql.nl |
action_result.data.\*.host_findings.\*.host.ipAddress | string | `ip` | 31.207.62.145 |
action_result.data.\*.host_findings.\*.host.lastScannedTime | string | | |
action_result.data.\*.host_findings.\*.host.ports.\*.id | numeric | | 42841324 |
action_result.data.\*.host_findings.\*.host.ports.\*.number | numeric | | 21 |
action_result.data.\*.host_findings.\*.host.rs3 | numeric | | 604 |
action_result.data.\*.host_findings.\*.id | numeric | `risksense host finding id` | 115469504 |
action_result.data.\*.host_findings.\*.lastFoundOn | string | | 2010-07-22 |
action_result.data.\*.host_findings.\*.machineId | string | | |
action_result.data.\*.host_findings.\*.netbios | string | | |
action_result.data.\*.host_findings.\*.network.id | numeric | | 78038 |
action_result.data.\*.host_findings.\*.network.name | string | | IP Network |
action_result.data.\*.host_findings.\*.network.type | string | | IP |
action_result.data.\*.host_findings.\*.output | string | | Detected service telnet and os SOLARIS 9-11 |
action_result.data.\*.host_findings.\*.patches.\*.name | string | | qualys236567 |
action_result.data.\*.host_findings.\*.patches.\*.url | string | `url` | https://access.redhat.com/errata/RHSA-2017:3315 |
action_result.data.\*.host_findings.\*.port | numeric | | 445 |
action_result.data.\*.host_findings.\*.resolvedOn | string | | 2019-06-12 |
action_result.data.\*.host_findings.\*.riskRating | numeric | | 10 |
action_result.data.\*.host_findings.\*.scannerName | string | | QUALYS |
action_result.data.\*.host_findings.\*.scannerPluginStatus | string | | |
action_result.data.\*.host_findings.\*.scannerReferences.\*.refType | string | | BUGTRAQ |
action_result.data.\*.host_findings.\*.scannerReferences.\*.referencesInfo.\*.referenceId | string | | 22512 |
action_result.data.\*.host_findings.\*.scannerReferences.\*.referencesInfo.\*.url | string | `url` | http://www.securityfocus.com/bid/22512 |
action_result.data.\*.host_findings.\*.severity | numeric | | 10 |
action_result.data.\*.host_findings.\*.severityEmbedded.aggregated | numeric | | 10 |
action_result.data.\*.host_findings.\*.severityEmbedded.combined | numeric | | 10 |
action_result.data.\*.host_findings.\*.severityEmbedded.cvssV2 | numeric | | 10 |
action_result.data.\*.host_findings.\*.severityEmbedded.cvssV3 | numeric | | 8.1 |
action_result.data.\*.host_findings.\*.severityEmbedded.expirationDate | string | | |
action_result.data.\*.host_findings.\*.severityEmbedded.overridden | boolean | | True False |
action_result.data.\*.host_findings.\*.severityEmbedded.scanner | string | | 5 |
action_result.data.\*.host_findings.\*.severityEmbedded.state | string | | |
action_result.data.\*.host_findings.\*.severityEmbedded.stateName | string | | |
action_result.data.\*.host_findings.\*.solution | string | | <B>SPARC:</B> <BR>Install patch <A HREF="https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=1001064.1" TARGET="_blank">120068-03</A> <P><B>x86:</B>Install patch <A HREF="https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=1001064.1" TARGET="_blank">120069-02</A><BR> A newer patch <A HREF="https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=1001064.1" TARGET="_blank">125419-01</A> is also available which obsoletes 120069-02. <P><B> Workaround:<BR> </B> <BR>To workaround this issue, the telnet service can be disabled as in the following example (Note that this will remove the functionality of the in.telnetd daemon on that host): <P> # svcadm disable svc:/network/telnet:default <P>In addition, it is also possible to uncomment (or add) the 'CONSOLE' line in the "/etc/default/login" file so that it looks similar to the following: <P> CONSOLE=/dev/console <P>However, this will only prevent unauthorized access to the root account; other user accounts will still be affected by this issue. <P>Patch:<BR> Following are links for downloading patches to fix the vulnerabilities: <P> <A HREF="https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=1001064.1" TARGET="_blank">6523815: Solaris (telnetd)</A> <P>Virtual Patches:<BR> \<A HREF="http://www.trendmicro.com/vulnerabilitycontrols "TARGET="\_blank">Trend Micro Virtual Patching</A><BR> Virtual Patch #1000942: Solaris Telnetd User Authentication Bypass Vulnerability<BR> <br/> |
action_result.data.\*.host_findings.\*.source | string | | QUALYS |
action_result.data.\*.host_findings.\*.sourceId | string | | QUALYS38574 |
action_result.data.\*.host_findings.\*.statusEmbedded.dueDate | string | | 2020-05-15T00:00:00 |
action_result.data.\*.host_findings.\*.statusEmbedded.durationInDays | string | | 3246 |
action_result.data.\*.host_findings.\*.statusEmbedded.expirationDate | string | | |
action_result.data.\*.host_findings.\*.statusEmbedded.state | string | | ACCEPTED |
action_result.data.\*.host_findings.\*.statusEmbedded.stateDescription | string | | Finding was approved in risk acceptance workflow |
action_result.data.\*.host_findings.\*.statusEmbedded.stateName | string | | RA Approved |
action_result.data.\*.host_findings.\*.statusEmbedded.status | boolean | | True False |
action_result.data.\*.host_findings.\*.tags.\*.category | string | | Location |
action_result.data.\*.host_findings.\*.tags.\*.color | string | `risksense tag color` | #dd8361 |
action_result.data.\*.host_findings.\*.tags.\*.created | string | | 2019-04-24T21:35:12 |
action_result.data.\*.host_findings.\*.tags.\*.description | string | | This is a test description for the tag |
action_result.data.\*.host_findings.\*.tags.\*.id | numeric | | 215551 |
action_result.data.\*.host_findings.\*.tags.\*.name | string | `risksense tag name` | Data_Center_1 |
action_result.data.\*.host_findings.\*.tags.\*.updated | string | | 2020-05-18T17:56:21 |
action_result.data.\*.host_findings.\*.tagsAsset.\*.category | string | | Location |
action_result.data.\*.host_findings.\*.tagsAsset.\*.color | string | `risksense tag color` | #dd8361 |
action_result.data.\*.host_findings.\*.tagsAsset.\*.created | string | | 2019-04-24T21:35:12 |
action_result.data.\*.host_findings.\*.tagsAsset.\*.description | string | | This is a test description for the tag |
action_result.data.\*.host_findings.\*.tagsAsset.\*.id | numeric | | 215551 |
action_result.data.\*.host_findings.\*.tagsAsset.\*.name | string | `risksense tag name` | Data_Center_1 |
action_result.data.\*.host_findings.\*.tagsAsset.\*.updated | string | | 2020-05-18T17:56:21 |
action_result.data.\*.host_findings.\*.threats.threatLastTrendingOn | string | | |
action_result.data.\*.host_findings.\*.threats.threats.\*.category | string | | Exploit |
action_result.data.\*.host_findings.\*.threats.threats.\*.cves | string | | CVE-2007-0882 |
action_result.data.\*.host_findings.\*.threats.threats.\*.description | string | | This module exploits the argument injection vulnerability in the telnet daemon (in.telnetd) of Solaris 10 and 11. |
action_result.data.\*.host_findings.\*.threats.threats.\*.details | string | | |
action_result.data.\*.host_findings.\*.threats.threats.\*.link | string | `url` | https://www.rapid7.com/db/modules/exploit/solaris/telnet/fuser |
action_result.data.\*.host_findings.\*.threats.threats.\*.published | string | | 2007-02-17T00:00:00 |
action_result.data.\*.host_findings.\*.threats.threats.\*.severity | string | | |
action_result.data.\*.host_findings.\*.threats.threats.\*.source | string | | METASPLOIT |
action_result.data.\*.host_findings.\*.threats.threats.\*.threatLastTrendingOn | string | | |
action_result.data.\*.host_findings.\*.threats.threats.\*.title | string | | Sun Solaris Telnet Remote Authentication Bypass Vulnerability |
action_result.data.\*.host_findings.\*.threats.threats.\*.trending | boolean | | True False |
action_result.data.\*.host_findings.\*.threats.threats.\*.updated | string | | 2020-02-13T15:32:52 |
action_result.data.\*.host_findings.\*.threats.trending | boolean | | True False |
action_result.data.\*.host_findings.\*.title | string | | Solaris 10 and Solaris 11 (SolarisExpress) Remote Access Telnet Daemon Flaw |
action_result.data.\*.host_findings.\*.vulnerabilities.trending | boolean | | True False |
action_result.data.\*.host_findings.\*.vulnerabilities.vulnInfoList.\*.accessComplexity | string | | Low |
action_result.data.\*.host_findings.\*.vulnerabilities.vulnInfoList.\*.attackVector | string | | Network |
action_result.data.\*.host_findings.\*.vulnerabilities.vulnInfoList.\*.authentication | string | | None |
action_result.data.\*.host_findings.\*.vulnerabilities.vulnInfoList.\*.availabilityImpact | string | | Complete |
action_result.data.\*.host_findings.\*.vulnerabilities.vulnInfoList.\*.baseScore | numeric | | 10 |
action_result.data.\*.host_findings.\*.vulnerabilities.vulnInfoList.\*.confidentialityImpact | string | | Complete |
action_result.data.\*.host_findings.\*.vulnerabilities.vulnInfoList.\*.cve | string | | CVE-2007-0882 |
action_result.data.\*.host_findings.\*.vulnerabilities.vulnInfoList.\*.integrity | string | | Complete |
action_result.data.\*.host_findings.\*.vulnerabilities.vulnInfoList.\*.summary | string | | Argument injection vulnerability in the telnet daemon (in.telnetd) in Solaris 10 and 11 (SunOS 5.10 and 5.11) misinterprets certain client "-f" sequences as valid requests for the login program to skip authentication, which allows remote attackers to log into certain accounts, as demonstrated by the bin account. |
action_result.data.\*.host_findings.\*.vulnerabilities.vulnInfoList.\*.threatCount | numeric | | 5 |
action_result.data.\*.host_findings.\*.vulnerabilities.vulnInfoList.\*.trending | boolean | | True False |
action_result.data.\*.host_findings.\*.vulnerabilities.vulnInfoList.\*.vulnLastTrendingOn | string | | |
action_result.data.\*.host_findings.\*.vulnerabilities.vulnLastTrendingOn | string | | |
action_result.data.\*.host_findings.\*.xrs3Impact | string | | |
action_result.data.\*.host_findings.\*.xrs3ImpactOnCategory | string | | |
action_result.status | string | | success failed |
action_result.message | string | | Number of host findings: 1, Number of error host findings: 0 |
action_result.summary.number_of_error_host_findings | numeric | | 0 |
action_result.summary.number_of_host_findings | numeric | | 1 |
summary.total_objects | numeric | | 1 |
summary.total_objects_successful | numeric | | 1 |

## action: 'get app'

Fetch the details for the single app for the given app ID

Type: **investigate** <br>
Read only: **True**

#### Action Parameters

PARAMETER | REQUIRED | DESCRIPTION | TYPE | CONTAINS
--------- | -------- | ----------- | ---- | --------
**app_id** | required | The app ID of the application to be fetched | numeric | `risksense app id` |

#### Action Output

DATA PATH | TYPE | CONTAINS | EXAMPLE VALUES
--------- | ---- | -------- | --------------
action_result.parameter.app_id | numeric | `risksense app id` | 18267 |
action_result.data.\*.applications.\*.clientId | numeric | | 747 |
action_result.data.\*.applications.\*.configurationManagementDB.ferpaComplianceAsset | boolean | | True False |
action_result.data.\*.applications.\*.configurationManagementDB.hipaaComplianceAsset | boolean | | True False |
action_result.data.\*.applications.\*.configurationManagementDB.lastScanDate | string | | |
action_result.data.\*.applications.\*.configurationManagementDB.location | string | | |
action_result.data.\*.applications.\*.configurationManagementDB.macAddress | string | | |
action_result.data.\*.applications.\*.configurationManagementDB.managedBy | string | | |
action_result.data.\*.applications.\*.configurationManagementDB.manufacturedBy | string | | |
action_result.data.\*.applications.\*.configurationManagementDB.model | string | | |
action_result.data.\*.applications.\*.configurationManagementDB.operatingSystem | string | | |
action_result.data.\*.applications.\*.configurationManagementDB.ownedBy | string | | |
action_result.data.\*.applications.\*.configurationManagementDB.pciComplianceAsset | boolean | | True False |
action_result.data.\*.applications.\*.configurationManagementDB.supportGroup | string | | |
action_result.data.\*.applications.\*.configurationManagementDB.supportedBy | string | | |
action_result.data.\*.applications.\*.configurationManagementDB.sysId | string | | |
action_result.data.\*.applications.\*.description | string | | |
action_result.data.\*.applications.\*.discoveredOn | string | | 2019-04-24 |
action_result.data.\*.applications.\*.findingsByVrrDistribution.critical.filter | string | | [{"field":"vrr_group","exclusive":false,"operator":"EXACT","value":"critical","exclusiveType":null},{"field":"application.id","exclusive":false,"operator":"EXACT","value":"18267","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.applications.\*.findingsByVrrDistribution.critical.subject | string | | applicationFinding |
action_result.data.\*.applications.\*.findingsByVrrDistribution.critical.value | numeric | | 0 |
action_result.data.\*.applications.\*.findingsByVrrDistribution.high.filter | string | | [{"field":"vrr_group","exclusive":false,"operator":"EXACT","value":"high","exclusiveType":null},{"field":"application.id","exclusive":false,"operator":"EXACT","value":"18267","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.applications.\*.findingsByVrrDistribution.high.subject | string | | applicationFinding |
action_result.data.\*.applications.\*.findingsByVrrDistribution.high.value | numeric | | 0 |
action_result.data.\*.applications.\*.findingsByVrrDistribution.info.filter | string | | [{"field":"vrr_group","exclusive":false,"operator":"EXACT","value":"info","exclusiveType":null},{"field":"application.id","exclusive":false,"operator":"EXACT","value":"18267","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.applications.\*.findingsByVrrDistribution.info.subject | string | | applicationFinding |
action_result.data.\*.applications.\*.findingsByVrrDistribution.info.value | numeric | | 0 |
action_result.data.\*.applications.\*.findingsByVrrDistribution.low.filter | string | | [{"field":"vrr_group","exclusive":false,"operator":"EXACT","value":"low","exclusiveType":null},{"field":"application.id","exclusive":false,"operator":"EXACT","value":"18267","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.applications.\*.findingsByVrrDistribution.low.subject | string | | applicationFinding |
action_result.data.\*.applications.\*.findingsByVrrDistribution.low.value | numeric | | 8 |
action_result.data.\*.applications.\*.findingsByVrrDistribution.medium.filter | string | | [{"field":"vrr_group","exclusive":false,"operator":"EXACT","value":"medium","exclusiveType":null},{"field":"application.id","exclusive":false,"operator":"EXACT","value":"18267","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.applications.\*.findingsByVrrDistribution.medium.subject | string | | applicationFinding |
action_result.data.\*.applications.\*.findingsByVrrDistribution.medium.value | numeric | | 4 |
action_result.data.\*.applications.\*.findingsByVrrDistribution.total.filter | string | | [{"field":"application.id","exclusive":false,"operator":"EXACT","value":"18267","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null},{"field":"vrr_group","exclusive":false,"operator":"IN","value":"critical,high,medium,low,info","exclusiveType":null}] |
action_result.data.\*.applications.\*.findingsByVrrDistribution.total.subject | string | | applicationFinding |
action_result.data.\*.applications.\*.findingsByVrrDistribution.total.value | numeric | | 12 |
action_result.data.\*.applications.\*.findingsDistribution.critical.filter | string | | [{"field":"application.id","exclusive":false,"operator":"EXACT","value":"18267","exclusiveType":null},{"field":"severity_group","exclusive":false,"operator":"EXACT","value":"critical","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.applications.\*.findingsDistribution.critical.subject | string | | applicationFinding |
action_result.data.\*.applications.\*.findingsDistribution.critical.value | numeric | | 0 |
action_result.data.\*.applications.\*.findingsDistribution.high.filter | string | | [{"field":"application.id","exclusive":false,"operator":"EXACT","value":"18267","exclusiveType":null},{"field":"severity_group","exclusive":false,"operator":"EXACT","value":"high","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.applications.\*.findingsDistribution.high.subject | string | | applicationFinding |
action_result.data.\*.applications.\*.findingsDistribution.high.value | numeric | | 0 |
action_result.data.\*.applications.\*.findingsDistribution.info.filter | string | | [{"field":"application.id","exclusive":false,"operator":"EXACT","value":"18267","exclusiveType":null},{"field":"severity_group","exclusive":false,"operator":"EXACT","value":"info","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.applications.\*.findingsDistribution.info.subject | string | | applicationFinding |
action_result.data.\*.applications.\*.findingsDistribution.info.value | numeric | | 0 |
action_result.data.\*.applications.\*.findingsDistribution.low.filter | string | | [{"field":"application.id","exclusive":false,"operator":"EXACT","value":"18267","exclusiveType":null},{"field":"severity_group","exclusive":false,"operator":"EXACT","value":"low","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.applications.\*.findingsDistribution.low.subject | string | | applicationFinding |
action_result.data.\*.applications.\*.findingsDistribution.low.value | numeric | | 12 |
action_result.data.\*.applications.\*.findingsDistribution.medium.filter | string | | [{"field":"application.id","exclusive":false,"operator":"EXACT","value":"18267","exclusiveType":null},{"field":"severity_group","exclusive":false,"operator":"EXACT","value":"medium","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.applications.\*.findingsDistribution.medium.subject | string | | applicationFinding |
action_result.data.\*.applications.\*.findingsDistribution.medium.value | numeric | | 0 |
action_result.data.\*.applications.\*.findingsDistribution.total.filter | string | | [{"field":"application.id","exclusive":false,"operator":"EXACT","value":"18267","exclusiveType":null},{"field":"generic_state","exclusive":false,"operator":"EXACT","value":"Open","exclusiveType":null}] |
action_result.data.\*.applications.\*.findingsDistribution.total.subject | string | | applicationFinding |
action_result.data.\*.applications.\*.findingsDistribution.total.value | numeric | | 12 |
action_result.data.\*.applications.\*.group.hasGroupPermission | boolean | | True False |
action_result.data.\*.applications.\*.group.id | numeric | | 7990 |
action_result.data.\*.applications.\*.group.name | string | | Default Group |
action_result.data.\*.applications.\*.groups.\*.hasGroupPermission | boolean | | True False |
action_result.data.\*.applications.\*.groups.\*.id | numeric | | 7990 |
action_result.data.\*.applications.\*.groups.\*.name | string | | Default Group |
action_result.data.\*.applications.\*.hostId | string | | |
action_result.data.\*.applications.\*.icons.\*.overlayText | string | | |
action_result.data.\*.applications.\*.icons.\*.type | string | | BURP_SUITE_SCANNER |
action_result.data.\*.applications.\*.id | numeric | `risksense app id` | 18267 |
action_result.data.\*.applications.\*.lastFoundOn | string | | 2019-04-23 |
action_result.data.\*.applications.\*.name | string | | https://websvrlpar/ |
action_result.data.\*.applications.\*.network.id | numeric | | 78038 |
action_result.data.\*.applications.\*.network.name | string | | IP Network |
action_result.data.\*.applications.\*.network.type | string | | IP |
action_result.data.\*.applications.\*.owasps.\*.acronym | string | | A6 |
action_result.data.\*.applications.\*.owasps.\*.businessRisk | string | | Adversaries can exploit unpatched flaws, default accounts, unprotected files, directory listings, etc. to gain access to unauthorized information or to escalate privileges. |
action_result.data.\*.applications.\*.owasps.\*.customLabel | string | | Security Misconfiguration (A6) |
action_result.data.\*.applications.\*.owasps.\*.cwe | string | | 1032 |
action_result.data.\*.applications.\*.owasps.\*.dateAdded | string | | 2018-06-07T20:06:46 |
action_result.data.\*.applications.\*.owasps.\*.description | string | | Am I Vulnerable To 'Security Misconfiguration'? Is your application missing the proper security hardening across any part of the application stack? Including: Is any of your software out of date? This includes the OS, Web/App Server, DBMS, applications, and all code libraries (see new A9). Are any unnecessary features enabled or installed (e.g., ports, services, pages, accounts, privileges)? Are default accounts and their passwords still enabled and unchanged? Does your error handling reveal stack traces or other overly informative error messages to users? Are the security settings in your development frameworks (e.g., Struts, Spring, ASP.NET) and libraries not set to secure values? Without a concerted, repeatable application security configuration process, systems are at a higher risk. |
action_result.data.\*.applications.\*.owasps.\*.filterUrl | string | | [{"field":"application.id","exclusive":false,"operator":"EXACT","value":"18267","exclusiveType":null},{"field":"owasps","exclusive":false,"operator":"EXACT","value":"A6 - Security Misconfiguration","exclusiveType":null}] |
action_result.data.\*.applications.\*.owasps.\*.findingCount | numeric | | 1 |
action_result.data.\*.applications.\*.owasps.\*.label | string | | (CWE-1032) |
action_result.data.\*.applications.\*.owasps.\*.remediation | string | | Maintain a process for building hardened systems. Rapidly deploy patches for the framework, operating system, and application software. |
action_result.data.\*.applications.\*.owasps.\*.solution | string | | How Do I Prevent 'Security Misconfiguration'? The primary recommendations are to establish all of the following: A repeatable hardening process that makes it fast and easy to deploy another environment that is properly locked down. Development, QA, and production environments should all be configured identically (with different passwords used in each environment). This process should be automated to minimize the effort required to set up a new secure environment. A process for keeping abreast of and deploying all new software updates and patches in a timely manner to each deployed environment. This needs to include all code libraries as well (see new A9). A strong application architecture that provides effective, secure separation between components. Consider running scans and doing audits periodically to help detect future misconfigurations or missing patches. |
action_result.data.\*.applications.\*.owasps.\*.title | string | | Security Misconfiguration |
action_result.data.\*.applications.\*.owasps.\*.urlCount | numeric | | 1 |
action_result.data.\*.applications.\*.owasps.\*.volume | numeric | | 1 |
action_result.data.\*.applications.\*.sources.\*.name | string | | BURP |
action_result.data.\*.applications.\*.sources.\*.scannerType | string | | DAST |
action_result.data.\*.applications.\*.sources.\*.uuid | string | | BURP |
action_result.data.\*.applications.\*.tags.\*.category | string | | Custom |
action_result.data.\*.applications.\*.tags.\*.color | string | `risksense tag color` | #de903d |
action_result.data.\*.applications.\*.tags.\*.created | string | | 2020-05-29T20:27:20 |
action_result.data.\*.applications.\*.tags.\*.description | string | | This is test description for the tag |
action_result.data.\*.applications.\*.tags.\*.id | numeric | | 248450 |
action_result.data.\*.applications.\*.tags.\*.name | string | `risksense tag name` | Application and Network |
action_result.data.\*.applications.\*.tags.\*.updated | string | | 2020-05-29T20:27:20 |
action_result.data.\*.applications.\*.uri | string | `url` | https://websvrlpar/ |
action_result.data.\*.applications.\*.urlCount | numeric | | 4 |
action_result.data.\*.applications.\*.wascs.\*.dateAdded | string | | 2015-03-07T06:07:09 |
action_result.data.\*.applications.\*.wascs.\*.id | string | | 8 |
action_result.data.\*.applications.\*.wascs.\*.title | string | | Cross-site Scripting |
action_result.data.\*.error_applications.\*.code | numeric | | 500 |
action_result.data.\*.error_applications.\*.errorRefId | string | | 65983f29-a7cd-4d33-a019-8e220fbdd261 |
action_result.data.\*.error_applications.\*.id | string | `risksense app id` | 18268 |
action_result.status | string | | success failed |
action_result.message | string | | Number of error applications: 0, Number of applications: 1 |
action_result.summary.number_of_applications | numeric | | 1 |
action_result.summary.number_of_error_applications | numeric | | 0 |
summary.total_objects | numeric | | 1 |
summary.total_objects_successful | numeric | | 1 |

## action: 'list vulnerabilities'

List all the vulnerabilities

Type: **investigate** <br>
Read only: **True**

#### Action Parameters

PARAMETER | REQUIRED | DESCRIPTION | TYPE | CONTAINS
--------- | -------- | ----------- | ---- | --------
**host_finding_id** | required | The host finding ID for which the vulnerabilities is to be fetched | numeric | `risksense host finding id` |

#### Action Output

DATA PATH | TYPE | CONTAINS | EXAMPLE VALUES
--------- | ---- | -------- | --------------
action_result.parameter.host_finding_id | numeric | `risksense host finding id` | 115469504 |
action_result.data.\*.error_host_findings.\*.cause | string | | Internal Server Error |
action_result.data.\*.error_host_findings.\*.code | numeric | | 500 |
action_result.data.\*.error_host_findings.\*.errorRefId | string | | 65983f29-a7cd-4d33-a019-8e220fbdd261 |
action_result.data.\*.error_host_findings.\*.id | string | `risksense host finding id` | 115469504 |
action_result.data.\*.vulnerability_list.\*.accessComplexity | string | | Low |
action_result.data.\*.vulnerability_list.\*.attackVector | string | | Network |
action_result.data.\*.vulnerability_list.\*.authentication | string | | None |
action_result.data.\*.vulnerability_list.\*.availabilityImpact | string | | Complete |
action_result.data.\*.vulnerability_list.\*.baseScore | numeric | | 10 |
action_result.data.\*.vulnerability_list.\*.confidentialityImpact | string | | Complete |
action_result.data.\*.vulnerability_list.\*.cve | string | | CVE-2007-0882 |
action_result.data.\*.vulnerability_list.\*.integrity | string | | Complete |
action_result.data.\*.vulnerability_list.\*.summary | string | | Argument injection vulnerability in the telnet daemon (in.telnetd) in Solaris 10 and 11 (SunOS 5.10 and 5.11) misinterprets certain client "-f" sequences as valid requests for the login program to skip authentication, which allows remote attackers to log into certain accounts, as demonstrated by the bin account. |
action_result.data.\*.vulnerability_list.\*.threatCount | numeric | | 5 |
action_result.data.\*.vulnerability_list.\*.trending | boolean | | True False |
action_result.data.\*.vulnerability_list.\*.vulnLastTrendingOn | string | | |
action_result.data.\*.vulnerability_with_v3_list.\*.attackComplexity | string | | H |
action_result.data.\*.vulnerability_with_v3_list.\*.attackVector | string | | N |
action_result.data.\*.vulnerability_with_v3_list.\*.availabilityImpact | string | | H |
action_result.data.\*.vulnerability_with_v3_list.\*.baseScore | numeric | | 7.5 |
action_result.data.\*.vulnerability_with_v3_list.\*.confidentialityImpact | string | | H |
action_result.data.\*.vulnerability_with_v3_list.\*.cve | string | | CVE-2020-0674 |
action_result.data.\*.vulnerability_with_v3_list.\*.integrityImpact | string | | H |
action_result.data.\*.vulnerability_with_v3_list.\*.nvdVersion | numeric | | 3.1 |
action_result.data.\*.vulnerability_with_v3_list.\*.privilegesRequired | string | | N |
action_result.data.\*.vulnerability_with_v3_list.\*.scope | string | | U |
action_result.data.\*.vulnerability_with_v3_list.\*.summary | string | | A remote code execution vulnerability exists in the way that the scripting engine handles objects in memory in Internet Explorer, aka 'Scripting Engine Memory Corruption Vulnerability'. This CVE ID is unique from CVE-2020-0673, CVE-2020-0710, CVE-2020-0711, CVE-2020-0712, CVE-2020-0713, CVE-2020-0767. |
action_result.data.\*.vulnerability_with_v3_list.\*.threatCount | numeric | | 0 |
action_result.data.\*.vulnerability_with_v3_list.\*.userInteraction | string | | R |
action_result.status | string | | success failed |
action_result.message | string | | Number of v2 vulnerabilities: 1, Number of v3 vulnerabilities: 1, Number of error host findings: 0 |
action_result.summary.number_of_error_host_findings | numeric | | 0 |
action_result.summary.number_of_v2_vulnerabilities | numeric | | 1 |
action_result.summary.number_of_v3_vulnerabilities | numeric | | 1 |
summary.total_objects | numeric | | 1 |
summary.total_objects_successful | numeric | | 1 |

## action: 'tag asset'

Tag the assets that are fetched using the filter

Type: **generic** <br>
Read only: **False**

<ul><li>The <b>fieldname</b>, <b>operator</b>, <b>value</b>, and <b>exclusivity</b> parameters are used to create a filter. So, the length of these four parameters must be the same.</li></ul>

#### Action Parameters

PARAMETER | REQUIRED | DESCRIPTION | TYPE | CONTAINS
--------- | -------- | ----------- | ---- | --------
**tag_name** | required | Name of the tag to be associated | string | `risksense tag name` |
**entity_type** | required | Type of the asset/entity to which the tag will be applied | string | |
**fieldname** | optional | Attributes of the asset type to filter the results (allows comma-separated) | string | |
**operator** | optional | Operators to be applied on the provided fieldnames (allows comma-separated) | string | |
**value** | optional | Values for the respective fieldnames (allows JSON formatted list) | string | |
**exclusivity** | optional | This parameter allows the user to determine whether to fetch the results that are matching the filter criteria (defined by the Fieldname, Operator, and Value parameter) or to fetch the results that are not matching the filter criteria | string | |
**create_new_tag** | optional | Create a new tag or not if the tag does not exist | boolean | |
**tag_type** | optional | Type of the new tag (required field when Create New Tag is enabled) | string | |
**tag_description** | optional | Description of the new tag (required field when Create New Tag is enabled) | string | |
**tag_owner_id** | optional | Owner of the new tag (required field when Create New Tag is enabled) | numeric | `risksense owner id` |
**tag_color** | optional | Color of the new tag (required field when Create New Tag is enabled) | string | `risksense tag color` |
**propagate_to_all_findings** | optional | Detonates if an asset tag should be applied to all its findings (required field when Create New Tag is enabled) | boolean | |

#### Action Output

DATA PATH | TYPE | CONTAINS | EXAMPLE VALUES
--------- | ---- | -------- | --------------
action_result.parameter.entity_type | string | | host hostFinding application applicationFinding |
action_result.parameter.create_new_tag | boolean | | True False |
action_result.parameter.exclusivity | string | | false true |
action_result.parameter.fieldname | string | | hostName |
action_result.parameter.operator | string | | EXACT |
action_result.parameter.propagate_to_all_findings | boolean | | True False |
action_result.parameter.tag_color | string | `risksense tag color` | #648d9f |
action_result.parameter.tag_description | string | | Test tag description |
action_result.parameter.tag_name | string | `risksense tag name` | ph new test tag |
action_result.parameter.tag_owner_id | numeric | `risksense owner id` | 5965 |
action_result.parameter.tag_type | string | | CUSTOM LOCATION COMPLIANCE REMEDIATION PEOPLE SCANNER CMDB |
action_result.parameter.value | string | | ["image1"] |
action_result.data.\*.created | string | | 2020-06-03T10:21:21 |
action_result.data.\*.id | numeric | | 2643271 |
action_result.status | string | | success failed |
action_result.message | string | | Tag got associated successfully |
action_result.summary.tag_id | numeric | | 249650 |
summary.total_objects | numeric | | 1 |
summary.total_objects_successful | numeric | | 1 |

______________________________________________________________________

Auto-generated Splunk SOAR Connector documentation.

Copyright 2026 Splunk Inc.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing,
software distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and limitations under the License.

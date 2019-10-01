## Security

[Start report](#start-report) and [Get report](#get-report) endpoints protected by [Basic auth]#(https://en.wikipedia.org/wiki/Basic_access_authentication).

## Methods

### Events

#### Create events

`POST /events`

Receives an object with array of events `{ 'events': [ {...}, {...}, ... ]}`. Structure of each event (all fields required): 

| Field          | Description                                                       | Example   |
| -------------- | ----------------------------------------------------------------- | ---------- |
| `customer`     | The name of the customer                                          | `TGAM`        |
| `product`      | The name of the product                                           | `PORTFOLIO`        |
| `type`         | The type of event                                                 | `PORTFOLIO-APPLICATION-LOADED`        |
| `timestamp`    | The timestamp of event when it was created                        | `1568381885951`        |
| `context`      | The array of additional identifiers (amount depends on event)     | `["ba4fa20a-33a1-46fb-9a1b-fc3103e4a63f"]`        |

Response: array of saved events with the same strcuture.

### Reports

#### Start report

`POST /reports`

Starts report processing for given filters.

Receives an object with filters provided `{ filter: { customer: 'TGAM', product: 'PORTFOLIO' }  }`. Possible filters: 

| Field          | Description                                                       | Required   |
| -------------- | ----------------------------------------------------------------- | ---------- |
| `customer`     | The name of the customer                                          | yes    |
| `product`      | The name of the product                                           | yes        |
| `start`        | The timestamp from which events will be included in report        | no       |
| `end`    | The timestamp until which events will be included in report             | no        |

Respose structure:

| Field          | Description                                                       | Example   |
| -------------- | ----------------------------------------------------------------- | ---------- |
| `source`     | The identifier of the started job                                   | `JOB-ed54e2d1-d7bc-4431-9f9e-896d2d709a3e`    |
| `status`      | The status of the job                                           | `RUNNING`        |
| `timing.start`        | The timestamp of starting report        | `1568381885951`       |
| `filter`        | The filter object that has been sent from client        | `{ customer: 'TGAM', product: 'PORTFOLIO' }`       |

#### Get report availability

`GET /reports/{source}/availability`

Returns the status of report.

Input:

| Field          | Description                                                       | Required   |
| -------------- | ----------------------------------------------------------------- | ---------- |
| `source`     | The identifier of the started job                                          | yes    |

#### Get report

`GET /reports/{source}`

Input:

| Field          | Description                                                       | Required   |
| -------------- | ----------------------------------------------------------------- | ---------- |
| `source`     | The identifier of the started job                                          | yes    |

Depending on 'Accept' header there are 2 possible responses:

| 'Accept' header          | Status                                                       | Data   |
| -------------- | ----------------------------------------------------------------- | ---------- |
| `application/json`     | 200 - OK                                          | `{ link: URL }`    |
| **Not** `application/json` | 302 - Redirect | - |


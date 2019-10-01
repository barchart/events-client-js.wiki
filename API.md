## Methods

### Events

#### Saving events

`POST /events`

Receives an object with array of events `{ 'events': [ {...}, {...}, ... ]}`. Structure of each event: 

| Field          | Description                                                       | Example   |
| -------------- | ----------------------------------------------------------------- | ---------- |
| `customer`     | The name of the customer                                          | `TGAM`        |
| `product`      | The name of the product                                           | `PORTFOLIO`        |
| `type`         | The type of event                                                 | `PORTFOLIO-APPLICATION-LOADED`        |
| `timestamp`    | The timestamp of event when it was created                        | `1568381885951`        |
| `context`      | The array of additional identifiers (amount depends on event)     | `["ba4fa20a-33a1-46fb-9a1b-fc3103e4a63f"]`        |

### Reports

## Methods

### Events

#### Saving events

`POST /events`

Receives an object with array of events `{ 'events': [ {...}, {...}, ... ]}`. Structure of each event: 

| Field          | Description                                                       | Required   |
| -------------- | ----------------------------------------------------------------- | ---------- |
| `customer`     | The name of the customer                                          | yes        |
| `product`      | The name of the product                                           | yes        |
| `type`         | The type of event                                                 | yes        |
| `timestamp`    | The timestamp of event when it was created                        | yes        |
| `context`      | The array of additional identifiers (amount depends on event)     | yes        |=

### Reports

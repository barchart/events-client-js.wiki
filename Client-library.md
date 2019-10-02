## Getting started

1. Install dependency

* `npm i --save @barchart/events-client-js`

2. Initialize report gateway
* `import ReportGateway from '@barchart/events-client-js/lib/gateway/ReportGateway'`
* `const gateway = await ReportGateway.forProduction({ username: '', password: '' })`

3. Example queries:

* `const response = await gateway.startReport({ customer: 'TGAM', product: 'WATCHLIST' })`
* `const response = await gateway.getReportAvailability(source)`
* `const response = await gateway.getReport(source)`


## Getting started

1. Initialize report gateway

* `const gateway = await ReportGateway.forProduction({ username: '', password: '' })`

2. Example queries:

* `const response = await gateway.startReport({ customer: 'TGAM', product: 'WATCHLIST' })`
* `const response = await gateway.getReportAvailability(source)`
* `const response = await gateway.getReport(source)`

